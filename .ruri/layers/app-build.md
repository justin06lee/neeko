# neeko — App build

One layer of neeko's stack, owning `Makefile, tools/app.ts, tools/new-browser.ts, tools/builds.py, browser.json, neeko.json, surfer.json, configs/, branding/`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer app-build` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer app-build add|set|drop <section> …`. Where it and the code disagree, the code is right.

This layer turns an app folder (browser.json + ui/ + branding/) into a branded Firefox build via surfer and Firefox's --with-branding mechanism. It is built as bun scripts driven by the Makefile: config/branding/dist steps in tools/app.ts, scaffolding in tools/new-browser.ts, and build location in tools/builds.py. A newcomer must grasp that all app changes land in one generated branding folder and Firefox's own files stay untouched.

## Where to change what

- **app config step (write surfer.json):** tools/app.ts
- **app branding step (write release branding folder):** tools/app.ts
- **app dist step (copy release into dist):** tools/app.ts
- **new browser scaffolding:** tools/new-browser.ts
- **build location for tests:** tools/builds.py
- **app manifest (browser.json):** browser.json
- **Linux install / uninstall (program in ~/.local/share/<name>/app, launcher with -app, desktop entry, icons):** tools/app.ts, Makefile
- **make wipe (the app's data: profiles, caches, macOS prefs and saved state, keychain secrets via security / secret-tool including libsecret's file backend, the dev profile):** tools/app.ts, Makefile, tools/test_wipe.py
- **app helpers (browser.json "helpers": dev links after every mach build, copies in the release .app/.dmg, Linux install and archive):** tools/app.ts, Makefile, configs/macos/helper.entitlements

## How it works

- **Build an app:** Read app folder via readApp in tools/app.ts → Write surfer.json config before Surfer runs → Run Surfer import/build → Write generated Firefox branding folder after import → Copy finished release into dist
- **Start a new browser:** Run tools/new-browser.ts with folder/name/neeko/ref → Write browser.json, demo UI copy, branding, Makefile, README → Pin Neeko as submodule at version → Make first commit, then make
- **Install on Linux:** make install → make build → mach build browser/installer/stage-package → app.ts install copies dist/firefox into ~/.local/share/<name>/app, plus the app's helpers into its neeko-helpers/ → writes browser/application.ini (RemotingName = app id) → launcher ~/.local/bin/<name> (-app, MOZ_APP_LAUNCHER) → desktop entry and hicolor icons
- **Package helpers:** make build → mach build (assembles the dev .app afresh) → app.ts helpers links each helper into Contents/MacOS/neeko-helpers (dist/bin on Linux) → make release → app.ts dist copies them into the .app, ad hoc codesigns Mach-O ones with helper.entitlements → remakes the .dmg from that .app with hdiutil (mozpack dmg.py steps)
- **Wipe Linux keychain secrets:** make wipe lists the app's neeko.Secret items by xdg:schema → if that search is empty, searches by app and keeps only items with exactly app, profile and name → clears each kept item by its attributes → searches again and warns about any Neeko item left behind

## Key files

- tools/app.ts — app step: surfer.json config, branding folder, dist copy, wipe
- tools/new-browser.ts — scaffold a new browser repo pinned to Neeko
- tools/builds.py — locate dev/release builds for the test tools (.app on macOS; dist/bin or an installed folder on Linux), launch command, sandbox read prefs
- browser.json — app manifest read by the build
- tools/test_wipe.py — wipe tests against a fake keychain, including Linux secret-tool output

## Rules and traps

- Nothing besides the Makefile should invoke tools/app.ts directly.
- Never edit Firefox files in place; only write the generated branding folder.
- After a rename the old bundle can linger; newest .app wins.
- App icons need sips (macOS) or ImageMagick (Linux); without them Firefox's icons stay
- make install / uninstall are Linux-only; they never touch the app's profiles (~/.config/mozilla/<name>). make wipe deletes them (asks first, YES=1 doesn't, refuses while the app runs); readApp refuses Firefox's names (Firefox, Mozilla) and org.mozilla. ids so it never can reach Firefox's data
- make stop and make wipe match only command lines that start with the dev build's browser programs (.app's firefox and helper apps; dist/bin/firefox, plugin-container), never a build's compilers (-I…/dist/include) or packaging's tools in dist/ (xpcshell)
- mach rebuilds the dev .app from scratch on every build (assemble_macos_bundle) and files put in dist/bin land in Contents/Resources: anything added to Contents/MacOS must be redone after mach build, as the helpers step does
- codesign rejects XML comments in an entitlements file (AMFIUnserializeXML syntax error): explain configs/macos/helper.entitlements in tools/app.ts, not in the file
- make release runs mach configure first and, where only MOZ_APP_VERSION_DISPLAY and PATH changed in obj-release/config/autoconf.mk, restores its old mtime: every C/C++ object depends on that file, so a version bump would recompile all of Firefox (~3h on the 8 GB M1; ~45 min with the guard). config.statusd/substs/ shows which configure values changed
- make deps runs bun install with SHARP_IGNORE_GLOBAL_LIBVIPS=1: Surfer's sharp 0.32 otherwise compiles against a system libvips (Arch Linux) and needs node-gyp. Keep it on any new bun install
- libsecret's file backend stores items without an xdg:schema attribute, so make wipe must fall back to searching by app and keep only items with exactly app, profile and name
- secret-tool search prints item fields on stdout and the attribute lines on stderr, so wipe parsing must read both streams
- secret-tool clear deletes every item matching the given attributes, so a secret sharing its attributes with another item is skipped with a warning rather than cleared

## What it talks to

- Demo UI — its ui/ folder is the input app content the build packages
- Firefox engine — receives generated branding folder via --with-branding and outputs dist builds
- Test harness — finds dev/release builds through tools/builds.py
