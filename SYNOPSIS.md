# KineticWE — Synopsis

> Read-only survey performed 2026-11-30. No build, test, install, fetch, or
> state-changing command was run. Git remote-tracking refs are as last fetched,
> not freshly checked. The working-tree changes described under
> [Nix integration](#configuration--runtime-integration) and
> [Current state](#current-state) are uncommitted and were only parse-checked
> (`nix-instantiate --parse`), never evaluated or built.

## Purpose

KineticWE is a Wayland desktop environment built around a fork of KDE KWin,
adding native tiling while keeping a conventional desktop feel. The compositor
is paired with a vendored fork of the Noctalia shell (`noctalia-kwe`) and a
rebranded `xdg-desktop-portal-kde` backend, with the stated goal of running no
KDE helper daemons (only KDE libraries) and managing desktop settings from one
app, Kinetic Settings (`README.md:3-5`, `docs/kineticwe-2.0.md:3-51`). It is
explicitly beta software and its README carries an LLM-generated-code
disclaimer (`README.md:14-33`).

## What it does

- **Native tiling in the compositor.** A `TilingController` supports seven
  layouts: MasterStack (default), Stacked, CenterTile, Monocle, AutoGrid,
  Columns, and Emerge, a scrolling-strip layout (`src/tiles/layoutengine.h:36-44`,
  `src/kcms/tiling/tilingsettings.kcfg:5-25`, `docs/emerge.md:1-40`). Tiling is
  configured per output and virtual desktop, with gaps, borders, shadows,
  corner radius, keyboard focus/swap/move verbs, mouse resize, float-only
  workspaces, and a D-Bus `/Tiling` interface (`src/tiling/tilingcontroller.h:40-200`).
- **A full desktop shell.** The vendored Noctalia 5.6.0 fork supplies bars,
  dock, launcher, control centre, notifications, wallpaper, lock screen,
  session actions, clipboard history, OSDs, tray, and desktop widgets
  (`shell/noctalia/VERSION`, `shell/noctalia/README.md:30-40`).
- **Kinetic Settings.** A settings module compiled into the shell, with pages
  for Title Bars, Icons, Cursors, Fonts, Animations, Desktop Effects, Shadows,
  Blur, Keyboard, Mouse, Touchpad, Keybinds, Displays, Hot Corners, Window
  Behavior, Workspaces, Tiling, Window Rules, Default Apps, Autostart, and
  Accessibility (`shell/noctalia/kinetic-settings/src/kinetic_settings_window.cpp:1509-1560`).
- **First-party window decoration.** The `org.kineticwe.decoration` KDecoration3
  plugin is the only decoration engine, with four built-in variants; Aurorae
  and Plastik support were dropped (`src/plugins/kineticdecoration/`,
  `docs/kineticwe-2.0.md:128`).
- **KDE-free session orchestration.** `start-kineticwe.sh` launches
  `kinetic-we --xwayland`, the freedesktop portal frontend, PipeWire, and the
  shell, while explicitly dropping plasmashell, kded, ksmserver, PowerDevil,
  upowerd, and a standalone kglobalacceld. `kbuildsycoca6` remains only as a
  one-shot login rebuild, not a running kded module
  (`scripts/start-kineticwe.sh:1-30`, `:239-249`, `:254-292`, `:437-453`).
- **Embedded global shortcuts.** `KGlobalAccelD` runs inside the compositor and
  owns `org.kde.kglobalaccel`; `NoctaliaSettings` registers shell/audio/media/
  brightness shortcuts and invokes `noctalia-kwe msg ...`
  (`docs/kineticwe-2.0.md:61`, `src/noctaliasettings.cpp:31-100`).
- **Its own portal backend.** `xdg-desktop-portal-kwe` is a rebranded fork of
  xdg-desktop-portal-kde v6.7.4, exporting
  `org.freedesktop.impl.portal.desktop.kwe` and `UseIn=KineticWE`
  (`portal/xdg-desktop-portal-kwe/data/kwe.portal`,
  `portal/xdg-desktop-portal-kwe/data/kineticwe-portals.conf`).
- **XWayland and the inherited KWin feature set** (effects, scripting, screen
  casting, input, DRM/GBM backends, KCMs) remain in the tree under `src/`.
- **Multiple packaging paths:** Fedora COPR RPM, Arch PKGBUILD/repo, Debian
  packages, and a Nix flake with NixOS/Home Manager modules
  (`README.md:37-281`, `PKGBUILD`, `lgl-kineticwe-copr/kineticwe.spec`,
  `debian/`, `flake.nix`).

## Architecture & layout

| Path | Role |
|---|---|
| `src/` | The compositor (KWin fork). Entry points are `src/main.cpp` and `src/main_wayland.cpp`; the installed compositor binary is `kinetic-we` (`src/CMakeLists.txt:426`). |
| `src/workspace.cpp/.h` | Workspace singleton; constructs and drives `TilingController` (`src/workspace.cpp:323-324`, `:893-894`, `:1034-1035`). |
| `src/tiling/` | `TilingController`, tiling rules, state, and the `/Tiling` D-Bus interface. |
| `src/tiles/` | `TileManager` plus the layout engines (`masterstack`, `columnslayout`, `emergelayout`, etc.) and tile primitives. |
| `src/kcms/` | KDE-style settings modules (tiling, rules, effects, decoration, etc.). Tiling settings schema lives in `src/kcms/tiling/tilingsettings.kcfg`. |
| `src/plugins/` | KWin effects and the first-party `kineticdecoration` plugin. |
| `src/wayland/`, `src/backends/`, `src/scene/`, `src/opengl/`, `src/vulkan/` | Protocol implementations, DRM/Wayland/X11 backends, scene graph, and renderers inherited from KWin. |
| `shell/noctalia/` | Vendored Noctalia shell fork (about 55 MB in this checkout), built with meson as `noctalia-kwe`; `kinetic-settings/src/*.cpp` is compiled into that binary (`shell/noctalia/meson.build:1005-1046`). |
| `portal/xdg-desktop-portal-kwe/` | Rebranded portal backend, built with CMake as `xdg-desktop-portal-kwe` (`portal/xdg-desktop-portal-kwe/src/CMakeLists.txt:6`). |
| `scripts/` | Session launcher, config migration/seeding helper, systemd user units, session desktop templates. |
| `data/` | Icons, category files, and overrides that hide selected Plasma KCMs (`data/kinetic-hidden-kcms/`). |
| `autotests/`, `tests/` | KWin unit/integration tests and helper clients. |
| `doc/`, `docs/` | Upstream KWin documentation plus KineticWE design/plan documents. |
| `po/`, `LICENSES/` | Translations and REUSE licence texts. |
| `PKGBUILD`, `lgl-kineticwe-copr/`, `debian/`, `nix/`, `ci/`, `arch/` | Distribution packaging, CI, and the signed Arch binary repo. |
| `build-*.sh`, `install-arch.sh`, `*-deps.sh` | Large user-run build/install helpers (do not execute as an agent). |

**Control/data flow.** At login, `start-kineticwe.sh` sets the session
environment, points only the compositor's `XDG_CONFIG_HOME` at
`~/.config/kineticwe`, runs `kineticwe-config-setup`, starts `kinetic-we`, waits
for its Wayland socket, publishes the environment to systemd, starts
`kineticwe-session.target`, the portal frontend, PipeWire, and
`kineticwe-shell.service` (`scripts/start-kineticwe.sh:62-78`, `:212-253`,
`:254-292`, `:317-453`). Within the compositor, `Workspace` passes window
add/remove events to `TilingController`, which resolves a layout for each
(output, desktop), drives the matching `LayoutEngine`, and applies geometry
through `TileManager`. Settings are read from `kineticwe.kwe`; the shell's
Kinetic Settings module writes those files and calls compositor D-Bus for live
changes (`docs/kineticwe-2.0.md:263-266`, `shell/noctalia/kinetic-settings/src/compositor_dbus.cpp`).
The shell talks to the compositor through Wayland, its `noctalia-kwe msg` IPC,
and the embedded global-shortcut daemon; the portal talks to the compositor via
KWin D-Bus interfaces and the `zkde_screencast_unstable_v1` protocol
(`docs/kineticwe-2.0.md:69-82`, `:293-307`).

**Vendored/third-party/generated areas to treat carefully:** `shell/noctalia/`
is a git-subtree import of Noctalia (`docs/kineticwe-2.0.md:392`), with
`shell/noctalia/third_party/` (fzy, luau, material-color-utilities) and
`src/3rdparty/` (xcursor, colour-temperature helper) vendored. Wayland protocol
headers and other build outputs are generated into build directories, not the
source tree. `Testing/Temporary/LastTest.log` is a tracked, essentially empty
ctest log.

## Tech stack & dependencies

- **Compositor:** C++23, CMake ≥ 3.16, Qt 6.10+, KF6 6.27+, KDecoration3,
  KWayland, Plasma Wayland protocols, libdrm/GBM/EGL/OpenGL/Vulkan, libinput,
  libdisplay-info, PipeWire, systemd/libsystemd, KScreenLocker, XKB, XCB/X11
  and Xwayland (`CMakeLists.txt:1-13`, `:58-440`). Qt private APIs are used, so
  builds are tied to the exact Qt version (`README.md:144-146`).
- **Shell:** C++23, meson ≥ 1.1, Wayland and OpenGL ES with no Qt/GTK
  dependency; dependencies include sdbus-cpp, PipeWire, wireplumber, polkit,
  PAM, libsecret, libsndfile, tomlplusplus, optional upower/ddcutil, and
  libqalculate (`shell/noctalia/meson.build:1-12`,
  `docs/kineticwe-2.0.md:86-88`).
- **Portal:** C++/Qt 6/KF6/CMake, derived from xdg-desktop-portal-kde 6.7.4
  (`nix/portal-kwe.nix:10`, `portal/xdg-desktop-portal-kwe/src/CMakeLists.txt`).
- **Nix:** flake inputs are nixpkgs unstable, flake-utils, and upstream
  noctalia; packages are built with ccache-friendly stdenv and in-tree shell
  sources (`flake.nix:1-149`).
- **Pinned external pieces:** kdecoration, kglobalacceld, a patched KConfig
  compiler, and the Noctalia greeter are pinned by commit in the RPM spec and
  PKGBUILD (`PKGBUILD:167-178`, `lgl-kineticwe-copr/kineticwe.spec:1-40`).

## Build, run & test

**Not executed in this survey.** The documented paths are:

- **Arch:** `./install-arch.sh` builds and installs the four split packages;
  `--local-dev` installs into `~/.local`; `--update` rebuilds only changed
  components (`install-arch.sh:1-46`). `./install-arch.sh --help` is the only
  command the repo's agent rules allow.
- **Fedora/RPM:** `./build-rpm-dev.sh --kwin-only` for compositor-only work,
  `--noct-only` for shell work, `--binary` for an incremental cmake build, and
  `--full` for the full install; it builds inside a `fedora:44` distrobox
  (`build-rpm-dev.sh:10-50`). Production RPMs come from
  `lgl-kineticwe-copr/kineticwe.spec`.
- **Debian:** `./build-deb-stable.sh`, `--sid`, `--quick`, `--update`
  (`build-deb-stable.sh:52-85`).
- **Nix:** `nix build`, flake packages `kinetic-we`, `session`, `noctalia`,
  `kdecoration`, `kglobalacceld`, and `xdg-desktop-portal-kwe`
  (`flake.nix:114-147`); developer install notes are in
  `docs/nix-dev-install.md`.
- **Manual CMake:** the inherited KWin instructions are `mkdir _build && cd
  _build && cmake .. && make`, followed by running the built
  `kwin_wayland` in a nested `dbus-run-session` (`CONTRIBUTING.md:78-112`).
  For this fork the binary target is `kinetic-we`.
- **Run:** install a package/flake output, then select **KineticWE** in the
  display-manager session menu or run `start-kineticwe` from a TTY
  (`README.md:55-56`, `:274`).
- **Tests:** KWin uses ctest; `doc/TESTING.md:20-48` recommends
  `dbus-run-session xvfb-run ctest` from the build directory. However, every
  package build passes `-DBUILD_TESTING=OFF` (`PKGBUILD:322` and following,
  `lgl-kineticwe-copr/kineticwe.spec:336`, `nix/kinetic-we.nix:204`,
  `debian/rules:43`), so packaged builds neither compile nor run
  `autotests/integration/`. The shell has its own meson test suite under
  `shell/noctalia/tests/`, run via `just test` (`shell/noctalia/justfile:48`).
- **CI:** GitHub `PR check` runs `bash -n`, shellcheck, actionlint, then builds
  all Arch packages (`.github/workflows/pr-check.yml:16-96`). The `Arch repo`
  workflow publishes a signed pacman repo and runs a 12-hour ABI watch for Qt
  private-API changes (`.github/workflows/arch-repo.yml:1-40`). A KDE CI
  configuration exists (`.kde-ci.yml`) but its runners are KDE infrastructure;
  it is inferred not to run on this GitHub fork.

## Configuration & runtime integration

- **Compositor config root:** `~/.config/kineticwe/`, selected by the session
  script via `KWE_CONFIG_HOME`; the compositor's `KWIN_CONFIG` is
  `kineticwe.kwe` (`scripts/start-kineticwe.sh:62`, `src/config-kwin.h.cmake:23`).
  The root holds `kineticwe.kwe`, `rules.kwe`, `keybinds.kwe`,
  `custom-keybinds.kwe`, `appearance.kwe`, `kinetic-settings.kwe`,
  `kglobalaccelrc`, `kglobalshortcutsrc`, `kineticweoutputconfig.json`,
  `session/`, and a `kdeglobals` symlink (`docs/kineticwe-2.0.md:190-205`,
  `scripts/kineticwe-config-setup:43-68`).
- **Shared config:** `~/.config/kdeglobals` remains in the real config home;
  the compositor reads it through `KWE_REAL_CONFIG_HOME`
  (`scripts/start-kineticwe.sh:78`, `src/config-kwin.h.cmake:30-46`).
- **Other environment variables:** `INSTALL_PREFIX`, `KWE_REAL_CACHE_HOME`,
  `KWE_SCOPED_ENV` (prefix builds with a different Qt/KF6),
  `KWE_QT_PLUGIN_PATH`/`KWE_QML_IMPORT_PATH`, `QT_QPA_PLATFORMTHEME=qt6ct`,
  `XDG_CURRENT_DESKTOP=KineticWE`, and `XDG_SESSION_DESKTOP=KineticWE`
  (`scripts/start-kineticwe.sh:47-56`, `:112-171`).
- **Session identity / services:** `kineticwe-session.target` pulls in
  `graphical-session.target` and soft-wants PipeWire; `kineticwe-shell.service`
  runs `noctalia-kwe` with a compositor-PID guard and `Restart=always`
  (`scripts/kineticwe-session.target`, `scripts/kineticwe-shell.service.in`).
  `kineticwe-workspace.target` still exists for a curated Plasma-service
  session, but the 2.0 launcher uses `kineticwe-session.target`.
- **Config migration:** `scripts/kineticwe-config-setup` is a Python helper run
  once per login. It seeds defaults, migrates legacy `*rc` files, prunes
  non-compositor files out of the config root, backs files up under
  `~/.local/state/kineticwe/backups/`, moves pruned entries to
  `~/.local/state/kineticwe/pruned/`, and links `kdeglobals`
  (`scripts/kineticwe-config-setup:1-68`, `:230-1011`).
- **Portal integration:** `portal/xdg-desktop-portal-kwe/data/kwe.portal`
  declares `UseIn=KineticWE`; `kineticwe-portals.conf` selects `default=kwe`.
  The backend registers its ScreenCast/Screenshot/etc. portals when
  `XDG_CURRENT_DESKTOP` is `KDE` or `KineticWE`
  (`portal/xdg-desktop-portal-kwe/src/desktopportal.cpp:51-66`).
- **Nix integration:** `programs.kineticwe.enable` installs the session package
  and registers it with `services.displayManager.sessionPackages`
  (`nix/options.nix`, `nix/nixos-module.nix:20-32`).
- **Nix portal wiring (working tree, uncommitted):** the flake overlay now
  exports the backend as `pkgs.xdg-desktop-portal-kwe`
  (`flake.nix:44-45`; package defined at `flake.nix:90` and exported at
  `flake.nix:125`), and the NixOS module selects it:
  `extraPortals = [ pkgs.xdg-desktop-portal-kwe ]` and
  `config.KineticWE.default = [ "kwe" ]`
  (`nix/nixos-module.nix:34-40`), with a comment tying the selection to
  `XDG_CURRENT_DESKTOP=KineticWE`. The Home Manager session entry now declares
  `DesktopNames=KineticWE` (`nix/home-module.nix:32`). This closes the earlier
  gap where the module forced the stock KDE backend (`default = [ "kde" ]`) and
  the session entry said `DesktopNames=KDE`. Before these edits the overlay did
  not export the portal package at all, so `pkgs.xdg-desktop-portal-kwe` did not
  resolve from a consuming flake; that is now fixed in the working tree only.

## Fork workflow

There are two distinct fork layers:

1. **KineticWE is a hard fork of KDE KWin.** The base is frozen on the KWin
   6.7.80 line (`CMakeLists.txt:3`; tags `v6.7.80`, `v6.7.80-19`, `v6.7.81`),
   and `docs/kineticwe-independence-plan.md:377-390` specifies cherry-picking
   individual upstream fixes into `src/`, not wholesale merging, with vendored
   subprojects pinned by commit. The compositor is only partially rebranded:
   the binary is `kinetic-we`, but the CMake project is still `KWin`
   (`CMakeLists.txt:4`) and many KDE D-Bus/protocol names remain for
   compatibility (`docs/kineticwe-2.0.md:368-376`).
2. **This checkout is Jacob's personal fork of the KineticWE project.** Remotes:
   `origin = git@github.com:PrinceOfDarkness98/kineticwe.git` and
   `upstream = https://github.com/theblack-don/KineticWE.git`.

The workflow note at `/home/jacob/Projects/kineticwe-fork-workflow.md` describes
the second layer:

- Keep local work as rebasable commits on `local/<topic>`, not as an
  uncommitted dirty tree (`kineticwe-fork-workflow.md:32-42`).
- Update by fetching `upstream`, fast-forwarding local `master` to
  `upstream/master`, pushing it to `origin`, then rebasing `local/<topic>`
  onto `master` and force-pushing with lease (`kineticwe-fork-workflow.md:44-59`).
- Nix consumes the working tree via
  `kineticwe.url = "git+file:///home/jacob/src/kineticwe"`; the `rb` alias adds
  `--override-input kineticwe git+file:///home/jacob/src/kineticwe
  --no-write-lock-file`, so uncommitted changes are included
  (`kineticwe-fork-workflow.md:11-16`).
- Important consequences: `flake.lock` still pins a revision after committing
  until `nix flake update kineticwe` is run; `git+file` only copies
  git-tracked files; `nixos-rebuild switch` does not restart a running
  compositor; and packaged builds disable tests (`kineticwe-fork-workflow.md:87-114`).

**Local changes vs upstream at this snapshot:** exactly two commits ahead of
`upstream/master`, zero behind. Both are Jacob's local topic commits:

- `70859a4054` — "Place new Wayland toplevels on the output under the pointer":
  changes `src/workspace.cpp`, `src/xdgshellwindow.cpp`, and adds a case to
  `autotests/integration/placement_test.cpp`.
- `b5e8e89c94` — "kinetic-settings: unload effects before loading on zoom-mode
  switch": changes `shell/noctalia/kinetic-settings/src/accessibility_page.cpp`
  so mutually exclusive magnifier effects hand over shortcuts safely.

## Need-to-know before making changes

- **Do not build, test, install, or run anything.** `AGENTS.md:8-60` forbids all
  compilation, packaging, installs, session launches, and autotests; static
  checks only. User-owned build directories (`build/`, `build.*/`,
  `build-arch-*`, `result-*`) must not be touched (`AGENTS.md:30-40`).
- **Treat vendored trees as upstream code.** `shell/noctalia/` is a subtree;
  edits there are the most likely to conflict on the next Noctalia import. The
  documented policy is additive-only changes to the `kde/` backend and a
  dedicated sync branch (`docs/kineticwe-2.0.md:165-175`). Keep the plugin IPC,
  runtime API, and TOML schema additive (`docs/kineticwe-2.0.md:144-153`).
- **Config keys are coupled across four places.** A tiling key must stay in sync
  between the `.kcfg` schema (`src/kcms/tiling/tilingsettings.kcfg`), the C++
  reader (`src/tiling/tilingcontroller.cpp`), the Kinetic Settings page
  (`shell/noctalia/kinetic-settings/src/tiling_page.cpp`), and the docs. Enum
  values are stored in config by integer in some paths and by name in others;
  `LayoutKind` explicitly must never be reordered
  (`src/tiles/layoutengine.h:36-44`, `src/tiling/tilingcontroller.cpp:113-140`).
- **The KConfig compiler may be too old on target distros.** KConfig < 6.30
  generates uncompilable enum-class setters; the build supports
  `-DKWIN_KCONFIG_COMPILER=...` as a workaround until all targets ship 6.30
  (`CMakeLists.txt:107-120`).
- **Version numbers are intentionally/accidentally fragmented.** The CMake
  project version is the inherited KWin `6.7.80`; the RPM spec is the product
  source of truth at `0.2.2-1`; `PKGBUILD` says `0.1.0` with `epoch=2`
  (`CMakeLists.txt:3`, `lgl-kineticwe-copr/kineticwe.spec:25-27`,
  `PKGBUILD:39-41`). `install-arch.sh` reads version/pins from the spec and
  warns if `PKGBUILD` lags (`install-arch.sh:55-57`). Do not "fix" one without
  checking the others.
- **Portal rebranding happens at package-build time.** The vendored portal
  source still contains `TRANSLATION_DOMAIN="xdg-desktop-portal-kde"` and
  `xdp-kde.categories`; the RPM spec and PKGBUILD rewrite these with `sed`
  during `%prep`/build to avoid file conflicts with the stock KDE portal
  (`lgl-kineticwe-copr/kineticwe.spec:284-305`, `PKGBUILD:266-290`). Editing
  those source strings or filenames can silently break the substitutions.
  `DEV-SPEC-FIXES-PLAN.md` documents a plan to move this into a staging step;
  it is not implemented.
- **Nix portal/session wiring is fixed in the working tree but unverified.**
  The overlay exports `xdg-desktop-portal-kwe` (`flake.nix:44-45`, package
  `flake.nix:90`, export `flake.nix:125`), the NixOS module selects
  `pkgs.xdg-desktop-portal-kwe` with `config.KineticWE.default = [ "kwe" ]`
  (`nix/nixos-module.nix:34-40`), and Home Manager declares
  `DesktopNames=KineticWE` (`nix/home-module.nix:32`). All three edits are
  uncommitted on `local/window-placement` and only parse-checked
  (`nix-instantiate --parse`), not built. Verification is the user's to run:
  `nix build .#xdg-desktop-portal-kwe`, `nixos-rebuild build` on a config that
  imports the module, then in-session `busctl --user list | grep impl.portal`
  to confirm `org.freedesktop.impl.portal.desktop.kwe` is registered.
- **Qt private ABI is fragile.** Arch packages depend on the exact `qt6-base`
  build, and CI deliberately pins it; a Qt update requires a rebuild
  (`README.md:132-146`, `.github/workflows/arch-repo.yml:36-39`).
- **Packaged builds do not run tests.** `BUILD_TESTING=OFF` is set everywhere
  (`PKGBUILD:322`, `lgl-kineticwe-copr/kineticwe.spec:336`,
  `nix/kinetic-we.nix:204`, `debian/rules:43`). A green package build says
  nothing about `autotests/integration/` or the shell's meson tests.
- **Generated/asset files:** do not hand-edit `Testing/Temporary/LastTest.log`
  (tracked ctest output), `data/icon-themes/*.tar.xz`,
  `shell/noctalia/third_party/`, `src/3rdparty/`, or protocol headers generated
  in build directories.
- **Generated docs can be stale.** `docs/kineticwe-2.0.md:3` still says "Not yet
  implemented" although Phase 2 is marked done and the 2.0 branch has been
  merged into `master`; it also describes a separate shell repository and
  `kineticwe-2.0` branch that do not match the current in-tree subtree
  (`docs/kineticwe-2.0.md:3`, `:49`, `:120-124`, `:281`).
- **Known open work:** `DonNotes.md` lists fonts, pinning an app to all
  desktops, hot-corner settings, fullscreen animation defaults, and virtual
  keyboard items (some may already be implemented; the note is undated).
  `docs/kineticwe-2.0.md:76` records that `ext-session-lock-v1` and
  `ext-workspace-v1` are not implemented in this fork. Emerge Phase C (wheel
  scrolling, tab indicators, persistence UI) is explicitly deferred
  (`docs/emerge.md:3-10`). Activities removal is still planned
  (`docs/kineticwe-2.0.md:82`, `:360`).
- **Style:** follow `.clang-format` (WebKit base, 4-space indent, no column
  limit), existing KDE/KWin style, and the surrounding QML/shell conventions
  (`AGENTS.md:138-143`, `.clang-format:1-30`). The repo also ships cppcheck and
  qmllint configuration (`.kde-ci.yml:56-59`).

## Current state

- **Branch:** `local/window-placement`, tracking
  `origin/local/window-placement`; `origin/HEAD` also points at
  `origin/local/window-placement`. Local `master` is exactly at
  `upstream/master` (`b25dd3f9f2`, "Spec update for 0.2.2-1 and rebuild.").
- **HEAD:** `b5e8e89c94` ("kinetic-settings: unload effects before loading on
  zoom-mode switch", 2026-11-29).
- **Divergence:** 2 commits ahead of `upstream/master`, 0 behind. The working
  tree is **dirty**: `M flake.nix`, `M nix/home-module.nix`,
  `M nix/nixos-module.nix` (the portal/session wiring described above, on
  `local/window-placement` and uncommitted as of 2026-11-30), plus the untracked
  `SYNOPSIS.md`. No build or evaluation has been run on these edits. There are
  no stashes, no additional worktrees, and no ignored files reported.
- **Remotes:** `origin` is the personal fork
  `git@github.com:PrinceOfDarkness98/kineticwe.git`; `upstream` is
  `https://github.com/theblack-don/KineticWE.git`.
- **Other upstream branches present locally:** `upstream/kineticwe-2.0`,
  `upstream/testing`, `upstream/dev-scrolling`; no fetch was performed, so
  these refs may be stale.
- **Recent history:** `b5e8e89c94` (accessibility effect handover),
  `70859a4054` (placement under pointer), `b25dd3f9f2` (0.2.2-1 spec),
  `688a4f8429` (Noctalia 5.6), `deb2dbe015` (Noctalia 5.6.0 merge),
  `a5eacbc5e9` (Noctalia subtree import).
- **Uncertainties:** Whether the GitHub PR/Arch workflows are active on this
  fork; whether `.kde-ci.yml` is intentionally retained; whether the new NixOS
  portal wiring actually produces a working portal in a session (nothing was
  built or evaluated, so `pkgs.xdg-desktop-portal-kwe` resolution, the
  `KineticWE` portal-config key, and the `UseIn` handshake are unverified); and
  whether `Testing/Temporary/LastTest.log` is intentionally tracked. These were
  not determinable from the tree alone.
