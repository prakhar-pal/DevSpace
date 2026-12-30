# dev-space

## v0.9.0 - 2026-12-30

### Features
- feat(linux): make libghostty wrapper the default renderer (97d61bc)
- feat(linux): expose native accessible terminal text and caret (8f52885)
- feat(linux): integrate experimental Ghostty GTK terminal (293aba2)
- feat(linux): add portable Swift Skia terminal renderer (8e7f96b)
- feat(linux): add portable Swift Ghostty terminal engine (37753ac)
- feat(linux): support safe user-local make install (b5ae77d)
- feat(linux): route terminal clipboard through Swift-owned PTY (2e23fb2)
- feat(core): decode bounded terminal clipboard writes (8d875f2)
- feat(linux): add provisioning dialogs and native workflow guide (df65f06)
- feat(linux): add explicit terminal tabs sharing SSH masters (785546d)
- feat(linux): add hidden workspace organization (c143e4d)
- feat(linux): add friendly names and saved workspace ordering (d5b65b0)
- feat(linux): scroll workspace lists and expose orderly quit (c67cd08)
- feat(linux): add SSH session controls and wider sidebar minimum (87393dd)
- feat(linux): preserve editor fallback and stale-request safety (1e40d5d)
- feat(linux): add workspace shortcuts and directory-aware editor routing (a95d443)
- feat(linux): add lifecycle controls and workspace notifications (aa15ea7)
- feat(linux): enable private development diagnostics (3dd4887)
- feat(linux): auto-connect running DevPods and manage hooks (cc5056c)
- feat(linux): add Debian package build pipeline (0336024)
- feat(linux): route clipboard images through VTE (2723484)
- feat(linux): add terminal clipboard and reconnect shortcuts (ed4695e)
- feat(linux): add Swift GTK and VTE terminal app (4aa2c06)
- feat: add Linux GTK UI-first development port (023db5f)

### Fixes
- perf: reveal terminal on first SSH output (3f506ce)
- fix: update libghostty package (95074b4)
- fix: update libghostty package (2bb412c)
- refactor(linux): remove superseded migration build paths (b3fc8a0)
- fix(linux): harden experimental Ghostty terminal acceptance (823f769)
- fix(linux): support production builds and protected process checks (1bbe40c)
- fix(linux): set fixed sidebar width (c6474fe)
- fix(core): harden PTY cleanup and clipboard validation (1921bf9)
- fix(core): drain Linux PTY output before exit callbacks (f48cdbf)
- fix(linux): normalize GTK spacing and action hierarchy (1e6b330)
- fix(linux): preserve focused sidebar controls during polling (339a0c3)
- fix(linux): expose workspace menus and route native shortcuts (09c813b)
- fix(linux): request unformatted lifecycle progress logs (6805c3c)
- fix(linux): retain successful creation through bounded discovery (4e2ae28)
- fix(linux): bound and scroll expanded hidden workspaces (510ceb7)
- fix(linux): defer SSH until provisioning has completed (a5a57a0)
- fix(linux): hand off the first shell after independent integration (94274d8)
- fix(linux): preserve client failure status and bounded SSH retries (54fcb65)
- fix(linux): preserve mixed hooks and match installed desktop identity (f4224b1)
- fix(linux): guard provisioning requests and retain failed output (5390587)
- fix(linux): bound SSH recovery and preserve disconnect intent (1d0e6a8)
- fix(ssh): fail closed when DevPod proxy resolution fails (e93d3a0)
- fix(linux): discover user-installed Zed outside desktop PATH (6fc8d34)
- fix(linux): bound clipboard PNG staging before upload (eb19893)
- fix(linux): bind asynchronous clipboard paste to visible panes (b7ceedf)
- fix(linux): drain SSH diagnostics and clean owned helpers (850744c)
- fix(linux): require and package ICU runtime notices (dca3436)
- fix(linux): preserve bundle licenses and checkout package version (c4d480b)
- fix(linux): avoid epoll read-source teardown for PTY sessions (1ff359b)
- fix(linux): preserve notification hooks for live peer tunnels (597da67)
- fix(linux): reject launches from retired terminal generations (d1e99c9)
- fix(ssh): expire configuration deadline before master readiness (d4faf17)
- fix(ci): provide shell prerequisites and handle root permissions (e72b1c2)
- fix(linux): size sidebar to workspace names (0e6065c)
- fix(linux): match VTE colours to the GTK theme (067ba5b)
- fix(linux): clear recovered SSH errors and remove pane headers (5eba4a8)
- fix(linux): use status dots in workspace sidebar (d948467)
- fix(linux): install Claude hooks without sidebar status (49ea0ea)
- fix(linux): show only the selected workspace terminal (d24c7d5)
- fix(linux): keep sidebar sizing stable (8016f1f)
- fix(linux): surface asynchronous editor launch failures (4ad80cc)
- fix(linux): route notification activation and preserve warnings (c92f543)
- fix(linux): disconnect callbacks before terminal disposal (2ad4830)
- fix(linux): expand VTE to terminal pane height (24d47df)
- refactor(linux): retire Ghostty Zig frontend prototype (d513b29)

