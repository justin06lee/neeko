# neeko — Test harness

One layer of neeko's stack, owning `tools/test_api.py, tools/test_api.js, tools/test_privacy.py, tools/test_release.py, tools/marionette.py, tools/privacy_proxy.py, tools/test_containers.js, tools/test_install.py, tools/test_relaunch.js, tools/test_wipe.py, tools/test_helper.py, helpers/hello.py`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer test-harness` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer test-harness add|set|drop <section> …`. Where it and the code disagree, the code is right.

This layer proves a built Neeko browser behaves: the API works end-to-end including containers, secrets and helper processes, first launch contacts no telemetry or tracking, a packaged release has its own identity, and `make wipe` removes only this app's data, including its keychain secrets. It is built as Python launchers that drive the real dev or packaged app over Marionette, plus JS check scripts run in chrome context and a mitmproxy add-on that records traffic. Newcomers must grasp that tests run against a real build with a fresh profile and a throwaway keychain, not unit mocks, so they need `make build` or `make release` first.

## Where to change what

- **API end-to-end checks:** tools/test_api.js, tools/test_api.py
- **Secrets keychain isolation and waiting-event checks:** tools/test_api.py, tools/test_api.js
- **Container / profile checks:** tools/test_containers.js, tools/test_api.py
- **Helper process checks:** tools/test_helper.py, tools/test_release.py, tools/test_api.js, tools/test_api.py
- **Panel and window geometry checks:** tools/test_api.js, tools/test_api.py
- **Privacy / no-telemetry test:** tools/test_privacy.py, tools/privacy_proxy.py
- **Release identity checks:** tools/test_release.py
- **Marionette chrome-context driver:** tools/marionette.py
- **Privacy traffic recorder:** tools/privacy_proxy.py
- **Wipe / app-running / secrets checks (incl. Linux file backend):** tools/test_wipe.py

## How it works

- **API test run:** test_api.py launches dev build (or --app) with fresh profile, Marionette, and bare test UI → Each run gets a throwaway keychain: a macOS keychain file via a test-only pref, or libsecret's file backend via env on Linux → Serves localhost test pages and injects test_api.js into browser window chrome context → test_api.js drives UI's neeko object the way a UI would, one line per check → Checks the test secret is in the throwaway keychain, not the user's, and that the waiting event reaches UI and pages → Second launch without UI folder checks bundled in-app UI loads and gets API → Exits non-zero if any check fails
- **Privacy test run:** test_privacy.py starts mitmproxy via uvx with fresh cert trusted in brand-new profile → First launch of dev build (or --app) left idle then quit normally → Second launch browses ordinary sites in same profile → Final launch without proxy checks about:telemetry / about:glean show upload disabled and no pending ping → Fails on blocked endpoints per docs/privacy/decisions.md or unexpected idle traffic
- **Release test run:** test_release.py reads expected identity from app folder browser.json and Firefox pin → Launches packaged app with throwaway profile over Marionette → Checks program/profile name, bundle id/name/versions, telemetry/crash-reporter/updater compiled out, prefs, bundled UI+API → Checks each declared helper in neeko-helpers is a real signed executable, not a link → Then run test_api.py and test_privacy.py with --app on same release
- **Wipe test run:** test_wipe.py runs make wipe in a throwaway home under /tmp → Puts fake security (macOS) or secret-tool (Linux) first on PATH over a made-up keychain → Fake keychain holds items with the neeko.Secret schema, items with no schema (file backend), other apps' items, and items with extra or missing attributes → Checks the app's secrets are listed and deleted while other apps' and other schemas' items stay → Checks a secret sharing its exact attributes with an extra-attribute item is kept and warned about → Checks refusals (app running, no answer) delete no secrets → Checks no secret value appears in the output

## Key files

- tools/test_api.py — launches real build with fresh profile and throwaway keychain, runs test_api.js, checks bundled UI fallback and helper checks
- tools/test_api.js — chrome-context checks driving the UI's neeko object, plus secrets keychain, waiting-event and panel geometry checks; panelRect measures the visible box and macWindowDragging reads the macOS drag region through ctypes/libobjc
- tools/test_containers.js — chrome-context container/profile checks: window binding, CRUD, isolation
- tools/test_helper.py — checks for the declared helper binary: packaged, lazy start, restart on crash
- tools/test_privacy.py — first-launch plus browsing traffic test via mitmproxy, telemetry-disabled assertions
- tools/test_release.py — packaged-app identity test: program/profile name, bundle id, compiled-out services, prefs+UI, helper binaries
- tools/marionette.py — minimal WebDriver/Marionette client: run chrome-context scripts, send clicks
- tools/privacy_proxy.py — mitmproxy add-on logging connect/request/tls-failed as JSON lines to $NEEKO_PRIVACY_LOG
- tools/test_install.py — Linux: runs the installer in a throwaway HOME/XDG with another browser as implicit default; checks what it installs, that the default browser stays, what uninstall leaves
- tools/test_relaunch.js — three launches of one profile (quit normally between, Marionette's recommended prefs off): picker after a relaunch, no restore bar, session restore brings windows back in their containers

## Rules and traps

- Needs a built app first: make build before test_api/test_privacy, make release before test_release (macOS-only; on Linux test an installed app with --app ~/.local/share/<name>/app, launched with -app like its launcher: builds.command).
- Always use a fresh/throwaway profile; privacy test reuses one profile across its launches by design.
- test_api.py needs no internet; test_privacy.py runs ~6 minutes and drives real network via mitmproxy/uvx. On Linux both need an X display (Xvfb works) and launch dev builds with MOZ_CRASHREPORTER_DISABLE, like mach run.
- Scripts run in browser-window chrome context (gBrowser, document, Services), not page content — except test_api.js reaches the API via the neeko-ui frame.
- Release checks read expected identity from browser.json beside dist/ and Neeko's Firefox pin — keep them in sync with App build layer.
- test_api.py and test_privacy.py disable containers for their normal runs, because pages they open would otherwise wait for a container pick.
- App-running/process matching must match only the browser's own programs (macOS Contents/MacOS/firefox + helpers, Linux dist/bin/firefox + plugin-container): an unanchored dist/ pattern also kills compile jobs carrying -I…/dist/include, and plain ^…/dist/ still matches xpcshell/host tools run from dist/.
- Helper checks must prove no helper process or traffic exists until the first request, because an app with AI off must have neither.
- The release helper check requires a real signed file: dev builds link helpers into the app, but release copies them, so a symlinked or unsigned Mach-O helper must fail.

## What it talks to

- App build — make build and make release produce the apps these tests launch; test_release.py checks the helper layout that the build's copy step writes
- App build — make wipe (tools/app.ts) is what test_wipe.py exercises, including keychain and libsecret secret deletion, now also for schemaless file-backend items
- Runtime (Neeko helpers / API) — helper and API checks drive the neeko object and the helper process the runtime starts lazily; test_api checks the secrets waiting event that the runtime emits
- Runtime (container window replacement) — test_api geometry checks cover the placement of replacement windows, which the runtime re-applies until they stay on Linux
