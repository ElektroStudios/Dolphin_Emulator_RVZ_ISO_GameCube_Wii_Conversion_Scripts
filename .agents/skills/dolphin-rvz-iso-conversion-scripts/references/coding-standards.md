# Coding standards and engineering discipline

## 1. General rules (all languages)

- Follow the actual language, version, framework and repository conventions; use idiomatic constructs rather than translating VB.NET style mechanically to another language. Match existing names, formatting, file organization and public contracts. Preserve encoding, BOM and line endings of existing files; use repository settings for new files. Avoid whole-file reformatting.
- Use English identifiers, comments, documentation, user-facing strings and diagnostics unless the project intentionally localizes them. Describe non-obvious intent and constraints rather than restating the code. Keep documentation consistent with behavior.
- Inspect callers, interfaces, inheritance, resource ownership, persistence formats, threading, cancellation, UI state and affected tests before changing behavior. Correct defects at their source; prefer a common fix to duplicated patches when semantics genuinely match. Do not remove working behavior to work around an undiagnosed defect.
- Validate real preconditions early, before partial mutations or expensive work. Use appropriate exceptions and meaningful parameter names; do not hide invalid input with silent returns or substitute defaults. A documented no-op, optional reference, cancellation or empty result can be a valid contract. Avoid redundant validation and speculative checks unsupported by the contract.
- Keep deterministic behavior, stable ordering where meaningful, clear ownership, bounded resource consumption and predictable cleanup. Dispose resources on every path; do not leak handles, streams, subscriptions, timers or temporary files. Use `Finally`/context managers or equivalent. Keep exception handling specific, preserve stack traces, and never catch-and-ignore genuine errors.
- Avoid recursion for potentially unbounded traversals; use an explicit stack/queue. Avoid unnecessary allocations, repeated enumeration, reflection and LINQ in hot paths. Preserve culture, comparison and numerical semantics when optimizing; benchmark before claiming a measurable improvement.
- Do not introduce needless dependencies, breaking API changes, broad refactors or analyzer suppressions. Fix applicable analyzer findings without weakening the rules; preserve legitimate existing narrowly scoped suppressions. If a new suppression is genuinely required (e.g. intentional negative fixture), justify it and keep its scope minimal.
- Protect credentials and private data; never hardcode tokens, passwords or personal paths. Use appropriate secure storage, parameterized queries, safe paths and input validation. For destructive filesystem/data operations, validate targets, preserve user data, and design recovery appropriate to the task. Avoid irreversible actions by default.

## 2. VB.NET defaults (only for VB.NET)

These are the owner's standing general conventions, not rules specific to an individual repository. Apply them to new or changed VB.NET code unless explicit user instructions or a more specific repository contract override them. Do not silently downgrade them to optional suggestions. Do not mechanically impose them on other languages or rewrite unrelated legacy code.

### File organization

- Start new hand-written VB files with:

```vb
#Region " Option Statements "

Option Strict On
Option Explicit On
Option Infer Off

#End Region
```

- Then `#Region " Imports "`, grouped System, then Microsoft, then third-party, then project, then test framework, with a blank line between groups. Omit empty groups and the Imports region when no imports are needed.
- Then the type, wrapped in its own `#Region`. Follow the region layout of neighbouring files. Preserve generated-file conventions and existing public declarations.

### Types and conversions

- Declare every variable, field, lambda parameter and return value with an explicit type. Never `Dim x = …`. Explicitly type method parameters and For Each iteration variables too.
- Make every conversion explicit (`DirectCast`, `TryCast`, `CType`, `CInt`…), chosen by the real type contract. Do not use a cast to conceal an incompatible type, truncate a pointer, or introduce overflow.
- Use `NameOf` for parameter and member names.

### Strings

- Use `$"..."` interpolation, never `&` concatenation for ordinary string construction, and `StringBuilder` for repeated concatenation. Preserve constant expressions and exact output contracts where interpolation is not legal or changes semantics; explain any exception rather than breaking compilation.
- Pass an explicit `StringComparison`/`StringComparer` to every comparison, search and string dictionary when the operation supports one. Select the comparison according to the real contract (ordinal for identifiers where appropriate, culture-aware for deliberate linguistic sorting). On a target without the relevant overload, use an equivalent supported operation rather than silently changing comparison semantics. Apply the same discipline to string sets and lookup keys.