### Other
- chore: remove redundant Swift toolchain overrides (cc0a512)
- docs: move README license section to the bottom (e180c51)
- chore: remove generated agent task reports (0e60916)
- test(linux): validate accelerated terminal GPU rendering (cbf2cf1)
- test(linux): verify reconnect editor and image acceptance (c816115)
- test(linux): require real input for Wayland clipboard acceptance (fc86f6a)
- test(linux): check external desktop clipboard round trips (2434eab)
- test(linux): verify Herdr clipboard and independent Ghostty PTYs (4f085cc)
- build(linux): package and verify experimental Ghostty bundles (cced2ed)
- build(linux): preserve explicit native dependency notices (c576b1e)
- test(linux): verify GTK Unicode composition (69d1e53)
- test(linux): validate Ghostty and Skia runtime integration (8f8eed1)
- test(linux): verify direct Swift Skia interoperability (e6ab8db)
- docs(linux): close Herdr and editor runtime acceptance gates (63630b9)
- test(linux): synchronize stale poll with stop completion (f7de77e)
- docs(linux): record desktop notification click acceptance (42b90d5)
- docs(linux): record installed bundle integration acceptance (87a3041)
- test(linux): verify cross-terminal DevPod clipboard transfers (c9f78cc)
- docs(linux): record manual cross-app clipboard acceptance (8bbe425)
- docs(linux): define remote clipboard release acceptance paths (ffdf963)
- docs(linux): verify clean Ubuntu runtime startup and shutdown (7a7727c)
- docs(linux): record clipboard regression and current release gates (8863126)
- docs(linux): plan approved sidebar and native input fixes (fc8daf7)
- docs(linux): inventory macOS shortcut parity and safe mappings (46e6da4)
- docs(linux): specify discoverable sidebar controls and input checks (d0a596e)
- test(linux): verify live workspace handoff hooks and shared shells (ed60b94)
- docs(linux): record automated acceptance and release verification (bcf183b)
- docs(linux): record verified final milestone bundle (4d7b075)
- test(linux): verify window-driven terminal resizing (247c65a)
- docs(linux): describe shipped workflows and approved icon licensing (aeebd94)
- docs(linux): record verified production milestone build (fd3a7be)
- docs(plan): prioritize DevSpace workflows by user ratings (cb513e5)
- docs(plan): outline remaining Linux feature milestones (24092a8)
- docs(license): cover custom icons and Linux package copyright (a206a7d)
- test(linux): retire obsolete Ghostty install coverage (67cd50c)
- docs: license DevSpace source under GPL-3.0-or-later (07914a5)
- docs(linux): refresh approved UI and completion evidence (375631d)
- test(linux): verify live forward cancellation and activation focus (f4156fe)
- docs: require evidence-based validation for agent work (ff4db32)
- test(linux): verify host helper and editor routing (1466bb8)
- test(linux): verify host frontend image upload (635fb42)
- test(linux): verify host terminal close and reopen (2dacc87)
- docs(linux): record fresh host Wayland acceptance (c395317)
- docs(linux): correct debug channel acceptance setup (5e67f47)
- ci(linux): verify Swift GTK builds on Ubuntu 26.04 (f0a7471)
- test(linux): isolate Xvfb accessibility state (df985b5)
- test(linux): stabilize host VTE acceptance reporting (0eaf0ca)
- docs(linux): record isolated wc-1 VTE acceptance (3907074)
- docs(linux): record clean global Swift verification (076dff3)
- docs(linux): warn before refreshing active bundle (759811e)
- docs(linux): guard active dev bundle replacements (8bc95cd)
- docs(linux): align package checklist with VTE design (635f7bf)
- docs(linux): update verification audit (63fb152)
- docs(linux): record active workspace test conflict (92fb45b)
- docs(linux): record wc-1 integration side effect (ff3825b)
- docs(linux): update host acceptance status (3d8590e)
- test(linux): scope host VTE smoke to shell roundtrip (82d68ab)
- docs(linux): record bundled app smoke test (f286234)
- docs(linux): record private app smoke run (7893185)
- docs(linux): clarify current bundle acceptance status (89b652a)
- test(linux): verify real workspace through GTK terminal (b37509f)
- docs(linux): record GTK port completion status (a93391a)
- test(linux): isolate GTK and host integration runs (2e58b8e)
- build(linux): bundle Swift GTK frontend by default (79aba2e)
- docs: commit verified milestones incrementally (5f9e93a)


