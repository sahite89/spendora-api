# 0003 · SDK compatibility and continuous integration

Status: Accepted\
Recorded retrospectively: 2026-12-23\
Owner: spendora-api

## Context

The backend targets net10.0. Contributors may have a newer stable SDK installed.
Local SDK selection and the runtime required to execute tests are separate concerns.

## Decision

Keep global.json at a 10.0.100 baseline with latestMajor and allowPrerelease disabled.
Use Microsoft.Testing.Platform with xUnit v3. Retain the net10.0 target.
Exercise SDK 10 and 11 independently on Ubuntu 24.04 with the .NET and ASP.NET Core 10 runtimes.
Check the effective SDK. The first PR runs used 10.0.405 and 11.0.101.

Run CI for PRs and pushes to develop and master and support manual execution.
Build in Release and require a minimum test count.
Audit direct and transitive packages using the CI NuGet configuration.
Report low and moderate findings. Fail on high or critical findings and incomplete audit evidence.
Compare the dynamic solution inventory with restore and audit counts and fresh project assets.

## Alternatives considered

Restricting development to SDK 10 would exclude newer SDK installations.
Testing only the newest SDK would leave the minimum supported major unverified.

## Consequences

Two jobs cost additional runner time. Revalidate the matrix when SDK support changes.
New SDK majors selected locally remain unverified until explicitly tested.
Custom asset paths and projects outside the solution may require changes to the inventory check.
Aggregate counters alone cannot prove coverage for every target framework.

## Evidence and limits

Both jobs passed for PR #2 and the subsequent develop push at 16a7d5b.
One provisional smoke test passed per job. Functional coverage remains unproven.
These runs do not establish manual dispatch, master events or every negative scenario.

## References

[PR #2](https://github.com/sahite89/spendora-api/pull/2) · [Dependency decision](0002-centralized-nuget-dependency-management.md) · [Testing](../testing.md)

Implementation files: .github/workflows/ci.yml, .github/ci/NuGet.Config and Directory.Solution.targets.
