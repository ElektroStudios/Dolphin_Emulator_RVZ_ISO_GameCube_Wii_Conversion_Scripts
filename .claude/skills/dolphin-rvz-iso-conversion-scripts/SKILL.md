---
name: dolphin-rvz-iso-conversion-scripts
description: Maintain and review the Windows PowerShell and Batch scripts for DolphinTool ISO-to-RVZ conversion and RVZ-to-ISO extraction, including safe file handling, process verification, compatibility, regression tests and release documentation. Use for any work in this repository.
---
# Dolphin RVZ / ISO Conversion Scripts

## Mandatory workflow
1. Read [coding standards](references/coding-standards.md) completely, [repository baseline](references/repository-and-standards.md), and [safe conversion boundaries](references/safe-conversion-boundaries.md) before making changes. General VB.NET rules are dormant for this script-only repository; the scripting and data-integrity rules apply.
2. Inspect the actual working tree, all relevant script versions/settings, callers, README and changelog. Current source outranks stale examples and historical statements. Identify whether the task affects compression, extraction, PowerShell, Batch or all four.
3. Read the relevant references below and history before modifying behavior. Preserve standalone entry points, recursive-root selection, exact format arguments, user-owned source data, and existing safe defaults. Avoid accidental cross-project rules or unnecessary dependencies.
4. Identify and test genuine regressions. Use literal paths, explicit native executable identity, independent output ownership, affirmative overwrite consent and verified success before source recycling. Never run destructive scripts against real user data during validation.
5. Respect the user's static-only or runtime requirements. Verify actual Windows hosts when needed, disclose blocked checks, preserve comments/encoding and review both variants for shared changes. Deliver only requested files; never publish without permission.

## References (relative to this skill)
- [Configuration and format contracts](references/configuration-and-format-contracts.md): four variants, actual defaults, codec/block-size constraints and documented discrepancies.
- [PowerShell workflow](references/powershell-process-and-filesystem.md): discovery, paths, process arguments, verification, recycling, native formatting and host compatibility.
- [Batch workflow](references/batch-and-cmd-contracts.md): cmd parsing, recursive roots, executable selection, status, quoting and pauses.
- [History and audit candidates](references/lessons-and-regressions.md): mandatory regression review; distinguish historical evidence from pending static defects.
- [Testing and verification](references/testing-and-verification.md): required safety, isolated fixtures, syntax checks, subprocess regression matrix and optional real integration.
- [Delivery and release](references/delivery-and-release.md): scope, versioning, documentation, packaging and Git discipline.

Do not claim conversion success or lossless identity from a process start or a single text marker. Do not restore the README's stale recycle=true setting. A safe batch leaves originals intact on any uncertainty.