## v0.8.0 - 2026-09-30

### Features
- feat: deprecate dide helper (3739ee4)
- feat: recover failed multiplex ssh clients (fff8745)
- feat: recover multiplexed terminal transports (fb5b51c)
- feat: manage multiplexed ssh transports (cf7b5b3)
- feat: add multiplexed ssh arguments (101a302)

### Fixes
- fix: restart ssh master on reload (4ba385c)
- fix: defer reconnect until ssh master exits (36ac19b)
- fix: shorten multiplex ssh control socket path (f3ead97)
- fix: harden multiplexed ssh recovery (b04e4f1)
- fix: isolate multiplexed ssh transport owners (6f0a64e)
- fix: recover disrupted ssh sessions (9b280f0)

### Other
- docs: specify ded helper deprecation (81dc06f)
- docs: plan multiplexed ssh terminals (e2f91f1)
- docs: complete multiplex transport design (e51bc82)
- docs: harden multiplex transport design (b99b347)
- docs: specify multiplexed ssh terminal tabs (2d7d3b8)
- chore: remove content view preview (3b7c323)


## v0.7.1 - 2026-09-04

### Fixes
- fix: separate shell restart from interrupt (c7bccab)
- fix: retain ssh startup state after timeout (afbc72d)
- fix: close final review gaps (062fcdf)
- fix: route pod notifications through a live build (88602f2)
- fix: route dide through an available build (b0d4e5a)
- fix: separate dev and prod tunnel environments (35f5f51)
- fix: guard ssh retries across status changes (48c04a4)
- fix: recover transient ssh connection failures (6406359)

### Other
- docs: plan build-aware pod routing (1ed2c39)
- docs: simplify pod routing design (c9710e8)
- docs: design build-aware pod routing (2b45b1c)
- test: require scheduled ssh retry (46c3f04)
- docs: design resilient ssh connect (1d0205c)


## v0.7.0 - 2026-08-27

### Features
- feat: expose devpod workspace actions (b93021d)
- feat: present devpod lifecycle dialogs and logs (d368014)
- feat: manage create and recreate lifecycle (00720d6)
- feat: build devpod create and recreate requests (12696c6)
- feat: open dide folders in zed (7f95ea2)
- feat: inject dide pod folder helper (bdc6d3e)
- feat: add authenticated dide listener requests (471effa)
- feat: classify app shortcut routes (1df81ea)

