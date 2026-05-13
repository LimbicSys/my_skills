# Review Checklist

Use this checklist when reviewing Rust architecture, state machines, reducers,
or IO-heavy orchestration.

## Domain Model

- Are lifecycle states represented by enums or typed structs instead of strings?
- Can invalid combinations of fields be constructed by ordinary callers?
- Are IDs and validated values represented as newtypes where confusion is likely?
- Are constructors private or smart where validation is required?
- Are terminal states mutually exclusive?

## Error Handling

- Does domain code return `Result<T, E>` for expected failure paths?
- Are errors specific enough to drive the next state or user-visible behavior?
- Is `Option<T>` used only for valid absence, not swallowed errors?
- Are `anyhow`, boxed errors, or string errors kept at application boundaries?

## Transitions

- Do functions accept the narrowest state type that satisfies their preconditions?
- Are illegal transitions uncallable, compile-failing, or explicitly rejected by a
  reducer test?
- Does the transition return a new typed state or plan instead of mutating a
  shared status field?
- Are compatibility mirrors clearly separated from authority state?

## Side Effects

- Does domain code avoid direct DB, file, subprocess, network, clock, random,
  logging, metrics, and UI calls?
- Are effects represented as typed intents or isolated behind store/runtime
  interfaces?
- Are database transactions responsible for atomic persistence rather than
  scattered writes from orchestration code?
- Can core behavior be tested without real external systems?

## Tests And Proofs

- Are pure reducers covered by unit tests for valid and invalid transitions?
- Are compile-fail tests used for APIs intended to be statically uncallable?
- Are recovery, concurrency, leases, retries, and terminal-state invariants
  covered by integration, property, Kani, or TLA+ tests when risk justifies it?
- Does each new state or transition have at least one focused test?

## Warning Signs

- Multiple booleans encode one lifecycle.
- `status: String` controls critical behavior.
- LLM/API/subprocess output writes directly to trusted state.
- A function decides business state and performs IO in the same block.
- A retry/recovery path reconstructs truth from logs or UI-facing mirrors.
- The code logs an impossible state and continues.
