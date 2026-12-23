# Architecture decision records

## Register

| ID | Decision | Status |
| --- | --- | --- |
| 0001 | [Clean Architecture](0001-clean-architecture.md) | Accepted |
| 0002 | [Centralized NuGet dependency management](0002-centralized-nuget-dependency-management.md) | Accepted |
| 0003 | [SDK compatibility and continuous integration](0003-sdk-compatibility-and-continuous-integration.md) | Accepted |

## When to write a record

Use a short English ADR for consequential, durable choices such as layer boundaries, shared contracts, security models, dependency strategy or expensive-to-reverse trade-offs. Routine fixes, local refactors and ordinary package upgrades rarely qualify. Keep operational instructions in guides and implementation detail in the code.

Assess each [plan](../plans/_template/plan.md) for ADR impact. Identify the owning repository, action, proposed ID and location, rationale, decision and consequences. During planning write only the private plan. During implementation Codex may author the ADR automatically if the approved revision and phase explicitly cover that decision. Pause for revised approval if a new material decision emerges. A retrospective record requires explicit documentation scope. Record only supported history and label retrospective dates.

## Numbering and lifecycle

- Use the [template](_template.md) and aim for 30–150 lines according to complexity. Choose the next unused four-digit number in this repository and an English kebab-case slug. Example filename: `0004-session-storage.md`. Omit dates and versions from filenames. Never reuse numbers. Check the target branch again before integration and resolve collisions in unpublished records and references.
- Proposed means under consideration. Accepted means explicitly agreed. Deprecated means no longer applicable without a replacement. Superseded means replaced by another accepted record. Code presence alone does not establish acceptance.
- Keep accepted rationale intact. Correct minor errors transparently. For a changed decision create a successor, then update both records with reciprocal links and maintain this register. Preserve historical records.
- Choose one primary owner for a joint decision. Reference the verified public record from the other repository. Create separate records only for distinct local decisions. Link related ADRs, relevant guides and verified public PRs where useful. Do not reference private material.

See the [working method](../work-method.md) and [repository instructions](../../AGENTS.md).
