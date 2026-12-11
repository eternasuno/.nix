# Architecture

Applies when changing or evaluating a responsibility, contract (including dependency direction), representation, or lifecycle/ownership boundary. Use logical roles, not mandatory physical layers, and keep a different suitable existing architecture.

## Design from execution paths

- Trace actual execution and data flow (business decisions, external mechanisms, normal, failure, and cleanup paths) before choosing structure. Local edits may need no structural change; otherwise compare meaningful alternatives and choose the smallest design expressing real boundaries.
- Before choosing a core design or algorithm, compare it with the project's reference implementation (e.g. `_ref/`) when present, or with established open-source approaches. Depart from them only with a stated advantage, and measure before and after when the change is motivated by performance.
- When a new requirement conflicts with the current structure, consider the design you would choose knowing it from the start. If it differs materially, migrate in verifiable pieces instead of bolting the requirement on.
- Validate affected contracts, dependency direction, public surface, and resource lifetime against concrete paths. Preserve transactions, compensation, recovery, side-effect ordering, and performance constraints.

## Roles

- Entries (HTTP handlers, CLI commands, message consumers, scheduled jobs, UI actions) parse and translate external input, perform protocol validation, invoke a workflow, and translate its result. Business decisions stay out of transport code; move policy out only when a real business responsibility is mixed with protocol translation.
- A workflow is a business use case: it sequences domain operations and capabilities, branches on business decisions, and coordinates transactions, failures, and recovery (for example validate order → reserve inventory → authorize payment → create order). It needs no separate module per step.
- An operation that only forwards one capability call gets no workflow function; the entry calls the capability directly and the capability contract states the rule.
- Domain operations express meaningful actions, decisions, invariants, and transformations; prefer pure functions. Extract one only when it names a real business action, decision, invariant, capability boundary, or workflow stage, with names that survive a mechanism change (`reserveInventory`, not `insertReservationRow`).
- Let vocabulary emerge from actual workflows. Do not wrap every expression in a domain primitive, rename visible code to an equally low-level name, or build speculative DSLs, registries, interpreters, or workflow frameworks. Domain concepts do not automatically require services, interfaces, effects, or command objects.
- A capability is an external ability the business needs (persistence, payments, messaging, time, identity, external APIs, storage), with a consumer-shaped contract: `PaymentGateway.authorize`, `OrderStore.save`, `Clock.now`, not `StripeClient.post` or `Postgres.insert`, unless the mechanism is part of the contract.
- Adapters implement capabilities with external mechanisms: translate representations and external failures, contain technology details, keep business policy out, and stay thin unless the mechanism needs real coordination.
- Introduce an interface only for a real stable boundary, dependency inversion, materially different implementations, deliberate runtime capability, or shared module contract — not for mocking, hypothetical replacement, or moving code. Do not wrap a capability the framework already provides (such as an HTTP client) in an application port, and do not create a configuration capability for a plain deployment value.

## Dependencies and composition

- Module dependencies are one-way: the static import graph forms layers with no cycles, upward imports, or imports between sibling modules of a layer — check this first. List the graph from the toolchain (for example `go list -f '{{.ImportPath}} {{.Imports}}' ./...`).
- When a module needs a peer's or higher layer's behavior, the consumer declares the narrow contract and the composition root injects the implementation, or the shared piece moves down. Importing a sibling only for its interface type, or giving an entry the raw persistence handle to bypass services, is still a dependency.
- Once layering is settled, encode it in lint (Go `depguard`, Biome/ESLint `noRestrictedImports`) and prove each rule with a temporary violating import. Check prefix semantics so a rule for one package does not silently cover or miss its subpackages.
- Business code depends on capability contracts; adapters implement them. Distinguish static imports from runtime calls and label diagrams accordingly; do not infer a reversed static dependency from callbacks or injected execution.

```text
entry → workflow → domain operations
           ↓
     capability contract ← adapter → external library
```