### Fixes
- fix: invalidate delayed Zed launches (808793b)
- fix: prevent cancelled PTY startup (a3f2fbc)
- fix: restrict Zed to live devpods (d07f4c0)
- fix: reap cancelled PTY children (24a259b)
- fix: isolate creation callbacks (bd81f7d)
- fix: expose creation cancellation (3777c7b)
- fix: cancel active devpod creation (4474332)
- fix: order devpod lifecycle polling (420aa70)
- fix: guard devpod lifecycle interactions (515074e)
- fix: isolate dev reverse tunnel ports (1f89d6f)
- fix: harden dide shell helper (5881ac7)
- fix: document dide listener and utf8 validation (9c311f5)
- fix: avoid clipboard reads while modal is open (9ee3a85)
- fix: guard terminal shortcut ownership (2e11ac6)
- fix: route app shortcuts through terminal (f9f2852)
- fix: show devpod lifecycle logs (65cfeb7)

### Other
- docs: remove milestone scan reference (5570a55)
- docs: plan lifecycle review fixes (b7ba32e)
- docs: remove lifecycle milestone label (06cb2e4)
- docs: tighten devpod lifecycle guards (8407b91)
- test: cover cancelled creation refresh (6242da9)
- docs: record cancellation review fixes (98c1469)
- docs: plan devpod creation cancellation (179340c)
- docs: preserve terminal escape input (83a9489)
- docs: make devpod creation dismissible (659e3a7)
- docs: plan devpod lifecycle (fce4e8a)
- docs: define devpod lifecycle (a50d4dc)
- docs: record DIDE review correction (14f33b6)
- docs: plan dide zed folder launcher (a096575)
- docs: require conventional branch names (4adb013)
- docs: design dide zed folder launcher (05c82ae)
- test: verify terminal monitor handoff (b4f5132)
- docs: refine terminal shortcut routing plan (41caac4)
- docs: strengthen shortcut routing design (99acb16)
- docs: design terminal shortcut routing (742101f)


## v0.6.4 - 2026-08-18

### Fixes
- fix: harden DevPod SSH helper invocations (4509d51)
- fix: reject stale SSH proxy resolutions (4d88b84)
- fix: resolve DevPod proxy before terminal launch (a3dc32c)
- fix: reject shell expansion in DevPod proxy (42f84c9)
- fix: disable DevPod services for app SSH (b6f4098)

### Other
- docs: verify DevPod SSH collision fix (dc8e02c)
- test: cover proxy parameter expansion rejection (3ad5475)
- docs: plan DevPod SSH collision fix (0a4bfdf)
- docs: preserve DevPod SSH alias behavior (f0fc497)
- docs: design DevPod SSH collision fix (06b33cb)


## v0.6.3 - 2026-08-17

### Features
- feat: add adversarial code review skill (c5a8993)

### Fixes
- fix(connect): parallelize shell integration handoff (dccc99b)
- fix: close notify helper release gaps (6e8c38a)
- fix: limit manual notify helper to dev builds (416e7cc)
- fix: intercept Cmd+B before libghostty key handling (454f65d)

### Other
- test(connect): cover late integration timeout (3d62d5f)
- test: verify settings preservation during hook injection (96cb542)
- docs: codify branch and worktree rules (1b1ab2b)
- docs: require gh-stack for pull requests (685aacb)


## v0.6.2 - 2026-08-15

### Fixes
- fix: consume Cmd+B before terminal input (94925f3)
- fix: initialize terminal directory tracking (baaa33a)
- fix: open Zed at active terminal directory (294c9f6)

### Other
- docs: add Zed current-directory design (ec7a766)


## v0.6.1 - 2026-07-25

### Fixes
- fix: TerminalPane quit libghostty (716d6a0)

