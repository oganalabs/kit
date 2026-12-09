# kit

A domain-driven design framework for Go APIs, shared by MoneyMap and tenancy. Read @docs/BRIEF.md
before any work; the architecture it grew from is @docs/architecture.md.

## Rules
- The kit holds no product domain code.
- Domain packages import only the standard library, uuid and kit/ddd; kit/archtest enforces it.
- Extracted platform code moves and is reconciled without behaviour change. The DDD core is new
  design: every exported type has a doc comment and a test.
- Every reconciled file gets a line in docs/RECONCILE.md: file, which copy won, why, and what the
  other product must change.
- ../moneymap and ../tenancy are read-only references. Never edit or commit there from a kit session.
- Never write a tenancy issue, pull request or commit reference in commits, pull requests, issues or
  comments here; explain the reason itself.
- No Co-Authored-By or "Generated with Claude Code" lines in commits or pull requests.
- Assign every issue and pull request to josephakayesi. Branch per change; merge by pull request.
- Ask before adding a dependency, and say why it's needed.
