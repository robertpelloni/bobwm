# bobwm Builder Prompt

> **Provenance.** Robert (Dec 18, 2026) directed that this program's builder
> prompts be based on **bob prompt #1**. That canonical text was searched for
> on Dec 18, 2026 (workspace, memory, past conversations, GitHub code search)
> and **was not located**; it is not reproduced or substituted here. The full
> builder prompt for the toolkit itself lives in the btk repository
> (`BUILDER-PROMPT.md`), including the reserved bob prompt #1 slot. This file
> carries only bobwm's project-specific instructions.

## Project build instructions (Robert, Dec 18, 2026)

You are building **bobwm** — a window manager rebuilt with **bobui/btk**.

1. **References, not foundations.** `refs/gtk`, `refs/kwin`, and
   `refs/plasma-workspace` are behavioural and design references (the KDE
   side is KWin + Plasma Workspace). `refs/explorerexedecompiled` plus the
   private Explorer 19045 corpus are the explorer.exe reference — corpus
   material itself never enters this repo (clean-room wall; behavioural
   specs and function-map-derived tests only).
2. **Built on btk.** All UI is bobui/btk (`refs/btk`); file/data semantics
   come from BobCore. Do not grow a second toolkit or a second data core
   inside the window manager.
3. **Parity by default, nothing narrowed.** Window-management behaviour
   matches the references feature-for-feature where they agree; where they
   differ, the union wins and the difference is recorded, not silently
   resolved.
4. **Generic shell contracts.** Shell surfaces bind to the toolkit through
   the ShellBridge contract (interface on the toolkit side, concrete
   bindings here) per the Dec 16 seam agreement.
5. **Honesty of state.** Verified facts distinct from claims; tests assert
   real behaviour; commit and push when automated checks pass, stop and
   report on any failure.

---

## Build instructions — added Dec 18, 2026 (documentation only; no build run)
## Toolchain
Two build families: Meson + Ninja for the GNOME/Wayland line (mutter,
weston) and CMake + Extra CMake Modules for the KDE line (kwin,
plasma-workspace); the X11 line (i3, openbox, awesome, dwm) is plain
make/configure against XCB/Xlib headers. btk (the toolkit layer) is this
repo's own dependency and builds first.

## Build order (against the pinned references)
1. `btk/` at its pin — bobwm is built ON the toolkit, never beside it.
2. Standalone reference builds, one compositor/WM at a time, each in a
   nested session: `refs/weston` (Meson), `refs/mutter` (Meson),
   `refs/kwin` + `refs/plasma-workspace` (CMake/ECM), then the X11 set
   (`refs/i3`, `refs/openbox`, `refs/awesome`, `refs/dwm`).
3. The combined bobwm work starts only once every reference runs nested.

## Entry points
Meson: `meson setup build && ninja -C build`. KDE: `cmake -B build -G
Ninja && ninja -C build`. X11 WMs: their in-tree `make`. Nested test
sessions: `weston --backend=headless` or Xephyr for X11 — NEVER replace or
restart the developer's running session to test a window manager.

## Verification a builder runs first
1. Pin audit against .gitmodules and registry §5/§6.
2. Each reference compositor/WM launches in a nested/headless session and
   opens one client window — launch evidence, not build output, is the
   pass.
3. The explorer.exe reference line stays clean-room: behavioural specs
   only, no Microsoft code or assets cross into this repo.

**Standing constraints on any future build:** the pinned references are
read-only inputs — never edit inside a submodule; all combined code lands in
this repo's own tree. Licences are load-bearing: record provenance per
component before absorbing anything. Any failure stops and is reported;
nothing is claimed built on the strength of a command merely having run —
verification output is the evidence.
