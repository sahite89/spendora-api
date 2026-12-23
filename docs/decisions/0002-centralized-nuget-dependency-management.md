# 0002 · Centralized NuGet dependency management

Status: Accepted\
Recorded retrospectively: 2026-12-23\
Owner: spendora-api

## Context

Several projects consume related packages. Separate version declarations can drift.
Indirect dependencies can also require deliberate version selection.
The solution needs a reviewable place for version changes without adding references to every project.

## Decision

Maintain versions in the repository root Directory.Packages.props.
Enable ManagePackageVersionsCentrally and CentralPackageTransitivePinningEnabled.
Keep PackageReference entries in the projects that consume the dependencies.
Avoid duplicate version declarations and unexplained local overrides.

Record why a transitive pin is needed and what would allow its removal.
Review Microsoft.Bcl.Cryptography and System.Security.Cryptography.Pkcs against the resolved graph
when upgrading their parent packages. Use the current central file for exact versions.
Keep the existing restore model without introducing package lock files in this decision.

## Alternatives considered

Per-project versions make isolated edits easy but multiply coordination work.
Direct references added solely to influence resolution would obscure actual project dependencies.
Lock files could improve reproducibility and would require an explicit update workflow.

## Consequences

One change can affect several projects. Inspect the resolved graph and audit the full solution.
A central declaration alone does not demonstrate which packages were resolved.
Remove obsolete pins only after validating the affected dependencies, build and tests.
Revisit lock files if repeated restores need stronger reproducibility guarantees.

## References

[Repository dependency rules](../../AGENTS.md) · [CI decision](0003-sdk-compatibility-and-continuous-integration.md)
