# Handoff

Where the work stands for the next session: what is in progress, and the Xbox 360 code
review's open items. A plan: each item is deleted as it is done, and the file with the last
([docs](DEVELOPMENT.md#docs)). The rules it works under are [`../AGENTS.md`](../AGENTS.md)'s;
the road ahead is [`ROADMAP.md`](ROADMAP.md).

## In progress

- **The PortMaster package**: pinned, `DX-portmaster.zip` in the workspace's release from the
  pins' run, the Smart Pro's own build and branch retired (2026-12-20). The Smart Pro plays it
  under spruceOS's PortMaster, the R36H under dArkOS4Clone's, the Brick with the layout for no
  sticks (the devices' table in the `portmaster` branch's port README); ROCKNIX is not run (the
  owner's, 2026-12-19). Next: the PortMaster-New pull request, the owner's, its
  testers for the firmwares not run here.

- **The launcher's window on the firmwares not here** (`portmaster`): the owner's testing
  thread on PortMaster's Discord. Its tester's RG40XX-H under muOS 2601.1, which had "No
  available video device" (2026-12-24), plays the package built at `2309396` (2026-12-26), the
  launcher's window and pads the firmware's SDL2's (the port README's The window and the pads),
  as the Smart Pro (fb0) and the R36H (KMSDRM) do. Run due: the Brick, the first run's pages,
  the pad, a game and the window back after it.

- **The tester's report, 2026-12-26** (`portmaster`): the game at 8 to 15 frames a second by
  eye (LPORT.41) and the right stick too quick (LPORT.42), both in [bugs.md](bugs.md); the
  package's `data` taken for where the game goes, so it ships `gamedata` with a note now. The
  R36H, the tester's GPU, measured for it (the port README's The R36H on OpenGL ES), the pad not
  read: 19.6 frames a second at Liberty Island's start, 15.5 with its governors on demand, 8.1
  on the software renderer, no setting reaching 30. A first table that day (24.6) was of the
  view up at the sky: the handheld's sticks read pinned at a corner at rest, the owner's to look
  at. Asked of the tester, through the owner: log.txt
  and the conf/state folder (in ports/deusex) after a game, which name the renderer that drew;
  the rate with muOS's governor for the port at performance; the stick's speed in the game's
  Settings, Controller. The owner's rulings (2026-12-26) are written (committed, not pushed,
  below): the engine tries its GL device where its Vulkan does not start, before the software
  device (DXEngine `main`, every port with a GL), run on the R36H, where a profile on Vulkan
  now draws by OpenGL ES at that profile's rate; a
  new profile of the game begins with DXController's right stick at half the mod's default,
  0.2, the half not yet judged by hand; `launcher.log` names the governors and clocks at a
  game's start, for testers' reports. Run due: the stick and the governors' line on a handheld,
  by the launcher of the next package; the engine's chain on Windows itself, on Android and on
  a firmware with no Vulkan loader. Still the owner's to rule: whether the port asks for the
  `performance` governors itself while the game plays. The R36H runs'
  scripts are in `build/portmaster/profile/r36h-20261226-padoff/`: each set in a scratch copy
  of the profile, the engine a hooks build beside it, EmulationStation stopped for it, which
  `tools/profile-maps.sh`, spruceOS's, does not do.