### Enums and classes

- `<Flags>` enums use bit shifts: `1 << 0`, `1 << 1`, `1 << 2`, …, never literal single-bit values. Use the correct underlying type, e.g. `1UL << n` for ULong; zero and composite aliases retain their meaning. Native constants and existing public values must remain ABI-compatible.
- Give every class an explicit constructor. Static-only classes get a `Private Sub New()` unless a `Module` fits better. Preserve constructor accessibility and inheritance/serialization contracts; do not add redundant constructors to generated files.
- Make new classes not designed for inheritance `NotInheritable`. Never seal an existing extension point.

### Fail fast

- `Throw New ArgumentNullException(NameOf(x))` and its relatives (`ArgumentException`, `ArgumentOutOfRangeException`, `InvalidEnumArgumentException` as appropriate). Validate the actual contract, before mutations or expensive work.
- `If x IsNot Nothing Then …` that silently skips work when `x` should never be `Nothing` is forbidden. A truly optional value, expected lifecycle state (including virtual calls from base constructors), cancellation or documented no-op is not a redundant null guard. Never remove a necessary lifecycle check just to satisfy this rule.

### Async

- Every `Await` in library or non-UI code ends with `.ConfigureAwait(False)` when supported by the awaitable. Code that must resume on the UI thread or maintain a required STA/synchronization context keeps its context or marshals explicitly. Respect the test runner's actual context requirements.
- `Task.Yield()` has no `ConfigureAwait`. Never invent unsupported APIs; any necessary exception to the default must be justified by the actual continuation contract.

### Loops

- Loops over `GetFiles`/`GetDirectories`/`EnumerateFiles`/`EnumerateDirectories`, and other long-running loops in Windows desktop code, call `Thread.CurrentThread.Join(0)` inside the loop as the owner's established convention for mitigating `ContextSwitchDeadlock` in STA code. Preserve this pattern where applicable.
- `Join(0)` is not a general deadlock cure, asynchronous yield or replacement for background work. On STA it can pump COM and SendMessage traffic, so assess reentrancy, locks and partially-mutated state before using it. In contexts where pumping is unsafe or irrelevant (e.g. non-STA compute loops, non-Windows projects, or synchronization-critical sections), use the appropriate safe design and disclose the justified exception. Do not add `Application.DoEvents()` as a substitute.
- Avoid recursion for potentially unbounded traversal: prefer an explicit stack/queue. Avoid LINQ and avoidable allocations in hot paths; prefer explicit typed loops. Do not claim performance gains without evidence.

### Formatting and encoding

- Four-space indentation (`.editorconfig`). Preserve existing region structure, spacing and formatting conventions.
- New `.vb` files: UTF-8 **with BOM**, **CRLF**, unless the repository or neighbouring files specify otherwise. A repository with an intentional UTF-8 without BOM/LF policy retains that policy. Never change an existing file's encoding or line endings as an incidental edit; an explicit encoding-conversion task is the exception.

## 3. XML documentation format (VB.NET)

### Coverage

- Microsoft-style English XML docs on **every** new or changed member, private ones included: fields, constants, structure fields, P/Invoke declarations and their parameters, as well as types, enum members, constructors, properties, events and methods.
- Order: `<summary>`, `<param>`, `<returns>`, `<exception>`, `<remarks>` as they apply. Use `<typeparam>` and `<value>` when applicable to the actual declaration; never invent parameters or return values.
- Constructors use the standard texts:
  - `Initializes a new instance of the <see cref="T"/> class.`
  - `Prevents a default instance of the <see cref="T"/> class from being created.` for private constructors preventing instantiation.

### Placement and layout

- Exactly one `<summary>` per member. Never separate a doc block from its declaration (including its associated attributes).
- An empty section stays on one line: `''' <exception cref="X"></exception>`. Never write a multi-line empty section. Prefer a meaningful verified description to an empty placeholder; do not invent an exception just to add a section.
- `<exception>` tags are grouped with no blank `'''` lines between them, with one `'''` separator before the group and none left dangling before the declaration.
- Blank `'''` lines have no trailing space. No decorative dashed lines inside XML documentation. Keep XML valid and use the exact member/parameter names.

