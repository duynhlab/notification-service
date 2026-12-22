# AGENTS.md

`notification-service` owns the customer inbox, its read state and the delivery
key that makes repeated sends converge on one record. It stores a fixed sent
status without delivering email or SMS. Identity belongs to `auth-service`, and
`order-service` orchestrates the saga that calls this service. This file holds
what is true of this repository; the shared Go rules live in the
[duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/notification.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/notification.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

**Known open mismatch:** the contract still describes sends as at-least-once with
no deduplication and no idempotency key. Delivery-key idempotency shipped after
that page was last updated, so the contract is behind the code here. It is
classified as a canonical-doc gap, not a defect in this repository, and is being
corrected in homelab. Do not "restore" at-least-once behaviour to match the page.

## Build, test, lint

CI runs these; a green local run means a green pipeline.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

`.golangci.yml` is the v2 config with 63 linters enabled.

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` HTTP and
`internal/grpc/v1/` gRPC) → logic (`internal/logic/v1/` business rules and
metrics) → core (`internal/core/` domain model, repository interface and
Postgres implementation). The gRPC server mirrors the HTTP adapter so both
paths share the same business logic and return identical data. Neither may
run SQL or reach the pool.

One binary, three modes: serve, `migrate`, `seed`. The seed is development-only.

## Invariants

Rules an implementer can violate at the keyboard.

- **Delivery-key idempotency is race-safe by database constraint, not by
  read-then-write.** The insert conflicts on a partial unique index and the loser
  loads the winner's row, so two concurrent sends with the same key converge on
  one notification. Replacing it with select-then-insert reopens the race the
  index exists to close.
- **An empty delivery key means at-least-once, and that is deliberate.** The index
  is partial for exactly that reason. Do not make the key required and do not
  synthesise one server-side — producers own the deterministic key.
- **Both write paths must persist identically.** The title/message fallback exists
  in the plain create and in the deduplicating create; changing one without the
  other forks what is written from what is read.
- **Recipient validation lives in the logic layer**, because the gRPC path does no
  validation of its own. Moving it into the HTTP binding would silently leave
  gRPC unguarded.
- **A rejected recipient is not a send.** The latency histogram is deferred
  *after* the validation return on purpose, so bad requests do not pollute
  send-latency. Order of statements matters here.
- **Owner scoping is unconditional, and not-found must be indistinguishable from
  not-owned.** Every read and mutation carries the user id; no path may fetch a
  notification by id alone, and a miss must not leak that the row exists.
- **Metric labels are bounded enums — no ids, no recipient text, no message
  bodies.** Spans do carry recipient and user id; that pattern must not be copied
  into metrics, where it becomes cardinality.
- **The send histogram's explicit buckets are load-bearing.** The shared duration
  view matches semconv instruments by name only, so without explicit boundaries
  the SDK defaults collapse every sub-ten-second send into one bucket.
- **A fabricated trace id must never reach telemetry.** Only the active span's id
  may be logged; an invented one looks joinable while joining to nothing, which is
  worse mid-incident than an absent field. The generated fallback belongs on the
  response header only.
- **Probe suppression is one contract across logs and traces**, through the same
  skip list; a **failing** probe is still recorded. 4xx logs at warn, 5xx at
  error — a rejected request is not a broken service.
- **Pooler-safe database settings live in `pkg/dbx`.** The one local exception is
  the seed path, which sets simple protocol itself because it runs multi-statement
  files in a single exec.
- **`seed` is development-only** and refuses production. It is invoked explicitly
  — never from `migrate` or the serve path — and must not share the
  `schema_migrations` version table.
- **JWT verifier failure is fatal.** Local verification is the only auth path;
  there is no fallback, so failing closed at startup is correct. Observability and
  profiling failures only warn — do not level them together.
- **Observability must be set up before the gRPC server is built,** or the
  instrumentation handlers pick up a meter provider that does not exist yet and
  gRPC metrics silently disappear.
- **Migrations are forward-only** — `*.up.sql` only.

## Repository map

- `cmd/main.go` — wiring, subcommand dispatch, HTTP + gRPC bootstrap, graceful shutdown
- `config/config.go` — env config, `Validate()`, environment predicates
- `internal/web/v1/` — HTTP handlers
- `internal/grpc/v1/` — the `NotificationService` implementation
- `internal/logic/v1/` — business rules, sentinel errors with their status mapping, metrics
- `internal/core/` — pool wiring, domain model, repository interface and Postgres implementation
- `db/migrations/` — forward-only golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded
- `middleware/` — tracing and logging only

## Gotchas

- There is no separate migration image; the init container reuses the app image
  with `args: ["migrate"]`, which is why the Dockerfile uses `ENTRYPOINT`
  rather than `CMD`.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
