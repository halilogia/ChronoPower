# KNOWLEDGE.md — ChronoPower

Engineering memory: decisions, gotchas and facts that are expensive to rediscover.

## Architecture Decisions

### ADR-001 — WPF + strict MVVM, no UI framework
Chosen to keep the binary small and startup instant. All styling is hand-authored
in `App.xaml`; third-party UI libraries are rejected to avoid theme drift and
version coupling. Cost: every control style is ours to maintain.

### ADR-002 — Win32 interop confined to `Services/`
Power calls (`ExitWindowsEx`, `SetSuspendState`, `LockWorkStation`) and the
waitable timer are isolated behind `IPowerService`. This keeps the ViewModel
testable and makes the privileged surface auditable in one folder.

### ADR-003 — Cancellable grace period before every destructive action
A fixed final warning window (visual + optional sound) precedes shutdown,
restart, sleep, hibernate and lock. Safety outranks speed; the user must always
have a last exit. Never bypass it with `EWX_FORCE`.

### ADR-004 — Hardware wake via waitable timer
Wake-from-sleep uses a Windows waitable timer with `CreateWaitableTimer` and
`SetWaitableTimer`, not `Task Scheduler`. It is lighter and does not create
scheduled-task residue. Support is probed and surfaced as `SupportsWakeTimer`.

### ADR-005 — Single instance with activation
A named mutex guards startup. A second launch signals the existing process and
brings its window forward; duplicate timers would otherwise race.

### ADR-006 — Three scheduling modes, one state machine
Countdown, at-time and idle all resolve to a single `TargetDateTime` plus a
1-second `DispatcherTimer` tick. Mode differences live in input parsing, not in
separate timer loops. This avoids drift between modes.

## Gotchas

- **Idle mode resets on any input.** `GetLastInputInfo` returns tick counts that
  wrap after ~49.7 days; always compute deltas with unsigned arithmetic.
- **System sleep does not fire UI timers.** After resume, recompute remaining
  time from wall-clock `TargetDateTime`; do not trust tick accumulation.
- **`SetSuspendState` needs the right privilege.** Hibernate silently degrades
  to sleep when hibernation is disabled in Windows power settings.
- **Tray icons must be disposed.** Recreating `NotifyIcon`-style handles without
  disposing leaks GDI objects; `AppIconGenerator` owns their lifetime.
- **Wake timers are hardware/firmware dependent.** Some laptops ignore RTC wake
  in battery mode; the UI must state this rather than promise success.
- **WPF `CornerRadius` does not clip children.** Add `ClipToBounds` or wrap
  content when a child could paint outside a rounded border.
- **Tabular digits matter.** The 50px countdown must keep a fixed digit width or
  the layout visibly jitters each second.

## Build & Environment

- Requires Windows 10/11 x64 and the .NET 9 SDK.
- `dotnet build -c Release` is the canonical check; `dotnet run` for manual QA.
- Publish output is produced under `publish/`; do not commit binaries.
- The design tokens live in `DESIGN.md`; the implemented values live in
  `App.xaml`. When they disagree, `App.xaml` is the truth and the doc is updated.

## Known Limitations

- UI strings are Turkish-only today; localization is on the roadmap.
- No elevation prompt: actions that need admin rights may fail silently at the OS
  layer, so failures must be reported through `StatusMessage`.
- No unit-test project yet; verification is build + manual scenario checks.
