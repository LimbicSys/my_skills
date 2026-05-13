# Rust Patterns

## Newtype IDs

Use newtypes when a raw primitive has domain meaning.

```rust
#[derive(Clone, Debug, Eq, PartialEq, Hash)]
pub struct ScanId(String);

impl ScanId {
    pub fn parse(raw: String) -> Result<Self, IdError> {
        if raw.is_empty() { return Err(IdError::Empty); }
        Ok(Self(raw))
    }
}
```

Avoid passing raw `String` or `Uuid` across the domain when two IDs could be
accidentally swapped.

## ADT State Model

Use `enum` when states are mutually exclusive and carry different facts.

```rust
pub enum FindingState {
    Raw(RawFinding),
    Deduplicated { canonical: FindingId },
    VerifyQueued(VerifyInput),
    Verified(VerifiedEvidence),
    FalsePositive(FalsePositiveReason),
    ReportReady { generated_at: Timestamp },
}
```

This prevents combinations like `ReportReady` without a timestamp or duplicate
state without a canonical ID.

## Typed Transitions

Prefer transitions that consume one trusted state and return another.

```rust
pub fn prepare_verify(input: DeduplicatedFinding)
    -> Result<VerifyQueued, VerifyPrepError>
{
    let snapshot = input.into_snapshot()?;
    Ok(VerifyQueued { snapshot })
}
```

If a function requires verified input, accept `VerifiedFinding`, not a broad
`Finding` plus runtime status checks.

## Result For Error Boundaries

Use `Result<T, E>` to keep success and failure mutually exclusive.

```rust
pub fn verify(snapshot: VerifySnapshot)
    -> Result<VerifiedFinding, VerifyError>
{
    match run_checks(snapshot) {
        CheckOutcome::Confirmed(evidence) => Ok(VerifiedFinding::new(evidence)),
        CheckOutcome::Rejected(reason) => Err(VerifyError::Rejected(reason)),
    }
}
```

Inside domain code, prefer specific error enums. Convert to `anyhow::Error` or
transport errors at outer boundaries when needed.

## Pure Reducer And TransitionPlan

Keep decisions pure. Return a plan that an interpreter can execute.

```rust
pub struct TransitionPlan {
    pub finding_updates: Vec<FindingUpdate>,
    pub jobs: Vec<RequiredWork>,
    pub events: Vec<DomainEvent>,
    pub effects: Vec<EffectIntent>,
}

pub fn reduce(snapshot: FindingSnapshot, event: DomainEvent)
    -> Result<TransitionPlan, TransitionError>
{
    match (snapshot.state, event) {
        (FindingState::Verified(v), DomainEvent::ReportRequested) => {
            Ok(TransitionPlan::single(RequiredWork::Report(v.into_snapshot())))
        }
        (state, event) => Err(TransitionError::Illegal { state, event }),
    }
}
```

The reducer should not write to a database, create files, spawn processes, or log
as part of the decision.

## Effect Intents

Represent side effects as data when domain decisions need external work.

```rust
pub enum EffectIntent {
    Store(StoreIntent),
    Artifact(ArtifactIntent),
    Runtime(RuntimeIntent),
    WebEvent(WebEventIntent),
    Log(LogIntent),
}
```

The production interpreter executes these intents. Tests can use a fake
interpreter that records them.

## Sealed Capabilities

Use sealed traits when only the domain crate should define a state capability.

```rust
mod sealed {
    pub trait Sealed {}
}

pub trait Reportable: sealed::Sealed {}

pub struct VerifiedFinding { /* private fields */ }
impl sealed::Sealed for VerifiedFinding {}
impl Reportable for VerifiedFinding {}
```

This prevents external modules from claiming that arbitrary types are reportable.

## PhantomData And Typestate

Use typestate when the compiler should track a lifecycle marker.

```rust
pub struct VerifyQueued<B> {
    snapshot: VerifySnapshot,
    _baseline: std::marker::PhantomData<B>,
}

pub struct DeduplicatedBaseline;
pub struct PocBaseline;
```

Use this sparingly. Prefer simple enum states unless generic compile-time markers
remove real ambiguity.
