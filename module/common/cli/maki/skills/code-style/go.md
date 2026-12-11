# Go

Applies to Go source, tests, modules, and tooling.

## Packages and types

- Package names are short, lowercase, single-word nouns matching the directory, unless avoiding a standard-library or keyword collision (`package httpserver` in `internal/http`). Domain packages import no database, HTTP, or third-party adapter packages, and adapter packages never import each other.
- Define small consumer- or domain-owned interfaces only where multiple implementations or test doubles cross a boundary; constructors return concrete types. Do not export provider-side interfaces for a single concrete type.
- Make zero values useful where practical, or provide `New...` when invariants, default bounds, or background resources need initialization.
- Decode boundary primitives (URLs, sort orders, retention counts, folder names) once into domain types or constants instead of re-parsing raw strings across layers.

## Errors, secrets, and lifetimes

- Wrap errors with context (`fmt.Errorf("step: %w", err)`) when callers inspect causes via `errors.Is`/`errors.As`. Before error text leaves an adapter into responses, persisted error columns, or `slog` fields, strip URL userinfo (`user:pass@`) and redact secrets (passwords, API keys, SMTP credentials, session secrets).
- Strict decoding of stored or untrusted JSON needs more than `DisallowUnknownFields`: `encoding/json` matches member names case-insensitively and a later duplicate silently overrides (`host` plus `HOST`). Reject case-insensitive duplicate members with a `json.Decoder.Token` pass before struct decoding, reject trailing data, and report fixed reasons for secret-bearing documents instead of wrapping the decoder error (it can quote member names). `encoding/json/v2` still needs `GOEXPERIMENT=jsonv2`; check the Go version before relying on it.
- Close every `io.Closer` (`http.Response.Body`, `sql.Rows`, archive entries, files) after checking the open error, and check `rows.Err()` after iteration. Check `Close()` errors on writers that flush on close (`zip.Writer`, files, database handles).
- Pass `context.Context` first to blocking or I/O operations. Never hand an HTTP request context (`r.Context()`) to work that outlives the response (such as a `202 Accepted` job); derive background work from an application context canceled on shutdown, and drain workers (`sync.WaitGroup`) before closing stores such as `sql.DB`.
- Guard shared mutable state with a `sync.Mutex` or a channel owner, and give every goroutine an explicit stop condition and shutdown wait.
- Bound every worker pool and in-memory buffer (a Go-specific exception to the general limits rule).
- In pixel loops, index concrete `Pix` slices instead of calling interface methods (`SetRGBA`, multi-sample `At`) per pixel, which can cost seconds under `go test -race`.

## Network and media input

These are security boundaries under the general limits rule; apply them where input is remote or untrusted.

- `http.ServeMux` cleans and redirects noncanonical paths (`//`, `.`, `..`) before any pattern's handler runs, so authentication wrapped around a registered pattern never sees them. Dispatch an authenticated prefix to its auth middleware before the mux, and probe routing in tests without following redirects.
- Set `http.Server` `ReadHeaderTimeout`/`ReadTimeout` and `http.Client`/`net.Dialer` timeouts, and cap network reads with `io.LimitReader` instead of bare `io.ReadAll`.
- Size whole-operation connection deadlines for full payload transfer plus remote processing; one short deadline over an SMTP `DATA` upload (with Base64 MIME expansion) and the final `250 OK` read fails large messages.
- Before decoding remote images, call `image.DecodeConfig` to read dimensions without allocating pixels; skip images already within thresholds and reject those exceeding dimension or total-pixel caps (decompression bombs).

## Tooling and tests

- Track Go CLI tools (such as `golangci-lint`) with `go.mod` `tool` directives (`go get -tool`) and run them via `go tool <name>`.
- When a package uses `//go:embed`, ensure the embedded directory exists before `go build`, `go vet`, or `go test ./...`.
- Keep production and test functions within the repository's `funlen` and `gocognit` limits. Blank-line rules apply alongside `gofmt`.
- SQLite WAL mode and multi-connection pool behavior do not exist with `:memory:`; test them only in an integration suite (see testing) using a `t.TempDir()` file database. Individual connection settings (`foreign_keys`, `busy_timeout`) can be checked in memory.
