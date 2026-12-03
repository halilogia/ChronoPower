# TASKS.md — ChronoPower

Current work board. Mirror of `brain/tasks.md`; keep both in sync when items move.

## Active Sprint — v1.1

- [/] **Core Docs standardization** — complete the 9 root documents and keep them
  synchronized with `brain/`, `README.md` and GitHub.
  - [x] ARCHITECTURE.md, ROADMAP.md, CHANGELOG.md, README.md, SKILLS.md
  - [x] DESIGN.md (two-layer UI drift shield)
  - [x] AGENTS.md, KNOWLEDGE.md, TASKS.md
- [ ] **Process watcher mode** — arm a power action when a chosen `*.exe` exits.
  - Scope: picker UI, watcher service, reuse existing grace period.
  - Not started: no `ProcessWatcher` service exists yet.
- [ ] **Custom alert sound** — allow selecting a `.wav` for the grace period.
  - Scope: file picker, validation, fallback to system sound on failure.

## Backlog

- [ ] Localization infrastructure on `Resources.resx` (Turkish + English).
- [ ] Start with Windows (registry `Run` key or Task Scheduler entry).
- [ ] Windows toast notifications for armed/fired/cancelled tasks.
- [ ] Unit-test project for `MainViewModel` time resolution.
- [ ] Battery-aware profiles for laptops (defer action on low battery).

## Completed — v1.0

- [x] WPF MVVM skeleton with `ViewModelBase` and `RelayCommand`.
- [x] `PowerService` — shutdown, sleep, restart, hibernate, lock.
- [x] Countdown, at-time and idle scheduling modes.
- [x] Waitable-timer wake support with hardware capability probe.
- [x] Minimize-to-tray behavior and dynamic tray icon.
- [x] Single-instance mutex with window activation.
- [x] 30-second audible/visual grace period with cancel and extend.
- [x] Dark cyber theme: action cards, segmented tabs, sliders, toggles.

## Rules for This Board

- One item per line; no nested epics beyond two levels.
- `[ ]` todo, `[/]` in progress, `[x]` done. Only one `[/]` per person at a time.
- Every completed code task also lands in `CHANGELOG.md`.
- Keep this file under 100 lines; move finished history to `CHANGELOG.md`.