### Content

- Escape `&` (`&amp;H8000`), and escape other XML-sensitive characters where required.
- Document every exception you throw, and invent none: do not guess conditions you did not verify. Explain the real preconditions, behavior and ownership rather than merely repeating the implementation.

## 4. .NET compatibility and interop

### API availability

- Check every API against **each** real target and package version. A modern runtime having it means nothing for net48.
- On net48/net481, do not use these unless the project provides them deliberately and compatibly:
  - `ArgumentNullException.ThrowIfNull`, `Dictionary.TryAdd`, `Convert.ToHexString`, `SHA256.HashData`;
  - `String.Contains(Char)`, `Enumerable.Chunk`/`DistinctBy`;
  - Span/Memory overloads.
- Do not add packages just to get around the target. Where a project bans Span/ReadOnlySpan/Memory/ReadOnlyMemory types outright, follow that stronger rule. Check actual dependencies and language version as well as framework availability.

### Multi-target code

- Share common logic and isolate real differences with the existing `#If NETCOREAPP` / `#If NETFRAMEWORK` pattern, or the actual target symbols used by the repository. Do not invent symbols or introduce unnecessary branches.
- Check every target and the project includes. Preserve behavior parity wherever the platform contract permits it.

### GDI and P/Invoke

- GDI/GDI+ objects (`Pen`, `Brush`, `Font` you create, `GraphicsPath`, `StringFormat`, `Region`, `Bitmap`, `Graphics`) always go in `Using` blocks for local ownership. For objects intentionally owned by a longer-lived control, cache or component, dispose when replaced or when the owner is disposed. Never dispose borrowed objects (e.g. `PaintEventArgs.Graphics`, shared system pens or brushes, shared resources or a control's inherited Font).
- Preserve the owner's intent to avoid CA1806 and unused native results, **without changing the real ABI**. Declare a native void function as `Sub`; declare native non-void functions with the actual return type as `Function`. If a return value is genuinely irrelevant, intentionally discard it at the call site in a way compatible with the project's analyzer rules. If a result reports failure, check it instead. Never redeclare a non-void API as `Sub` merely to silence CA1806.
- Follow the real ABI, pointer width, struct packing, charset, `SetLastError`, calling convention, error semantics and ownership. Match native allocations with the correct release API and verify every acquisition and failure path; avoid assumptions based solely on x64 or x86.
- Read pointer-sized values through `IntPtr.ToInt64()` when extracting message words or examining the raw signed value. `ToInt32()` throws in 64-bit processes when the value does not fit. Preserve full pointer width; do not treat handles as ordinary integers or lose unsigned bits. See the checked-arithmetic examples below.

## 5. Desktop and WinForms projects (only when applicable)

### Responsiveness and input

- Keep the UI responsive: long I/O or CPU work never runs on the UI thread. Respect control thread affinity, cancellation, disposal, and STA/COM requirements.
- Prefer native behaviour, such as native editing, keyboard, selection and scrolling, over owner-drawn replacements. Do not lose existing interactions to fix a visual issue.
- Test focus, keyboard access, DPI scaling and resizing. Never hard-code sizes that only fit the developer's scaling (the owner uses 110%). Also check standard scaling and higher DPI where relevant. Do not claim support for per-monitor DPI merely because system DPI works.

### Dark title bar

- Apply `DwmSetWindowAttribute` (attribute 20 on supported Windows builds, with attribute 19 for older supported Windows 10 builds) in `OnHandleCreated`, never rely on `Load` for initial application. Reapply on handle recreation and handle native failure/unsupported versions appropriately.
- Enable it only when the effective Windows theme or the app's chosen theme is dark, according to the project's theme policy. When switching to light, clear the dark attribute and refresh the non-client area as necessary. Keep native title-bar state synchronized at runtime; do not force premature handle creation or introduce arbitrary startup delays/cloaking to hide defects.

### Progress bars

- A progress bar does not change colour during an operation. Only at the end: red on errors, yellow on warnings; use the normal/success colour for a clean completion as defined by the project. Preserve existing explicit cancellation and success semantics. Do not use transient per-item severity colours for a running progress bar.

### Theming

- When theming, check light and dark, enabled and disabled, read-only, focus, hover, selection and the designer. Check high contrast when supported.
- Use one palette, never ad-hoc colours per control. Preserve the original light theme and native behavior unless the task explicitly changes them. Use shared painting/state helpers where their semantics match and dispose GDI resources correctly.

### Designer files

- `*.Designer.vb` and `*.resx` belong to the designer: no runtime logic in `InitializeComponent`.
- Do not hand-edit them unless the task requires it, and never deliver them when the owner is editing them in Visual Studio. Coordinate any required designer change rather than overwriting work. Keep controls designer-loadable and preserve resource/partial-class registration.

### Visual verification

- A successful build or a static review is not visual verification. Say what the owner must look at, including relevant states, DPI, theme switches and native behavior. Never claim to have seen a Windows UI that was not actually rendered and inspected.

## 6. Scripts and console tools

### Automate repetitive work

- For repetitive or bulk work (many files, batch renames, audits, data extraction, preparing light input for an AI), deliver a ready-to-run script instead of describing the steps or merely offering to automate them. Use safe literal paths, deterministic outputs, validation and explicit error reporting. Do not execute destructive operations without authorization.

### Language order

1. PowerShell 5.1: use `-LiteralPath` for paths wherever the cmdlet supports it, and end with `PAUSE` for interactive execution. Provide a `-NoPause` switch when the script is also used by an agent, CI or other unattended execution. If a cmdlet has no literal-path parameter, use an appropriate literal-safe API (e.g. `System.IO.Directory.CreateDirectory`) rather than interpreting brackets as wildcards.
2. VB.NET console: for complex parsing, Roslyn or Win32. End with a message and `Console.ReadKey()` for interactive utilities. Use the target's actual API set and the strict VB conventions above.
3. Batch: only for trivial one-liners, ending with `PAUSE` for interactive use.

### Console tools

- Every newly written interactive console utility pauses at the end. For existing CLI contracts, piped/redirected input, automation, CI and non-interactive use, provide an explicit no-pause mode or omit the pause where it would block the documented workflow. Do not add an unconditional pause to a scriptable production CLI or change its exit-code contract.
- Human-facing file sizes are shown the way Explorer shows them (`StrFormatByteSizeW` on Windows), never as raw bytes by default. Preserve actual byte counts for machine-readable output, exact thresholds, diagnostics, comparisons or an explicit user request. On another platform, use an appropriate equivalent rather than inventing Win32 support. Verify the actual P/Invoke signature, units and native buffer capacity.

## 7. Pitfalls already paid for

These are general VB.NET and Windows pitfalls, not claims about bugs in the current repository. Apply the relevant checks when touching the corresponding code.

### Checked arithmetic in VB throws

- Converting the positive numeric value `&HFF88` with `CShort` overflows (depending on whether it is a constant, this can be diagnosed at compile time). Example: a mouse-wheel delta of -120 encoded in a 16-bit message word. Do not use a checked narrowing conversion to reinterpret unsigned bits as a signed value.
- `CByte(a.R + b.R)` can overflow. Convert the operands to `Integer` before arithmetic, then ensure the result is in range (e.g. clamp or average as the algorithm requires) before narrowing to `Byte`.
- To read a signed 16-bit word, mask first:

```vb
''' <summary>
''' Reads the low 16 bits as a signed integer without a checked narrowing overflow.
''' </summary>
''' <param name="value">The value containing the encoded word.</param>
''' <returns>The sign-extended value of the low word.</returns>
Private Shared Function SignedWord(value As Long) As Integer
    Dim word As Integer = CInt(value And &HFFFFL)
    Return If(word > &H7FFF, word - &H10000, word)
End Function
```

- Test positive, zero, negative and boundary words (`&H7FFF`, `&H8000`, `&HFFFF`), and both x86/x64 where relevant. For a high word, shift before masking; do not truncate the original pointer value.

### Silent crashes

- An exception thrown inside `IMessageFilter.PreFilterMessage` or a window procedure can close the app with no dialog, depending on the host and exception handling. In a test it may show up as "expected X, actual default", because the work after it never ran.
- Look for an exception before blaming anything else. Inspect debugger first-chance exceptions, actual message handling and test runner logs. Do not silently catch exceptions to mask the symptom; preserve valid error reporting, the native callback contract and cleanup.
