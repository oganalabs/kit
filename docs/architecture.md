> Copied from MoneyMap's `docs/decisions/0001-backend-architecture.md` as the architecture the kit
> grew from. The kit's own rules are in `docs/BRIEF.md` and win where the two differ.

# 0001: Backend architecture follows tenancy

- Status: accepted
- Date: 2026-11-27
- Ticket: MoneyMap #4 (also #3, #6)
- Reference: `~/code/lab/homelabs/tenancy/api` (read locally)

## Context

MoneyMap needs a Go API. The owner already has a domain-driven layout and a set of shared constructs (response envelope, pagination, error masking, DTO/validation style, controller template) in tenancy. That house style is to be kept on every new project, and may later move into a shared framework module.

## Decision

The MoneyMap API (`api/`) copies tenancy's structure and constructs. When this document and tenancy disagree, tenancy wins, and this document is updated.

### Stack

Go 1.26, Fiber v3, GORM with the pgx Postgres driver, go-playground/validator v10, `log/slog` (JSON), OpenTelemetry spans, godotenv, Atlas migrations, air for live reload, golangci-lint. Auth uses PASETO v2 (Ed25519) plus goth (Google OAuth) when auth lands.

### Layout

```
api/
├── cmd/main.go                      # composition root: config, fiber app, middleware, db, route.Setup, graceful shutdown
├── application/                     # delivery layer (HTTP)
│   ├── api/
│   │   ├── controller/<feature>_controller.go
│   │   ├── middleware/              # auth, origin check, rate limit, compress, body limit
│   │   └── route/
│   │       ├── routes.go            # Setup(): /api/v1 group, calls every New<Feature>Router
│   │       └── <feature>_route.go   # wires repo → usecase → controller, registers routes
│   └── dto/
│       ├── base_dto.go
│       ├── create_<feature>_dto.go
│       └── update_<feature>_dto.go
├── domain/                          # business layer, no HTTP
│   ├── core/
│   │   ├── entity/                  # base.go (Model) + one file per aggregate
│   │   ├── events/
│   │   └── valueobject/
│   ├── repository/<feature>_repository.go
│   ├── usecase/<feature>_usecase.go
│   └── validation/                  # validator.go + <feature>_validation.go
├── infra/                           # adapters
│   ├── config/                      # env.go (GetConfig singleton), database.go
│   ├── database/postgres/
│   └── instrumentation/             # OpenTelemetry tracer
├── internal/                        # shared constructs (see below) → framework candidate
├── db/migrations/                   # Atlas, timestamped .sql + atlas.sum
├── db/schema.hcl, atlas.hcl
├── rest/<feature>/*.http            # hand-runnable requests
├── Taskfile.yaml, .air.toml, .golangci.yaml, Dockerfile, Dockerfile.migrate
```

The dependency direction is `application → domain → (repository interfaces) ← infra`. Controllers never touch GORM. Repositories never see a DTO or `fiber.Ctx`.

### One feature = one vertical slice

For a feature `X` (for example `transaction`), add exactly these files, named like this:

| Layer | File | Shape |
|---|---|---|
| Entity | `domain/core/entity/x.go` | `type X struct { Model; ... }`, with json + gorm tags. Money is `int64` pesewas. |
| DTO | `application/dto/create_x_dto.go`, `update_x_dto.go` | `CreateXDTO` / `UpdateXDTO` with `json` + `validate` tags and a `Trim()` method. |
| Validation | `domain/validation/x_validation.go` | `CreateXDTOValidation(*dto.CreateXDTO) error`. Calls `dto.Trim()`, then one `Validator.Var` per rule, each returning a human message such as `errors.New("description is required")`. |
| Repository | `domain/repository/x_repository.go` | An exported `XRepository` interface, an unexported `xRepository{db *gorm.DB}`, and `NewXRepository(db) XRepository`. Methods take `context.Context` first, start a span named `"xRepository.Method"`, and use `db.WithContext(c)`. List methods take `(offset, limit int)` and return `([]*entity.X, int64, error)`. |
| Usecase | `domain/usecase/x_usecase.go` | An exported `XUsecase` interface, an unexported `xUsecase{xRepository, contextTimeout}`, and `NewXUsecase(repo, timeout)`. Each method does `context.WithTimeout`, starts a span, validates, maps DTO → entity, and calls the repo. List methods return `*internal.PaginatedResponse`. |
| Controller | `application/api/controller/x_controller.go` | `type XController struct { XUsecase usecase.XUsecase; Logger slog.Logger }`, following the controller template below. |
| Route | `application/api/route/x_route.go` | `NewXRouter(timeout, db, group fiber.Router)`, which builds repo → usecase → controller with `Logger: *slog.New(slog.NewJSONHandler(os.Stdout, nil)).With("component", "x")` and registers `POST /xs`, `GET /xs`, `GET /xs/:id`, `PATCH /xs/:id` and `DELETE /xs/:id` with middleware inline. |
| Wiring | `route/routes.go` | Add `NewXRouter(t, db, v1)` to `Setup`. |
| Migration | `db/migrations/<timestamp>_<name>.sql` | Atlas. Apply it with `task db:apply`. The API never migrates at boot. |
| Requests | `rest/x/*.http` | One file per endpoint. |

### Shared constructs (`internal/`), kept verbatim

**Response envelope** (`internal/response.go`). Every response is one of these:

```go
type APIResponse struct { Success bool `json:"success"`; Message string `json:"message"` }

// success
internal.NewSuccessResponse("transaction successfully created.",
    internal.WithData(map[string]interface{}{"transaction": t}))
// → {"success":true,"message":"transaction successfully created.","data":{"transaction":{...}}}

// error
internal.NewErrorResponse(internal.PublicMessage(err))
// → {"success":false,"message":"description is required"}

// validation detail (when needed)
ValidationErrorResponse{ APIResponse; Errors []ValidationError }
```

- `data` is always an object keyed by the resource name (`{"transaction": …}`, `{"transactions": […], "pagination": {…}}`). It is never a bare array.
- Messages are lowercase, past tense and end with a full stop: `"<resource> successfully <verb>."`

**Pagination** (`internal/response.go`):
- `PaginationQuery{Page, PageSize}` is bound from `?page=&page_size=`. `Validate()` runs before `SetDefaults()` (page=1, page_size=25), and `GetOffset()` gives the row offset. The limits are `MaxPageSize = 100` and `MaxPage = 100000`.
- `NewPaginationMetadata(page, pageSize, total, baseURL)` gives `current_page`, `page_size`, `total_pages`, `total_records`, `has_next`, `has_previous`, `next_page`, `previous_page`, `next_url` and `previous_url`.
- `NewPaginatedResponse(data, pagination)` is returned by the usecase. The controller unpacks it into `{"<resources>": …, "pagination": …}`.

**Error masking** (`internal/publicerror.go`): `PublicMessage(err)` passes domain errors through. It maps `gorm.ErrRecordNotFound` → `"not found"`, Postgres `23505` → `"a record with these details already exists"` and `23503` → `"the record is in use, …"`. Any other database, network or timeout error becomes `"something went wrong, try again"`, and the real error is logged. A controller never returns `err.Error()` directly.

**Context helpers** (`internal/utils.go`): `SetBrowserFingerprintInContext`, `SetLogIdInContext` (`log_<uuid>`), `ClientIP` (last `X-Forwarded-For` entry), and `GenerateUUID`.

**Base entity** (`domain/core/entity/base.go`):