### Other
- chore: update readme (1ccbee6)
- chore: update readme (d9b9a77)


## v0.6.0 - 2026-07-23

### Features
- feat: paste images into the terminal (⌘V copies to the pod over SSH) (547dea8)

### Fixes
- fix: prevent libghostty's own paste from also inserting the filename (23605c7)
- fix: read the real file bytes when an image FILE is pasted, not its icon (38aaa69)


## v0.5.5 - 2026-07-13

### Fixes
- fix: never wake stopped devpods — sessions only for intended pods (566dd3e)

### Other
- build: move the debug log out of the TCC-gated Documents folder (15d5675)


## v0.5.4 - 2026-07-10

### Fixes
- fix: hold debounced revivals as absent (Loading), not fabricated Stopped (f8a2998)
- fix: ⌘O focuses the selected pod's Zed window, not the last-used one (04e7159)
- fix: debounce k8s' false Running-after-stop status flips; poll every 10s (09d6597)

### Other
- build: give dev builds their own bundle id (com.prakharp.devspace.dev) (eea585e)
- build: rename the dev build to DevSpaceDev and fix the title-bar name (b93825a)
- chore: remove the legacy Tauri/React tree (4e5740e)


## v0.5.3 - 2026-07-09

### Fixes
- fix: make macOS dictation insert text into the embedded terminal (4fbcf53)

### Other
- chore: never kill the production app during development (0b42d16)


## v0.5.2 - 2026-07-07

### Fixes
- fix: don't open duplicate Zed windows for the same devpod folder (1c86ecf)

### Other
- docs: rewrite README for the native Swift app (4bd0abe)


## v0.5.1 - 2026-07-07

### Fixes
- fix: defer workspace-started notification until SSH into the pod succeeds (c707b18)

### Other
- build: add `make install` target for the release app (1d14de0)


## v0.5.0 - 2026-07-04

### Features
- feat(terminal): title tabs with the shell's working directory (43b5714)
- feat(shortcuts): add Cmd+Shift+[ / Cmd+Shift+] to switch terminal tabs (a28e1cc)
- feat(terminal): support multiple terminal tabs per devpod workspace (dca3be9)
- feat(shortcuts): add Cmd+O to open the selected workspace's folder in Zed (852380b)
- feat(notify): notify on devpod start/stop and switch workspace on notification click (7016a3b)
- feat(window): show workspace sequence number and name in the window title (b030e6c)
- feat(shortcuts): add Cmd+R to reload the selected workspace's SSH session (0b05b59)

### Fixes
- fix(terminal): macOS-native tab close button (cef4935)
- fix(notify,zed): address stack review findings (dff34b2)
- fix(terminal): tabs share the strip width equally (60ebd83)
- fix(terminal): show the tab strip only when more than one tab is open (2d55ab1)
- fix(sidebar): add explicit Move Up/Down workspace reordering (fd5ed40)
- fix(zed): open the workspace folder remotely instead of devpod up --ide zed (e179381)

### Other
- ci(release): fix release-PR lookup to consider only open PRs (346a60a)
- chore: bundle version calculation (3773e47)


## v0.4.0 - 2026-07-02

### Features
- feat(action-panel): show "Last used" in the local timezone (d01b03e)

### Fixes
- fix: handle text pasting inside claude-code (c75a650)
- fix(terminal): focus the selected terminal via first-responder, not @FocusState (ac4ede0)

### Other
- ci: skip build in release PR (d26b7f3)


## 0.3.4

### Patch Changes

- 8d3b60e: fix: introduce delay in hooks::inject to prevent concurrent workspace lock conflicts
- ba88343: fix: Shift+Enter inserts a newline in the terminal instead of submitting
- be18062: fix: write the diagnostic log to .tmp/devspace.log in debug builds only; disable logging in release
- dc3bc7d: chore: remove unused stop wrapper and its unit test

## 0.3.3

### Patch Changes

