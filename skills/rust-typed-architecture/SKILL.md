---
name: rust-typed-architecture
description: Use when designing, reviewing, or refactoring Rust architecture where strong domain types, ADTs, typestate, explicit error modeling, pure reducers, or side-effect isolation matter. Trigger for Rust state machines, domain models, workflow engines, schedulers, long-running jobs, IO-heavy orchestration, migrations from stringly/dynamic status code, or requests that mention OCaml, Haskell, functional programming, pure core, effect boundary, illegal states, or typed architecture.
---

# Rust Typed Architecture

## Purpose

Use this skill to guide Rust architecture with the design instincts of OCaml and
Haskell: model facts with types, keep core logic pure, make errors explicit, and
push IO to narrow boundaries. Be pragmatic: Rust boundary layers can be
imperative when that is clearer, but domain rules should be typed and testable.

## Operating Rule

Before writing or approving architecture-level Rust code, separate the system
into three layers:

1. `domain`: pure data, invariants, state transitions, decisions.
2. `effects`: typed descriptions of work to do, such as store, runtime, file,
   network, log, or event intents.
3. `interpreters`: imperative code that executes effects against databases,
   filesystems, subprocesses, clocks, and external services.

Do not let database rows, JSON payloads, strings, booleans, or subprocess output
become trusted domain facts without conversion through typed constructors or
validation functions.

## Workflow

1. Identify the facts the code is trying to preserve.
   - Name the lifecycle states, terminal states, preconditions, and outputs.
   - Distinguish authority state from compatibility mirrors or UI projections.
   - Mark all untrusted inputs: API payloads, database rows, files, LLM output,
     subprocess output, clocks, and network responses.

2. Make illegal states hard or impossible to express.
   - Prefer `enum` for mutually exclusive states.
   - Prefer `struct` for values whose fields must exist together.
   - Prefer newtypes for IDs, validated strings, timestamps, paths, and external
     handles with domain meaning.
   - Use smart constructors for values that need validation.

3. Make transitions explicit.
   - Prefer functions like `fn verify(x: Ready) -> Result<Verified, VerifyError>`
     over mutating a shared `status` field.
   - Use typestate or sealed traits when only specific states should expose an
     operation.
   - Return `TransitionPlan` or domain events from pure reducers instead of
     writing to stores or spawning processes directly.

4. Isolate side effects.
   - Domain code should not call DB, filesystem, subprocess, network, logging,
     WebSocket, metrics, random, or wall-clock APIs directly.
   - Return typed intents such as `StoreIntent`, `RuntimeIntent`, `ArtifactIntent`,
     or `LogIntent` and execute them in interpreter layers.
   - Keep orchestration as glue: load snapshot, call reducer, persist plan, run
     effects, map outcomes back into typed events.

5. Validate the design.
   - Add reducer tests for normal and invalid transitions.
   - Add compile-fail tests when a misuse should not type-check.
   - Use property tests, model checking, Kani, or TLA+ for concurrency,
     recovery, leases, retries, and terminal-state invariants when the project
     already supports them or the risk justifies it.

## Preferred Rust Patterns

Use these by default for architecture-level code:

- `Result<T, E>` instead of nullable success plus side-channel error.
- `Option<T>` only when absence is a valid state, not when an error was lost.
- Domain-specific error enums instead of `anyhow::Error` inside the domain core.
- `enum` state machines instead of string status values.
- Newtype IDs instead of raw `String`, `Uuid`, or `i64` throughout the domain.
- Smart constructors instead of public field mutation for validated values.
- Sealed traits or private constructors to control who can create states.
- `PhantomData` only when a compile-time marker genuinely preserves semantics.
- Exhaustive `match` at domain boundaries.

Avoid these in domain code:

- Multiple booleans representing one lifecycle.
- `status: String` or open-ended stringly states.
- Mutation-heavy functions that both decide and perform IO.
- Logging and continuing after a domain error that should be returned.
- Functions that accept a broad type and rely on runtime `if` checks for the real
  precondition.
- Direct conversion from untrusted output into trusted domain state.

## Reference Loading

Load only the needed reference:

- `references/principles.md`: conceptual mapping from OCaml/Haskell ideas to
  pragmatic Rust architecture.
- `references/rust-patterns.md`: concrete Rust patterns and short code sketches.
- `references/review-checklist.md`: checklist for reviewing an implementation or
  proposed architecture.

## Output Style

When using this skill, produce concrete architecture guidance:

- Name the typed states and trusted facts.
- Name the pure functions/reducers and their inputs/outputs.
- Name the effect intents and interpreter boundaries.
- Call out remaining runtime-only invariants and how to test them.
- If reviewing code, list state-modeling and side-effect-boundary issues first.
