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
