# 0001 · Clean Architecture

Status: Accepted\
Recorded retrospectively: 2026-12-23\
Owner: spendora-api

## Context

Spendora needs consistent financial rules across HTTP requests, persistence and future use cases.
The initial solution already separates five projects. Business features are still to be built.
A framework dependency in calculation logic would make isolated tests harder.

## Decision

Keep a single deployable API with inward dependencies.

- Domain owns invariants, value objects and pure calculations. It has no project dependencies.
- Application references Domain and coordinates use cases through concrete handlers.
- Infrastructure references Application and implements its persistence and identity interfaces.
  Add a direct Domain reference when using domain types directly.
- Api references Application and Infrastructure for HTTP entry points and composition.
  Its direct Domain reference is limited to exception translation in GlobalExceptionHandler.
- Tests initially references Application and Domain. Add references only for actual tests.

Keep transport models separate. Introduce abstractions only for concrete needs.

## Alternatives considered

A single web project simplifies navigation but weakens compile-time separation.
Independent services would add deployment and consistency costs before a need is demonstrated.

## Consequences

Financial logic can be tested independently. Mapping and project boundaries add maintenance.
Review both references and actual type usage because transitive visibility can hide coupling.
Revisit the split if independently deployable capabilities become necessary.

## References

[Architecture](../architecture.md) · [Project rules](../../AGENTS.md) · [Testing](../testing.md)
