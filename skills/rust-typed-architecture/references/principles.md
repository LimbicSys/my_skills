# Principles: OCaml/Haskell Design Instincts In Rust

## Core Translation

This skill borrows ideas from OCaml and Haskell without trying to make Rust look
like either language.

- ADTs: use Rust `enum` and `struct` to encode alternatives and required fields.
- Pattern matching: use exhaustive `match` to force all cases to be considered.
- Immutability: prefer values transformed into new values over hidden mutation in
  domain logic.
- Pure functions: make domain decisions depend only on inputs and return values.
- Modules and signatures: use Rust modules, visibility, traits, and constructors
  to hide invalid representations.
- Typeclasses: use traits for capabilities, but avoid turning them into broad
  inheritance-like abstractions.
- IO boundary: keep DB, file, subprocess, clock, random, network, logging, and UI
  effects out of domain reducers.

## Curry-Howard As Engineering Guidance

Treat important types as propositions about the program state.

- `VerifiedFinding` means the system has evidence that verification succeeded.
- `ReportReady` means all report prerequisites are present.
- `Result<T, E>` means a computation must produce either trusted `T` or explicit
  `E`; callers cannot pretend both are present.
- A transition function from `A` to `B` acts like a proof that `B` follows from
  `A` plus checked inputs.

Do not over-formalize every function. Use this framing for lifecycle states,
security boundaries, recovery protocols, permissions, and irreversible actions.

## Pure Core, Imperative Shell

A practical Rust architecture can be imperative at the edges while keeping the
core pure.

- Pure core: domain models, validation, reducers, projections, state transitions,
  required work derivation.
- Imperative shell: database transactions, subprocess execution, file writes,
  event publishing, metrics, logging, retries, timers.
- Glue layer: reads snapshots, invokes pure core, executes typed effects, records
  outcomes, and feeds outcomes back as events.

This makes code easier to test because most business behavior can be exercised
without SQLite, network, filesystem, clocks, or spawned processes.

## What To Optimize For

Prioritize these outcomes:

- Illegal lifecycle paths are uncallable or hard to write.
- Failure paths are explicit in function signatures.
- Trusted state has a small number of constructors.
- Side effects are visible at the type/API boundary.
- Recovery logic can be replayed from snapshots and events.
- Tests can target domain rules without large integration harnesses.

Do not optimize for clever type tricks. A simple enum plus a pure reducer is
usually better than a sophisticated abstraction that maintainers cannot read.
