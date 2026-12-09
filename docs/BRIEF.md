# kit: brief for the shared Go framework

A domain-driven design framework for Go APIs. The brief for `github.com/oganalabs/kit`. It started as `docs/kit/kit-brief.md` and ADR 0003 in the
MoneyMap repository (oganalabs/moneymap#7); this copy is the live one. Keep it current as decisions
are made.

Status: **brief only.** Nothing is built yet.

## What the kit is

A Go framework for building domain-driven APIs, in two layers:

1. **The DDD core** (`ddd`, `app`, `outbox`): the building blocks a product's domain and application
   layers use: typed IDs, entities, aggregates, domain events, value objects, repository ports,
   command and query handlers, transactions and an outbox. These depend on nothing but the standard
   library and `uuid`.
2. **The platform** (`http`, `auth`, `config`, `postgres`, `otel`, `bootstrap`): the adapters that run
   a domain on Fiber v3, Postgres, Google OAuth and PASETO: response envelope, error mapping,
   middleware, cookies, sessions, config, connection and test support.

Plus a scaffolder that writes new bounded contexts, aggregates, commands and queries in the kit's
layout.

The platform layer is mostly **extracted** from the two products and reconciled. The DDD core is
mostly **designed new**, because the products have the folders of a DDD layout but not its rules
(see "Where the products are today").

Two products use it: **MoneyMap** (`github.com/oganalabs/moneymap`, `api/`) and **tenancy**
(`github.com/josephakayesi/tenancy`, `api/`). Both follow the same layout (see "The slice layout").

## What the kit is not

- No product entities, use cases, routes or migrations.
- No ORM or database change: the products keep GORM and pgx; the kit only opens the connection and
  provides test support.
- No behaviour change in the extracted platform code: it moves and is reconciled, and improves only
  after both products run on it. The DDD core is new design and is held to the rules below instead.
- No organisation or multi-tenant logic in the core. Tenancy's organisation scoping stays in tenancy
  unless a second product needs it.

## Stack

Go 1.26, Fiber v3, GORM with the Postgres driver, pgx v5, go-playground/validator v10,
markbates/goth (Google OAuth), o1egl/paseto, OpenTelemetry, joho/godotenv. Match the versions in
MoneyMap's `api/go.mod` at the time of extraction.

## Where the products are today

Both products use a DDD-shaped layout (`domain/core/entity`, `domain/core/valueobject`,
`domain/core/events`, `domain/repository`, `domain/usecase`, `application`, `infra`), but the layers
are not kept apart:

- **The domain depends on infrastructure.** MoneyMap's `domain/repository/budget_repository.go`
  imports GORM and OpenTelemetry, and `domain/usecase/budget_usecase.go` imports GORM and `internal`.
  Repository interfaces and their GORM implementations sit in the same domain package.
- **Entities are persistence and transport models.** `entity.Budget` embeds a GORM `Model` and
  carries `gorm` and `json` tags, so the database schema and the API shape are the domain model.
- **Rules live in use cases and validation files,** not on the entities: the entities are data.
- **Domain events are started but not finished.** Tenancy has an `Event` interface with a TODO for a
  shared base, one event, and an `Outbox` table; MoneyMap has an empty `events` folder.
- **Reporting reads** (MoneyMap's overview and budget check) are already separate queries, which
  fits a CQRS read side.

The kit fixes the rules, not just the folders.

## Domain-driven design rules

### The dependency rule

```
adapters (http, postgres, oauth, outbox relay)  →  application (commands, queries, ports)  →  domain
```

- **Domain** imports only the standard library, `github.com/google/uuid` and `kit/ddd`. No GORM,
  Fiber, OpenTelemetry, `json` or `gorm` tags, `context` values or config.
- **Application** imports the domain and `kit/app`. It defines the ports it needs (repositories,
  clock, id generator, event publisher) as interfaces, and orchestrates: load an aggregate, call its
  method, save it, publish its events.
- **Adapters** implement the ports: GORM repositories with their own persistence models, Fiber
  handlers with their own request and response types, the outbox relay.
- The kit ships `kit/archtest`, a test helper each product calls once
  (`archtest.Enforce(t, "github.com/oganalabs/moneymap")`) that fails the build when a domain
  package imports an adapter package or a banned module. The rule is checked, not hoped for.

### Bounded contexts

A product is a set of bounded contexts, each a folder with the same three layers:

```
api/internal/<context>/
  domain/     aggregates, entities, value objects, domain events, domain errors, repository ports
  app/        commands, queries, handlers, application ports
  adapters/   postgres/ (repositories, persistence models, migrations), http/ (handlers, routes, DTOs)
```

Contexts talk to each other through application-level interfaces or domain events, never by
importing another context's domain package. Suggested contexts (each product decides):

| MoneyMap | tenancy |
| --- | --- |
| `identity` (users, sessions, sign-in) | `identity` |
| `ledger` (categories, transactions) | `organizations` (organisations, invitations) |
| `planning` (budgets) | `properties` (properties, meters) |
| `reporting` (overview, budget check: read side only) | `leasing` (tenants, leases, documents) |
| `portfolio` (PRD 008, later) | `billing` (payments) |

### Building blocks in `kit/ddd`

| Block | Shape |
| --- | --- |
| Typed IDs | `type ID[T any] struct{ uuid.UUID }`, so a `CategoryID` can't be passed where a `TransactionID` is expected |
| Entity | identity plus behaviour; equality by ID |
| Aggregate root | `ddd.AggregateRoot` embeds a version (optimistic concurrency) and an event recorder: `Record(e)`, `PullEvents()` |
| Domain event | `ddd.Event` interface (`EventName()`, `OccurredAt()`, `AggregateID()`), with `ddd.EventMeta` to embed; JSON encoding lives in the outbox adapter, not on the event |
| Value object | immutable, validated in its constructor, equality by value; the kit ships the common ones below |
| Repository port | `ddd.Repository[A, ID]` with `Get`, `Save` and `Delete`; finders specific to an aggregate are added on the product's own interface |
| Domain errors | `ddd.ErrNotFound`, `ddd.ErrConflict`, `ddd.ErrInvariant` (with a code and a message safe to show); the HTTP adapter maps them to status codes, replacing the products' `DomainError` and `PublicStatus` |
| Specification | optional, for rules shared between a check and a query |

Value objects in the kit, because both products need them: `money.Money` (integer minor units plus a
currency; GHS by default, no float anywhere), `date.Date` (calendar date without time zone, from
MoneyMap's `valueobject/date.go`), `period.Period` (a month or a from/to range), `email.Address`,
`phone.Number`.

### Application layer in `kit/app`

- **Commands and queries** are plain structs; handlers are `func(ctx, Cmd) (Result, error)`. Writes
  go through aggregates; reads (reports, lists) may query the database directly through a read port
  (CQRS-light, as MoneyMap's overview already does).
- **Transactions:** an `app.Transactor` port, `WithinTx(ctx, func(ctx) error)`. The Postgres adapter
  implements it with the transaction carried in the context, so repositories in one handler share it.
- **Events after commit:** the handler saves the aggregate and its pulled events in one transaction
  (the outbox); a relay publishes them after commit. Nothing is published for a rolled-back change.
- **Ports for time and IDs** (`app.Clock`, `app.IDs`), so handlers and aggregates are testable
  without the database.

### Outbox in `kit/outbox`

- A table (`outbox_events`: id, aggregate, event name, payload, occurred at, published at), written
  in the same transaction as the aggregate.
- A relay that polls unpublished rows and hands them to a `Publisher` port: in-process handlers by
  default, NATS as an adapter for tenancy, which already runs it.
- Generalises tenancy's `Outbox` entity and worker.

### Tests

- Aggregates and value objects: plain unit tests, no database.
- Handlers: in-memory repositories (`kit/ddd/memrepo` gives a generic one) and a fake clock.
- Adapters: against Postgres with `kit/postgres/testsupport`.
- `archtest` in every product.

## Package map

Paths are relative to each product's `api/` folder. "Both, identical" means the files match once the
module path is normalised; "both, differ" means they need reconciling.

| Kit package | Contents | MoneyMap source | tenancy source | State |
| --- | --- | --- | --- | --- |
| `ddd` | typed IDs, entity and aggregate root, events, domain errors, repository port | `domain/core/entity/base.go` (to be replaced) | `domain/core/events/events.go`, `entity/base.go` | new design |
| `ddd/money`, `ddd/date`, `ddd/period`, `ddd/email`, `ddd/phone` | value objects | `domain/core/valueobject/date.go`, `internal/period.go` | `domain/core/valueobject/password.go` (stays in tenancy) | new, seeded from MoneyMap |
| `app` | commands, queries, `Transactor`, `Clock`, `IDs` | `domain/usecase/*` (pattern only) | same | new design |
| `outbox` | outbox table, relay, `Publisher` port | none | `entity/outbox.go`, `cmd/worker.go` | generalised from tenancy |
| `archtest` | dependency-rule test helper | none | none | new |
| `http/response` | `APIResponse` envelope, `DataControl`, pagination query and metadata | `internal/response.go`, `internal/structs.go` | same files | both, identical (MoneyMap adds `response_test.go`; tenancy adds `pagination_test.go`, `structs_test.go`) |
| `http/apierror` | maps `ddd` errors to status codes and safe messages; replaces `PublicMessage`, `PublicStatus` and `DomainError` | `internal/publicerror.go`, `internal/domainerror.go` | `internal/publicerror.go` | both, differ; `DomainError` is MoneyMap-only |
| `http/reqctx` | client IP (last forwarded entry), fingerprint, request and log ids, UUID helpers | `internal/utils.go` | `internal/utils.go` | both, differ |
| `http/cookies` | cookie builder, access, refresh, OAuth redirect and OAuth session cookies | `internal/cookies.go`, `internal/oauthsession.go`, `internal/redirect.go` | same files | `redirect.go` identical; the others differ |
| `auth/paseto` | sign and verify access and refresh tokens, token payloads, token hashing | `internal/structs.go` (payloads), `internal/tokenhash.go` | `infra/paseto/paseto.go`, same `internal` files | tenancy has the package; MoneyMap inlines it |
| `auth/oauth` | Google provider setup, `EmailVerified`, claim keys | `infra/oauth/oauth.go`, `internal/emailverified.go` | `infra/oauth/oauth.go`, `infra/oauth/google.go` | differ; `emailverified.go` identical |
| `config` | env loader, validation, `Environment` type | `infra/config/env.go` | `infra/config/env.go` (+ `database.go`, `nats.go`) | differ; NATS stays in tenancy |
| `http/middleware` | origin check, CORS settings, rate limits, compress, body limit, session checker, request logging | `application/api/middleware/*` | same folder (+ `organization.go`) | 2 identical, 7 differ; `organization.go` stays in tenancy |
| `bootstrap` | the standard Fiber app, the middleware order below, graceful shutdown | `cmd/main.go` | `cmd/main.go` | differ |
| `postgres` | open the connection, seeds helper, test database support | `infra/database/postgres/*`, `internal/testsupport/*` | same (+ `orgscope.go`, schema drift test) | 1 identical, rest differ; org scope stays in tenancy |
| `otel` | tracer setup | `infra/instrumentation/open_telemetry.go` | same | differ |
| `cmd/kit` | the scaffolder | none | none | new |

Product-only pieces that stay behind: tenancy's `internal/organization.go`, `invitetoken.go`,
`constants.go` and `middleware/organization.go`; MoneyMap has none so far.

## Reconciling the two copies

For each file that differs, in this order:

1. **Security fixes win.** If one copy fixes something the other doesn't (for example the client IP
   taking the last `X-Forwarded-For` entry, cookie paths, the OAuth state check), take the fixed
   version, whichever project it's in.
2. **The copy with tests wins** when only one has tests for the behaviour.
3. **Otherwise the newer change wins,** by `git log` on each file.
4. **Never merge two behaviours behind a flag.** If both are needed, the kit exposes an option with a
   default, and the product passes the option.
5. **Record every choice** in `docs/RECONCILE.md` in the kit: file, which copy won, why, and what the
   other product must change when it adopts the kit.

## The bootstrap

`bootstrap.New(cfg, opts...)` returns a `*fiber.App` with this middleware order, taken from
MoneyMap's `cmd/main.go` (ADR 0001):

1. recover, with a logged stack trace
2. origin check on `/api/v1`
3. CORS with the configured origins and credentials
4. helmet security headers
5. body limit
6. compress
7. auth rate limit on `/api/v1/auth`, then the API rate limit on `/api/v1`
8. request id
9. request logging (JSON `slog`)

Plus `bootstrap.Run(app, port)` for graceful shutdown on SIGINT and SIGTERM. A product mounts its
routes between `New` and `Run`, and can add middleware with an option rather than by editing the
order.

## The scaffolder

Today each feature is a horizontal slice across shared folders (MoneyMap's budgets: an entity, a
DTO, validation, a repository, a use case and its test, a controller, a route, a migration and
`rest/*.http` requests, in ten different folders). The kit's layout keeps a context's files together
instead, and the scaffolder writes them:

- `kit new context <name>`: the three-layer folder, an `archtest` entry, and a route registration
  stub.
- `kit new aggregate <context> <Name>`: the aggregate root with a typed ID, its repository port, a
  Postgres adapter with a persistence model and mapper, a migration, an in-memory repository for
  tests, and a unit test.
- `kit new command <context> <Name>` and `kit new query <context> <Name>`: the struct, the handler,
  its test, and an HTTP handler with request and response types.

It reads the product's module path from `go.mod`, refuses to overwrite a file, and prints the lines
to add to the route registration.

## Versioning, tests and CI

- Semantic versioning, starting at v0.1.0. Breaking: the envelope's JSON shape, cookie names and
  attributes, token format, and any exported signature. v1.0.0 once both products run on it.
- Every package keeps the tests its source had, from both projects, deduplicated.
- CI: `go vet`, `go test -race ./...` with a Postgres service for `postgres`, and `govulncheck`.
- A `CHANGELOG.md` entry with every tag.

## Adoption

Two tracks, each step its own pull request in the product.

**Platform track (extraction, MoneyMap first)**
1. Add the kit at a tagged version. Swap `http/response`: imports only, no behaviour change.
2. Swap `http/reqctx`, `http/cookies` and `auth`. Run the auth tests and sign in on a preview deploy.
3. Swap `http/middleware`, `config`, `postgres` and `otel`, then `bootstrap`.
4. Delete the moved files from `internal/`, `infra/` and `middleware/`.

**Domain track (strangler, one context at a time)**
1. Add `archtest` with the current packages allowed, so the rule only stops things getting worse.
2. Move the smallest context first (MoneyMap's `planning`, budgets): an aggregate with behaviour
   (`SetPlan`, `Remove`), a repository port, a Postgres adapter with its own model, handlers. The API
   responses stay the same; the PRD 005 acceptance tests prove it.
3. Then `ledger`, then `identity`. `reporting` stays a read side and moves last.
4. New features start in the new layout. PRD 008 (`portfolio`) is the first context born there.
5. Tighten `archtest` as each context moves, until no exceptions are left.

**Then tenancy**, both tracks, after MoneyMap has run on the kit in production for a week. Each
"what the other product must change" line in `docs/RECONCILE.md` becomes a step.

## Open questions

1. ~~Public or private repository?~~ **Decided: public,** so builds need no token or `GOPRIVATE`.
2. ~~Module path?~~ **Decided: `github.com/oganalabs/kit`,** under the organisation, for both products.
3. **Context boundaries:** are the suggested bounded contexts right for each product, or does a
   product want fewer, larger ones to start?
4. **Persistence models:** separate GORM models and mappers per aggregate (the clean way, more code),
   or GORM tags on the domain types as a first step (less code, breaks the dependency rule)? The
   brief assumes separate models.
5. **Scaffolder scope:** contexts, aggregates, commands and queries only, or also `kit new service`
   for a whole new API?

## Starting the repository

Done: the repository exists with this brief, `docs/architecture.md` (MoneyMap's ADR 0001),
`CLAUDE.md` and `.claude/settings.json`. Work is tracked as one issue per package.

Standing rules for the kit's `CLAUDE.md`:

- The kit holds no product domain code.
- Domain packages import only the standard library, uuid and kit/ddd; archtest enforces it.
- Extracted platform code moves and is reconciled without behaviour change; the DDD core is new
  design and every exported type has a doc comment and a test.
- Every reconciled file gets a line in `docs/RECONCILE.md`.
- MoneyMap and tenancy are read-only reference from the kit's sessions: no commits there from a kit
  session.
- Never write a tenancy issue, pull request or commit reference in the kit's commits, pull requests,
  issues or comments; explain the reason itself.
