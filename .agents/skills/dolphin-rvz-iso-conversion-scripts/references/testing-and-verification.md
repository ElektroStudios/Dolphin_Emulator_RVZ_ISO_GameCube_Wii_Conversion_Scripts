# Testing and verification

## Current state and safe workflow
- No automated tests or CI workflows in the inspected revision. Do not claim an existing Pester suite, xUnit project, native conversion fixture, baseline pass count or verified version compatibility. If adding tests, prefer Pester compatible with Windows PowerShell 5.1 and PS7 (pin/document actual version); native cmd subprocess tests for BAT. Keep test infrastructure optional, not a runtime dependency of standalone scripts.
- Static syntax/AST check first; never dot-source the existing scripts just to load functions. Add an explicit side-effect-free helper/test seam only when needed. This example parses both PS1 files without running them (from repository root, no install or policy change):

```powershell
$root = (Get-Location).Path
foreach ($name in @('Convert_ISO_to_RVZ.ps1', 'Extract_RVZ_to_ISO.ps1')) {
    $path = Join-Path $root "Source\PowerShell\$name"
    $tokens = $null
    $errors = $null
    $null = [System.Management.Automation.Language.Parser]::ParseFile($path, [ref]$tokens, [ref]$errors)
    if ($errors.Count -ne 0) {
        $errors | Out-String | Write-Error
        throw "PowerShell syntax validation failed: $path"
    }
}
```

- Parsing does not validate process arguments, Win32 behavior, or filesystem semantics. Inspect Batch statically first; cmd.exe has no equivalent general parse-only guarantee, so execute only in a controlled Windows fixture. Do not invoke real main entry points before containment is established. Use cmd /d to avoid AutoRun in isolated child tests and controlled CWD/PATH; avoid global environment mutations.
- Use unique temporary root with input, output, tool, unrelated sentinel folders, no access to real image library. Use fake tool that records actual argument vector and writes synthetic content only under fixture; simulate verification text, process failures, pipe saturation, timeout, cancellation. Ensure fake rejects paths outside fixture and cannot be replaced by real DolphinTool on PATH. Stub recycling and prompts; assert no calls on failures. Cleanup only own fixture, never recursive delete through reparse targets. Use synthetic content; actual game images are unnecessary for wrapper tests.
- For actual integration require explicit authorization, a trusted installed DolphinTool version, expendable legally held images or appropriate synthetic disc fixtures, distinct output directory, recycling disabled, and user-owned backups. Record `--help`/actual version and command status, verify both directions, compare SHA-256 for any promised byte-identical round trip, and distinguish emulator playability from internal integrity. No copyrighted game payloads in repo or test artifacts.

## Regression matrix
| Area | Cases and assertions |
| --- | --- |
| Enumeration | Zero/one/many inputs, both formats, exact extension with case variation, `.iso.bak`/`.rvz2`, directory named like file, spaces/Unicode; recursive on/off with CWD different from source. |
| Mapping | Blank output per input vs flat custom root; same basename in two directories, trailing separators, UNC, path is file, nonexistent output, access denied, relative paths and aliases. |
| Literal names | Brackets, parentheses, `&`, `!`, `%`, caret; no wildcard reinterpretation, no shell injection, correct native arguments and exact filenames. |
| Tool location | Missing/invalid tool, launch failure, explicit path with spaces, decoy PATH executable; exact authorized binary used. |
| Arguments | ISO->RVZ compression settings and exact byte units; RVZ->ISO no compression settings; verify receives actual output; invalid codec/level/block rejected before writes. |
| Output safety | Existing valid destination, collisions, failed replacement, missing output with zero status, zero-length/partial output, pre-existing valid sibling near source; never delete unrelated data. |
| Verification | Nonzero convert; zero convert/nonzero verify; missing/conflicting marker; verification success with correct output; stale output and cancellation; no source recycling on any unsuccessful case. |
| Recycling | Default false; explicit true and verified committed output; failure/no consent/unsupported destination; record distinct recycle status. Use fake recycle sink, not the real bin. |
| Process lifecycle | Large stdout/stderr simultaneously, process start failure, long operation, timeout, cancellation, child pipes, correct exit-code capture, deterministic disposal; preserve completed items. |
| Batch UX | CHOICE Y/N/error/interruption; no-match; recursive root; mixed statuses; PAUSE and return without closing parent shell. |
| PowerShell UX | RawUI absent, N/EOF/invalid key, no-input warning, no-pause only if introduced; policy not changed; same host repeated invocation. |
| Compatibility | Windows PowerShell 5.1, PS7 if supported, cmd.exe, x86/x64 for native formatting if claimed; do not infer Windows behavior from Linux. |
| Documentation | Real defaults, four paths/versions, block-size warning, output policy, source-retention policy and no false claims of verified integrity. |

Report exact commands, environment, tool versions, observed exit codes, test counts and failures. Separate static validation, stub subprocess tests and real Dolphin integration; no invented pass results. If runtime is unavailable or task is static-only, give concrete commands for the owner and clearly mark them not executed. Do not change policy, install runtimes or disable diagnostics without permission.