- **Committed, not pushed** (the owner's go-ahead due; then the engine's pins and each launcher
  branch's): DXEngine `main` `7fb727e9` (a GPU device that does not start gives way to the next
  in its chain) and `7d49c728` (the chain's check: a throw of the log's own at each of its
  lines, a start's throw that is no `std::exception`), `main` merged into its `android`
  (`75f40ece`) and its `xbox360` (`c7302832`, the README the console's own), both built
  warning-free; dxlauncher `portmaster` `c9d47cb` (a new profile's right stick,
  `launcher.log`'s governors, its docs with the chain and the R36H's table measured again),
  and the README's line of a renderer that does not start on `linux-x86_64` `27a272b`,
  `linux-aarch64` `2237088` and `windows-x86_64` `1328960`. `RELEASE-NOTES.md` is the next
  release's.

- **PortMaster's checker** (pmcheck) finds no error in the package. Its warning
  `legal.upstream`, raised by "decompiled" in this repository's README ("never copied as
  decompiled code") and by its `AGENTS.md` and `CLAUDE.md`, asks that the pull request say
  where the code comes from and how long the project has been public: the owner's words to the
  crew.

- **The CMake 4.5 fix on the console and the Air X** (the owner's, 2026-12-19): the release's
  `xbox360` and `android` apps run there, the fix having changed their host builds alone.

- **The site** (`port-ex-machina-site/`, beside the repositories and in none) follows the
  owner's review of 2026-12-17; its README says what it shows and what the owner ruled out.
  The owner hosts it himself, its address due: of its tools, `package.sh` packs the upload
  (`build/site/port-ex-machina-site.zip`), and `set-address.sh` gives the page its address
  when it has one.

- **The Xbox 360's runs due**: LPORT.27's second mod (its `-2`), then NET.49's and AUD.30's,
  by `build/scratch-keep/release-2026-12/xbox/runs/kit/README.txt` (their hooks, relay and
  timelines). X.19 can freeze the console mid-run, its clean-up never run: what a run changes is
  saved first and put back after (the kit's `restore-console.sh`). The console runs the clean
  build of the pins, the owner's files as they were before the runs.

- **ENG.76, a stall once a minute on a public server**, on the console, on one map: no cause
  in the logs. Its hook and how to run it are in
  [bugs.md](bugs.md#eng-the-engine-its-input-and-its-config):
  apply `build/scratch-keep/xbox360-hitch-hook.patch` to `DXEngine-xbox360`, build and deploy,
  `tools/netlog.py` running on the PC, play on DXMP_Smuggles2_revisited until it stalls; take
  the patch off before any commit (its lines are `TEMPORARY DEBUG TOOL`).

- **DXController's fork**,
  [JuggyMcNutty/DXController](https://github.com/JuggyMcNutty/DXController), pushed and released
  (`v1.6.1-pem.1`, the owner's go-ahead, 2026-12-12; branch `multiplayer-nav`), its clone
  `build/dxcontroller-src/src` on this machine alone. Beside the clone: `setup-gamedir.sh` (the
  game's System, the SDK's UCC and a Wine prefix) and `build-dxcontroller.sh`, which builds
  `DXController.u` under Proton against v1.6.1's `DeusEx.u` (`build/dxcap/dxc/`): UCC's
  batchexport of the stock source asserts in its class exporter, cause not found, so a change to
  the fork's `build/dxcontroller-src/src/DeusEx/Classes` overlay needs that solved first.
  `padpress.sh` presses the Air X's own pad over adb (`sendevent`). Its addition is offered
  upstream as [dsgls/DXController#9](https://github.com/dsgls/DXController/pull/9) (branch
  `multiplayer-screens-nav`, on dsgls's `master`, the same scripts), not run on the original
  `DeusEx.exe`: should dsgls take it and release, the launchers'
  `cmake/deps.lock` can go back to his release. On the Air X: the app's DXController.u (its
  files folder's app-data/dxcontroller) the fork's, which each APK install copies there (v1.6.1's,
  kept beside it as `.v161`, went when a test build's install copied the folder again,
  2026-12-20).
- **The "run due" items** ([ROADMAP.md](ROADMAP.md)): the tools are installed (weston, cage,
  mutter, fcitx5 with Mozc; Xvfb at `:77` for X11 runs, lavapipe for Vulkan); WIN.46's uinput
  device, `tools/dxcap/scroll2d.py`, is written beside `MouseLookConsole`, its run not made.

## The Xbox 360's code review

The review of the Xbox 360's port, its fixes pushed and pinned. Its reports, one a piece of
code, are on the development machine alone, in `build/review/reports/`: `E1` and `E2a`, `E2b`
(the engine's `xbox360` branch), `E3` to `E5` (the engine's `main`), `L1` to `L3` (the
launcher's `xbox360` branch and its port's folder), `W` (this repository's scripts and CI). An
item below names its report.

### Still to run

- **On the console**: the hand-back's fallbacks (lines past the launch data, an end for want
  of memory, an exception off the engine's thread), the launcher's stop said on its window,
  the Mods page while a profile is made, `consolecap.sh` since its fixes, and the game played
  by hand.
- **`main` against the original**, where the review's scripted runs did not reach: STAT CACHE's
  figures, the lip sync's lead timed on the console, the SDL3 mix loop, which the console alone
  builds.
- **Sanitizer runs of a net game**: a listen server's map change, a client's join, a demo's
  playback and an HX travel, the map's collection now within its load (`E5`).
- **On GitHub**: a pull request's run in DXEngine or the launcher into an `xbox360` branch.

### Upstream

The port's vulkan4xenon patch offered as
[vulkan4xenon#2](https://github.com/xenosworks/vulkan4xenon/pull/2), dropped once
[vulkan4xenon#1](https://github.com/xenosworks/vulkan4xenon/issues/1) is taken; xbdm's
screenshot of a title started from the dashboard
([xsdk#6](https://github.com/xenosworks/xsdk/issues/6),
[LUI.25](bugs.md#lui-the-launchers-screens-and-ui-kit)).

### Found and not yet fixed

The launcher's `xbox360` branch:

- **A mod's native code is not checked on the console** (`L1` C1): known and said in the
  branch's `docs/LAUNCHER.md`, the engine's features still naming `audit-natives`.
- **`DXLauncher.args`' words taken again at every hand-back** (`L1` C11): a development file's.
- **No host test of the console's pages** -- Welcome, Home and Mods as the console cuts them,
  the still pad -- nor of `src/platform/xbox360/`'s files but the game's start and
  `src/platform/xbox360/fs.c`'s rename (`test_xbox360_fs`) (`L2` 9).
- **`xbdm.py`'s sync trusts its manifest** for a file present at its size (`L3` C6).

### Suspected, for a run on the console

Not proven by reading; each wants the console.

- XAM's keyboard opened for the first signed-in user, not the pad in use (`E1` S1).
- The pad reaching the game while XAM's keyboard is open (`E1` S2).
- The title ending of itself with the keyboard or the Guide open, which xsdk's notes say hangs
  (`E1` S3).
- The light maps' 8-bit pages under the software device (`E1` S4).
- A scene shader's variant compiled at its first draw: a held frame in play (`E2b` 3.1).
- The engine's log's lines as DXLauncher's scanners take them (`L1` S3).
- The software renderer taken after the Vulkan one fails (`L2` S2, `L3` S4).
- A scripted run interrupted with the console's saves set aside (`L3` S5).

### Not reviewed

- The generated shaders of the launcher's renderer, `ports/xbox360/sdl3/vulkan/`'s header,
  against their GLSL sources.
- vulkan4xenon's shader translator, and the engine's texture uploaders on a big-endian machine
  beyond what the readback's review settled.
- The launcher's `src/core/` readers of the game's files for byte order, beyond a search for
  the pattern.
- DXEngine's `xbox360` branch for readers of what `main` has since changed: a texture's mips,
  a missing property's test.
