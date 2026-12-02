# History, confirmed behavior and pending audit candidates

## Historical evidence (no private conversation supplied)
- `d7fd1c8` v1.0; changelog v1.1 clarifies Wii support without code changes. Keep both GameCube and Wii use cases.
- [`3bcde398`](https://github.com/ElektroStudios/Dolphin_Emulator_RVZ_ISO_GameCube_Wii_Conversion_Scripts/commit/3bcde39850378a112d789fd91e90bbd69e29ae6e), v1.2: configurable output directory for PowerShell, directory creation diagnostics, better block-size display, error detail, no-input warning and Batch rewrite. Do not regress custom output or error diagnostics.
- [`390c9bb`](https://github.com/ElektroStudios/Dolphin_Emulator_RVZ_ISO_GameCube_Wii_Conversion_Scripts/commit/390c9bb4fe178f087188907f94509a02973b33c2), recursive params fix: pass explicit input root and quoted wildcard in both BAT directions. `240d397` removes an accidentally committed unrelated Batch template. Never reintroduce the removed template as production code.
- `51dedfa` and `3a0cde0` v1.3 update scripts, warnings, display and docs; protect block-size warning and format-specific parameters. The changelog only promises minor aesthetic changes and warning; do not invent additional historical fixes.
- [`0deefc7`](https://github.com/ElektroStudios/Dolphin_Emulator_RVZ_ISO_GameCube_Wii_Conversion_Scripts/commit/0deefc7c9e633c82423a8caf28649ad1b7870fa7), v1.3.1: only BAT scripts add source/tool existence checks and version bump. Keep intent, but improve path and type checks. `42f4915` encoding update touches documentation/metadata, not script blobs. Subsequent README/funding commits do not establish new script behavior.

## Current static audit candidates (not reproduced)
| Priority | Evidence / risk | Required regression if addressed |
| --- | --- | --- |
| Critical data integrity | Both PowerShell failure branches reconstruct output with ChangeExtension(source.FullName), ignoring custom output root. A pre-existing valid sibling can be recycled while failed output remains. | Custom output and an unrelated pre-existing sibling: retain both original and sibling on failed convert/verify; clean only owned staging. |
| High | Verify exit code ignored; unanchored success text can override native error. | Verify nonzero with success text, zero with missing/conflicting marker, absent or stale output; never recycle source. |
| High | Both PS and BAT write direct to flattened target; same basenames can collide. Existing output may be destroyed on failure. | Distinct directories/case, collision with old output, failed conversion/verification, concurrent publish; retain valid previous content. |
| High | PS waits before reading either redirected pipe; possible deadlock, no timeout/disposal. | Fake child writes more than pipe capacity to both streams, fails, hangs or is cancelled. Drain and release owned resources. |
| High | BAT validates script-dir executable but invokes bare name; preflight path includes stray percent. | Different CWD/PATH decoy; correct trusted tool only; missing tool rejected. |
| High | BAT ignores DolphinTool result and ends 0; PowerShell errors generally also end 0 after switch. | Mixed success/fail batch, cancellation, missing inputs, verification failure; honest summary/status. |
| High | Recursive enumeration lacks explicit reparse boundary and destination identity checks. | Junction/symlink cycle, alias source/destination, output under input, external target untouched. |
| High | Failure cleanup asks any key; recycle exception on successful conversion is not handled with a meaningful outcome. | Cancel/no consent, recycle unavailable/fails; never permanent-delete or misreport. |
| High | BAT CHOICE statuses other than N fall through; no per-target overwrite policy. | Error/interruption/decline and existing output; no writes without appropriate consent. |
| Medium | `$overwriteConfirm` unused; comments mention wrong extensions. README uses inputDirectoryPath and recycle true, both differ from code. | Correct settings docs, safe default false, test actual prompt policy; distinguish variants. |
| Medium | PS output creation uses wildcard-aware path APIs and checks no Container type; BAT checks existence only and creates output first. | Bracketed paths, target path is file, source missing, directory creation failure; no partial mutation. |
| Medium | Process launch and output existence not validated beyond status; no bounded cancellation or file identity snapshot. | Failed Start, input disappears/changes, insufficient space, partial output, external modification. |
| Medium | `StrFormatByteSize` return long instead of pointer, unchecked result; locale-specific replacement; Add-Type collisions. | x86/x64 declaration against SDK, boundary sizes and repeated invocation. |
| Medium | Batch signed arithmetic and command expansion risk; PS native argument construction assumes valid settings. | Invalid codec/level/block size, 2 GiB boundary, whitespace and literal path metacharacters. |
| Medium | README suggests elevation and cross-platform Core; scripts use Windows-only APIs and unnecessary Process-scope policy attempt. | Ordinary non-admin Windows PowerShell 5.1 and Windows PS7 tests; document actual platform requirements, no policy changes. |
| Low | BAT search labels are reversed (ISO converter says RVZ, extractor says ISO); PS welcome says current working directory but defaults to script directory. | Display actual source, format and recursion settings; do not alter traversal to match a misleading label. |

Do not treat current unsafe behavior as a stable compatibility contract. Do not claim any candidate has been reproduced; this skill-only review did not execute conversion, verification or recycling. Avoid unrelated repairs unless requested; prioritize exact destination ownership and verification before compression tuning.