- Do not force every call through every role; a workflow may compose domain operations and capabilities directly.
- Assemble shared application-scoped capabilities at the composition root; consumers use initialized instances. Avoid duplicate initialization and accidental process-global lifetime.
- Switch behavior by injection: the entry or composition root reads configuration and provides the matching implementation. Workflows take no provider flag or configuration object. Pass deployment values (sizes, intervals) as plain parameters or application configuration.
- Do not reimplement established parsing, encoding, validation, concurrency, cryptography, protocols, storage, collections, serialization, or DI without a concrete reason, and do not add a dependency to replace a few clear lines of domain logic.

## Contracts and data

- State inputs, outputs, failure contracts, and ownership at module and capability boundaries in domain terms.
- Reuse existing entities as data types when their contract fits. Do not create input, repository-value, or response variants merely because data crosses a layer; derive genuinely different contracts (writable partial patches) from entity fields and keep transport projections at the transport boundary.
- Do not add a post-write read solely to rebuild a returned entity; use the mutation result or the known entity plus applied patch.
- Separate distinct business scopes into named operations. For optional collection filters, distinguish an absent restriction from an explicitly empty selection; keep query and mutation semantics consistent, and never let an empty selection broaden a write.
- When consumers need several related aggregates together, consider one grouped query and response; migrate callers and failure handling together.
- Decode outside data once where it enters (request input, adapter output, configuration) into types only decoding produces, such as branded values; past that point trust them. Distinguish transport parsing, representation checks, domain invariants, and capability failures, and validate where each invariant becomes known.
- Translate HTTP payloads, database rows, SDK objects, CLI arguments, and serialized messages before their details spread, unless the representation is intentionally part of the contract; avoid copies of genuinely identical representations.
- Keep a value type's rules (normalization, range, default) in its schema or entity type, not in the workflows using it.
- Represent a value with internal structure as separate typed fields everywhere it is held (columns, domain types, payloads, configuration, client state): `{ hour, minute }` and `send_hour`/`send_minute`, not `"08:30"` parsed at each use. Format strings only for display or a protocol that requires it. Opaque external strings used whole (URLs, IANA zone names) stay strings.
- Keep static data (entities and configuration a user edits) separate from runtime state (run history, attempt results, failure counters, next due time) in structures and tables; runtime state is keyed to the static record.

## Ownership, time, and failures

- Make ownership of mutation, persistence, normalization, lifecycle, retries, initialization, cleanup, and error translation explicit. Prefer explicit data flow over hidden globals, implicit mutation, ambient configuration, and shared mutable state; pass only what the consumer needs.
- Read the current time from the injected clock once per workflow and use that value throughout; workflows, adapters, and entities never read system time (`Date.now`, `new Date()`) for a business value.
- Preserve failure information until a boundary intentionally reduces it. Distinguish domain/capability failures, defects, programmer errors, cancellation, and infrastructure failures where behavior depends on it. Translate SDK failures at the adapter boundary.
- Make retried, replayed, or resumed operations idempotent with explicit keys, upserts, or state transitions. A dedupe record written in the same transaction as the effect adds nothing; for sequential steps guard with existing state such as `count == index` (apply), `count > index` (already applied), `count < index` (error). Writing absolute values is not enough when the effect also touches state the user can change between attempts.
- For recurring scheduled work, store the next due instant as runtime state, computed on save and advanced from the current time (not the previous due instant) in the transaction that finishes a run, and compare `due <= now`; do not match wall-clock text on each tick or derive due work from a last-run record.
- For durable background work, the stored schedule is the queue (no in-memory queue or dedupe set). A worker claims one due item by inserting a `running` attempt record in the same transaction that checks none is running; it finishes by matching its own ID and `running` status and sets the next due time in that transaction. Keep `running` in the attempt record so manual runs lock the same way. A database failure while claiming or finishing is fatal (log and exit, no retry); startup marks leftover `running` attempts interrupted, not counted as failures. Runtime aggregates (last success, consecutive failures, last error) may live in the runtime state record, updated in the finishing transaction.

## Physical structure

Logical roles do not require separate folders, packages, services, or files; a small program may keep several roles in one file. Keep closely related schemas, types, and helpers in their owning module. Split only for a concrete ownership, comprehension, reuse, evolution, deployment, technology, or testing benefit.