```go
type Model struct {
    ID        uuid.UUID      `json:"id" gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    CreatedAt time.Time      `json:"created_at" gorm:"type:timestamptz;default:current_timestamp;not null"`
    UpdatedAt *time.Time     `json:"updated_at" gorm:"type:timestamptz;default:current_timestamp;not null"`
    DeletedAt gorm.DeletedAt `json:"deleted_at,omitempty" gorm:"type:timestamptz;default:null;index"`
}
```

Soft delete is the default.

**Config** (`infra/config/env.go`): a `GetConfig()` singleton loaded from `.env` through godotenv, with fields in `UPPER_SNAKE` (`PORT`, `ENV`, `DATABASE_URL`, `FRONTEND_URL`, `REQUEST_TIMEOUT_SECONDS`, …). Startup checks it through `platform/check-env.sh`.

### Controller template

```go
func (xc *XController) CreateX(c fiber.Ctx) error {
    ctx, cancel := context.WithCancel(c.Context())
    ctx = internal.SetBrowserFingerprintInContext(ctx, c)
    logId, ctx := internal.SetLogIdInContext(ctx)
    defer cancel()

    tracer := instrumentation.GetTracer()
    _, span := tracer.Start(ctx, "xController.CreateX", trace.WithAttributes())
    defer span.End()

    body := &dto.CreateXDTO{}
    if err := c.Bind().Body(body); err != nil {
        xc.Logger.Error("unable to parse CreateXDTO", "error", err)
        return c.Status(400).JSON(internal.NewErrorResponse("invalid request body"))
    }

    span.SetAttributes(
        attribute.String("request.id", requestid.FromContext(c)),
        attribute.String("client.ip", internal.ClientIP(c)),
        attribute.String("user.agent", string(c.RequestCtx().UserAgent())),
    )

    xc.Logger.Info("user attempting to create x")

    x, err := xc.XUsecase.CreateX(ctx, *body)
    if err != nil {
        xc.Logger.Error("XUsecase unable to create x", "log_id", logId, "err", err)
        return c.Status(400).JSON(internal.NewErrorResponse(internal.PublicMessage(err)))
    }

    xc.Logger.Info("user successfully created x", "log_id", logId, "x_id", x.ID)
    return c.Status(201).JSON(*internal.NewSuccessResponse("x successfully created.",
        internal.WithData(map[string]interface{}{"x": x})))
}
```

### App bootstrap (`cmd/main.go`)

The middleware order is fixed: `recover` → `OriginCheck` (on `/api/v1`) → `cors` (credentials, preflight cached for 2 hours) → `validation.NewValidator()` → `helmet` → `BodyLimit` → `Compress` → rate limiters → db connect and pool → `requestid` → `logger` → `route.Setup(timeout, db, app)` → graceful shutdown on SIGINT or SIGTERM (15 s). Routes live under `/api/v1`, and health checks are `/api/v1/healthz` and `/api/v1/readyz`.

### Deliberate small corrections

These keep the pattern and fix slips seen in tenancy. Each one should be copied back to tenancy as well:

1. **Status codes:** a not-found error returns 404, a uniqueness conflict 409, and a server error 500. Validation errors keep 400. `PublicMessage` gets a sibling, `PublicStatus(err) int`.
2. **Names:** use `NewXRepository`, not tenancy's `NewPropertyRespository` typo. Span and log names say the real component, not `"AuthUsecase"` inside other controllers.
3. **Bind errors** return the error envelope instead of a bare `return err`.
4. **Validation tags vs functions:** the DTO `validate` tags and `x_validation.go` must agree. In tenancy, `name` is `max=30` on one and `max=100` on the other.

## Consequences

- Any engineer or agent who knows tenancy can work in MoneyMap without ramp-up.
- The validation functions are verbose (one `Validator.Var` per rule). This is accepted for the clear messages it gives.
- `internal/` is copied, not imported. Until the framework exists, a fix in one repo has to be ported by hand to the other.

## Future: extract a framework

Once MoneyMap's API is stable, move the project-agnostic parts into a shared Go module (working name `github.com/oganalabs/kit`):

- `response`: the envelope, the options and pagination.
- `publicerror`: `PublicMessage` / `PublicStatus`.
- `entity`: `Model`.
- `ctxutil`: fingerprint, log id, `ClientIP`, UUID.
- `config`: the env loader, validation and the `Environment` type.
- `middleware`: origin check, rate limit, compress, body limit, request logging.
- `bootstrap`: the standard Fiber app with the middleware order above and graceful shutdown.
- `auth`: PASETO signing and verifying, session checker, Google OAuth.
- A scaffolder (`kit new feature transaction`) that writes the ten files of a vertical slice.

Both tenancy and MoneyMap then import the module, and `internal/` shrinks to project-specific code. This is tracked as its own ticket (MoneyMap #7); the plan is this repository's `docs/BRIEF.md`.
