# bobwm

**bobwm — the window manager rebuilt with bobui/btk.**

Status: **STAGING (2026-12-18)** — repository created and reference submodules
pinned under Robert's Dec 18, 2026 direction. No implementation work yet;
bobwm is built after the btk/blib toolkit staging is reported and the lines
merge as bobui/bui/btk.

## Reference submodules (`refs/`)

| Path | Source | Pin |
|---|---|---|
| refs/gtk | GNOME/gtk | d16ea3818d40a6ef21b85dad5b6b95abf65a9a71 |
| refs/kwin | KDE/kwin | bd09b46e7e55c71d1833848c45b72b91b19309b0 |
| refs/plasma-workspace | KDE/plasma-workspace | 337e59252d4956412344284c3d29bb51b92e327a |
| refs/btk | robertpelloni/btk | f0a92ba6c40c5ba43881e9dbb3436de5a6f4d513 |
| refs/explorerexedecompiled | candlestixxx/explorerexedecompiled | 6896c2e8f3b7d622a85f00de4b0b669879e37ef2 |

## About the explorer.exe reference

Robert's direction names gtk, kde, and explorer.exe as bobwm's references.
explorer.exe is a Microsoft binary, not a repository, so it cannot be a git
submodule. It is represented two ways, both behind the clean-room wall:

- `refs/explorerexedecompiled` — the decompilation-pipeline repo, as the
  public reference harness.
- The private **Explorer19045Corpus** (binaries, PDBs, function maps) — never
  committed to any repository. Only behavioural specifications and
  function-map-derived tests may cross into this repo, through the
  explorerexedecompiled lane's split registry
  (`~/workspace/explorer-os-split/SPLIT-REGISTRY.md`, §5.5).

## Build direction

bobwm is implemented with **bobui/btk** — the super toolkit from the
bcs/bqt/bgtk line, merged with blib. Window management, shell chrome, and the
Explorer redo's shell surface all build on that one toolkit, with BobCore
underneath for file/data semantics.