- 58ee8e3: fix: reload connection failure and headlessly hanging GUI launches
  - **1. GUI Launch PATH Fixes** (`src-tauri/src/path_env.rs`):
    - **Interactive Shell Hang Fix**: Changed the login shell invocation flags from interactive (`-ilc`) to non-interactive (`-lc`). This prevents the application startup from hanging on custom terminal prompts/themes (e.g. Oh My Zsh) when spawned headlessly by macOS LaunchServices.
    - **Robust Path Fallbacks**: Added standard installation paths (`/opt/homebrew/bin`, `/usr/local/bin`, and `~/.local/bin`) directly to the repaired `PATH` environment variable as a fallback, ensuring `devpod` is discoverable.
  - **2. Session Registry & Security Hardening** (`src-tauri/src/pty.rs` & `src-tauri/src/lib.rs`):
    - **Pointer-Based Session Identification**: Created a new method `close_only_if_matches` in the backend `SessionRegistry` that compares raw memory pointers (`Arc::ptr_eq`) of active PTY sessions.
    - **Reload Race Condition Resolution**: Modified the reader thread exit callback to carry a clone of the specific `Session` Arc. The callback will now only remove the session and emit the `pty-closed` event to the frontend if the closing session matches the currently active registry session. This prevents the asynchronous teardown of an old session from killing a newly connected reload session.
    - **TERM Input Sanitization**: Added a `get_sanitized_term()` helper that sanitizes the user's `TERM` environment variable (allowing only alphanumeric characters, dashes, and underscores) to mitigate SSH argument injection risks.
  - **3. Frontend Terminal State & Reconnect Logic**:
    - **`src/Terminal.tsx`**: Added `setDisconnected(false)` to the terminal initialization block to ensure stale disconnect screens are cleared immediately when the reload action runs.
    - **`src/App.tsx`**: Removed the `reloadingRef` state and its fragile 1-second timeout checks in `reload()` and `onExited` functions. Since the backend pointer check prevents explicitly closed PTY sessions from firing stale close events to new components, these frontend timeout workarounds are no longer necessary.
  - **4. Test Selector Fixes** (`src/Sidebar.tsx`):
    - Added the `ws-row` class name back onto both visible and hidden row containers in the workspace sidebar. This fixes the Vitest querying selection selectors (`closest(".ws-row")`) and allows the frontend test suite to pass cleanly.

## 0.3.2

### Patch Changes

- 1780af4: fix: sidebar menu text size and showing pending state of devpod commands
- 6298e00: fix: SSH auto-reconnect and workspace loading UI improvements

      - feat: detect SSH connection drops and pass exit status to frontend
      - feat: add "Disconnected" UI overlay with manual reconnect button
      - feat: auto-reconnect SSH terminal when OS regains internet connection
      - fix: set SSH ServerAliveInterval to drop hung connections reliably
      - refactor: rename "Pending" workspace state to "Loading"
      - feat: add animated loading spinners to Loading workspaces in sidebar and action

  panel - fix: render Loading state pill with neutral grey instead of red error color - fix: hide "Start" button while workspace status is Loading - style: reduce font size of sidebar dropdown menu items to 13px - revert: remove experimental scroll-wheel terminal rendering hacks - docs: update CLAUDE.md to require .tmp/ for scratchpad scripts

## 0.3.1

### Patch Changes

- 111ccec: - Re-added the "Open in Zed" button to the workspace context menu and updated it to use standard Tailwind utility classes.
  - Added a `sync-version.js` script to automatically synchronize `package.json` versions into `Cargo.toml` and `tauri.conf.json`.
  - Chained the sync script to the `version-packages` command so Changesets will keep the Tauri desktop bundle versions synced automatically during release PR generation.
  - Manually bumped all version files to `0.3.0` to reflect the latest changes in the "About" menu.

## 0.3.0

### Minor Changes

- f024711: added 'open in zed' ide option per workspace in the sidebar context menu
