# Configuration and format contracts

## Actual defaults (not README guesses)
| Setting | PowerShell | Batch |
| --- | --- | --- |
| Version | 1.3 | 1.3.1 |
| Source root | `$sourceDirectoryPath = "$PSScriptRoot"` | `SourceDirectoryPath=%~dp0` |
| External executable | `$dolphinToolFullPath = "$PSScriptRoot\DolphinTool.exe"` | checks script directory; invokes bare `DolphinTool.exe` (risk) |
| Recursive search | `$recursiveSearch = $false` | `DoRecursiveRVZSearch=False` in both directions |
| Output | `$outputDirectoryPath = ""` means alongside each input | `OutputDirectoryPath=%SourceDirectoryPath%`, flattened into that root |
| Overwrite | `$overwriteConfirm = $true`, declared but unused; existing target always prompts | no per-target confirmation |
| Source recycling | `$sendConvertedFilesToRecycleBin = $false` | absent |
| Conversion codec | `lzma2` | `lzma2` |
| Compression level | 9 | 9 |
| Block size | `32mb` = 33554432 bytes | 33554432 bytes |

- Only ISO-to-RVZ uses codec, compression level and block size; RVZ-to-ISO is an extraction via `convert --format=iso` without compression options. Do not pass RVZ compression settings to ISO extraction.
- Preserve settings names used by real code (`sourceDirectoryPath`, not README's `$inputDirectoryPath`). `overwriteConfirm` is a declared, documented intention, not a working switch. Implement its semantics only when requested, explicitly define false (skip existing or allow overwrite only by explicit policy) and test both values; do not equate no prompt with permission to destroy data.
- PowerShell lists `none`, `zstd`, `bzip`, `lzma`, `lzma2`; historical level table says bzip/lzma/lzma2 1–9, zstd 1–22. Batch table omits none. These are repository-documented values, not verified support for every Dolphin version. Query installed trusted DolphinTool help/documentation when implementing validation, including codec-specific level rules, block-size constraints and unsupported options. Do not invent a level range for none.
- Dolphin defaults documented by the project: zstd, level 5, 128 KB (131072 bytes). Script defaults intentionally differ. Preserve the warning from v1.3: larger than 128 KB may impair emulation depending on hardware; larger block sizes can increase memory requirements. The README's suggestion that 32 MB is generally safe on PC is not a universal compatibility or performance guarantee. Do not assert compression ratio, memory usage or runtime without measurements.
- `FileSizeHelper.FormatByteSize` uses embedded C# and Shlwapi to show Explorer-like sizes; preserve exact byte count alongside display. Batch `:FormatBlockSize` uses signed SET /A arithmetic and truncated tenths at 1024 and 1048576 thresholds. Do not confuse binary unit thresholds with decimal SI; test boundaries and invalid/overflow values before invoking the tool.
- Keep editable script settings and welcome text consistent with the actual behavior. Changing defaults, adding mandatory switches or unifying destinations between variants is a user-visible change. Keep the two conversion directions symmetric where appropriate, but do not erase intentional implementation differences.
