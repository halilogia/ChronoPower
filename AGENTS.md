# AGENTS.md — ChronoPower

Working agreement for AI agents and contributors. Read before touching code.

## 1. Project Facts

- **Product:** Windows power scheduler — shutdown, sleep, restart, hibernate, lock.
- **Stack:** .NET 9 (`net9.0-windows`), WPF, strict MVVM, no external UI packages.
- **Layout:** `App.xaml` (resources/theme), `MainWindow.xaml` (view), `ViewModels/`,
  `Models/`, `Services/` (all Win32 interop), `Converters/`.
- **Source of truth:** `ARCHITECTURE.md` for layers, `DESIGN.md` for UI tokens.

## 2. Hard Rules

1. **MVVM boundary.** No power logic, timers or OS calls in code-behind or XAML.
   Code-behind may only handle window chrome, tray lifecycle and view-only events.
2. **P/Invoke isolation.** Every `[DllImport]` lives in `Services/`. `Models/` and
   `ViewModels/` must never reference `user32.dll`, `powrprof.dll` or `kernel32.dll`.
3. **No new packages.** Solve with BCL and existing Win32 APIs. Ask before adding
   any NuGet dependency.
4. **Grace period is sacred.** A destructive action must remain cancellable for
   the final warning window. Never call `EWX_FORCE` before that window closes and
   never remove the cancel path.
5. **File budgets.** Core docs ≤ 200 lines; C# files target ≤ 400 lines, hard
   limit 500. Split by responsibility instead of growing a file.
6. **No swallowed errors.** Catch blocks must log or surface a reason; no empty
   `catch { }`.
7. **Single instance.** Do not weaken the mutex/activation logic in `App.xaml.cs`.

## 3. Change Workflow

1. Read the relevant file (and `DESIGN.md` for any UI change) before editing.
2. Make the smallest diff that satisfies the request; preserve comments and
   unrelated structure.
3. Update UI only through existing `App.xaml` styles or new tokens added there.
4. Run `dotnet build -c Release`; fix warnings introduced by your change.
5. Update `CHANGELOG.md` and mark the matching item in `TASKS.md`.
6. Commit only after the build is clean. No destructive git commands.

## 4. Definition of Done

- Release build passes with zero errors.
- Behavior verified at 800×700 and default 870×780 window sizes.
- Countdown, cancel, and wake-timer paths still work for every power action.
- Docs reflect the change (CHANGELOG, TASKS, and DESIGN if visuals changed).

## 5. Where Things Live

| Concern | File |
| :--- | :--- |
| Colors, buttons, toggles, sliders, scrollbars | `App.xaml` |
| Window layout and card templates | `MainWindow.xaml` |
| Countdown/progress state, commands | `ViewModels/MainViewModel.cs` |
| Shutdown/sleep/restart/lock calls | `Services/PowerService.cs` |
| Idle detection | `Services/IdleDetector.cs` |
| Tray icon rendering | `Services/AppIconGenerator.cs` |
| Design tokens and UI rules | `DESIGN.md` |

## 6. Things Agents Get Wrong Here

- Adding Material/Fluent packages for a control that already has a style.
- Putting a `DispatcherTimer` in the view instead of the ViewModel.
- Hiding the cancel button during the grace period.
- Replacing tabular numerals with proportional ones in the countdown.
- Hardcoding a hex that duplicates an `App.xaml` brush.

## Hafıza
- Oturum başında .agents/memory/MEMORY.md indeksini oku.
