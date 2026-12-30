# bobwm

**bobwm — the window manager / shell layer**, built on bobtk.

## Status — Dec 29, 2026

Layer 3 of BDK. bobwm is the window-manager and shell layer: the Explorer redo's shell surface builds here, on the bobtk toolkit, with BobCore underneath for file/data semantics. Its reference set covers the major window managers and shells, the Windows shell-companion ecosystem (ExplorerPatcher, Open-Shell, Windhawk, TranslucentTB, EarTrumpet, Cairo Shell, Rainmeter, Explorer++), win4wine (the Wine-shell reference), and the toolkit itself.

No implementation work has been run. On Dec 20, 2026 Robert chose Explorer decomp testing ahead of running bobwm; bobwm stays parked behind that priority as well as the general build park.

**Build state: PARKED by Robert's standing ruling.** The BDK build is parked — the structure below is intact and held for the build when Robert authorizes it. Parked is not abandoned, and nothing in this repository is under active development.

**Program:** BDK (Bob Development Kit), United Beats Technology Company (United Beats LLC). Layer record: the BDK split registry, held by the BDK hub lane.

## Pinned references (21)

| Path | Source | Pin |
|---|---|---|
| refs/awesome | https://github.com/awesomeWM/awesome.git | e63e0dedf65a8db77fbc07d0ad952f770f04b719 |
| refs/bobtk | https://github.com/robertpelloni/bobtk.git | dcdef363b64437e955459d40b42e11c867774ae8 |
| refs/cairoshell | https://github.com/cairoshell/cairoshell.git | 8a589397a20d9d6cca772d0690b9b8b878964fa9 |
| refs/dwm | https://git.suckless.org/dwm | ab7a3371496c1ac2c1b7c8d40851abb921bf9b98 |
| refs/eartrumpet | https://github.com/File-New-Project/EarTrumpet.git | 3e76d9128c4d6279edcbcc421396dd8cd0097d85 |
| refs/explorerexedecompiled | https://github.com/candlestixxx/explorerexedecompiled.git | 6896c2e8f3b7d622a85f00de4b0b669879e37ef2 |
| refs/explorerpatcher | https://github.com/valinet/ExplorerPatcher.git | 7f9e2b600e87546fc1e88b9f2470b8f711cb5f36 |
| refs/explorerplusplus | https://github.com/derceg/explorerplusplus.git | f955bf46761085f3f5b1cf1c8c961ecc0b08f530 |
| refs/files | https://github.com/files-community/Files.git | e6c8539a3d52a8ab932d84b8c467593160041834 |
| refs/gtk | https://github.com/GNOME/gtk.git | d16ea3818d40a6ef21b85dad5b6b95abf65a9a71 |
| refs/i3 | https://github.com/i3/i3.git | 8a97b0feaf1aefc1a3a9828c29df8d540344f741 |
| refs/kwin | https://github.com/KDE/kwin.git | bd09b46e7e55c71d1833848c45b72b91b19309b0 |
| refs/mutter | https://github.com/GNOME/mutter.git | 41875922dabba1b03afd2edf3a5b5da8ad02ef9a |
| refs/open-shell | https://github.com/Open-Shell/Open-Shell-Menu.git | 729c3686d093da88ac70095aff18d09f4f1352cf |
| refs/openbox | https://github.com/danakj/openbox.git | 3a2fbc65186c54855915490ec3d0b4b2ddc079ea |
| refs/plasma-workspace | https://github.com/KDE/plasma-workspace.git | 337e59252d4956412344284c3d29bb51b92e327a |
| refs/rainmeter | https://github.com/rainmeter/rainmeter.git | 0495f4f0062b515f8bb51acd839b94b3c1f00753 |
| refs/translucenttb | https://github.com/TranslucentTB/TranslucentTB.git | 62276f0d1b43be03ada0ae90063f2cb95a74c2f3 |
| refs/weston | https://gitlab.freedesktop.org/wayland/weston.git | 13ee7328333af1300335eaa56946f021325185e3 |
| refs/win4wine | https://github.com/mikuta0407/win4wine.git | fe24bd4e4ca8bb01528b5f7c3658979dd41c0ea7 |
| refs/windhawk | https://github.com/ramensoftware/windhawk.git | 929b711c063b7b976b3e1727bde30dd34823e68c |

## Clean-room wall

explorer.exe is a Microsoft binary, not a repository, and cannot be a submodule. It is represented by `refs/explorerexedecompiled` (the public decompilation-pipeline harness) and by the private Explorer corpora (19045 and 26100: binaries, PDBs, function maps — Ghidra-complete and decomp-tested Dec 20, 2026), which never enter any repository. Only behavioural specifications and function-map-derived tests may cross into this repo.
## Build instructions

See [BUILDER-PROMPT.md](BUILDER-PROMPT.md). No build has been run; the parked state above governs.

## License

No LICENSE file in this repository as of Dec 29, 2026. Each pinned upstream carries its own license in its own tree; any combination built from this shelf inherits the strictest license among its members.
