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

## Added Dec 18, 2026 — window-manager references (Robert's ruling)

| Path | Source | Pin |
|---|---|---|
| refs/mutter | GNOME/mutter | 41875922dabba1b03afd2edf3a5b5da8ad02ef9a |
| refs/weston | gitlab.freedesktop.org/wayland/weston | 13ee7328333af1300335eaa56946f021325185e3 |
| refs/i3 | i3/i3 | 8a97b0feaf1aefc1a3a9828c29df8d540344f741 |
| refs/openbox | danakj/openbox | 3a2fbc65186c54855915490ec3d0b4b2ddc079ea |
| refs/awesome | awesomeWM/awesome | e63e0dedf65a8db77fbc07d0ad952f770f04b719 |
| refs/dwm | git.suckless.org/dwm | ab7a3371496c1ac2c1b7c8d40851abb921bf9b98 |

## Dec 18, 2026 — toolkit pin updated

The toolkit reference was renamed with its repo: `refs/btk` (the pre-merge
staging pin) is now `refs/bobtk`, pointing at robertpelloni/bobtk's current
HEAD — the merged toolkit (bobtk + blib, 35 references) as renamed on
Dec 18, 2026.
