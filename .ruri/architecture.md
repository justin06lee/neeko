# neeko — architecture

The shape of this project, for a model that has never seen it: the stack it is built as, top to bottom, how the parts connect, where things are, how to run it. This is the index. Each layer has a sheet of its own in `.ruri/layers/` — where to change what inside it, how it works, its key files, its traps — so read the one for the layer you are about to work in (`ruri layer <slug>` prints it), and leave the rest. Where the work stands — git, decisions, what worked and what didn't, what's open — is in catchup.md beside this file.
Don't edit this file: ruri writes it. `ruri architecture` prints it with every line numbered, and once you have read it that way you can put right what your work changed — `ruri architecture add|set|drop <section> …`. The user corrects it on the architecture page.

Read from the repo at 18f19ca; folded forward from finished turns since. Where it and the code disagree, the code is right.

neeko is a framework on top of Firefox that hides Firefox's interface and lets you build any browser UI in plain HTML/CSS/JS, with Firefox underneath for real browser functionality.

## The stack, top to bottom

1. **Demo UI** — Plain HTML/CSS/JS demo browser UI built only on the neeko API (`ui/`) → `.ruri/layers/demo-ui.md`
2. **API client** — UI-side neeko global; message-port RPC plus event listeners over plain data (`src/browser/neeko/neeko-api.js`) → `.ruri/layers/api-client.md`
3. **Window shell** — Privileged per-window hook: hides Firefox UI, mounts custom UI, overlays page, injects API (`src/browser/neeko/ · 3 files`) → `.ruri/layers/window-shell.md`
4. **API server** — Privileged Firefox-side API: tabs, groups, navigation, prompts, fullscreen, downloads, bookmarks, settings, pages, find, status, notifications plus fallbacks (`src/browser/neeko/ · 12 files`) → `.ruri/layers/api-server.md`
5. **Fallback theme** — App theme variables applied to Firefox-drawn dialogs, doorhangers, and bars (`src/browser/neeko/ · 3 files`)
6. **Menu trimming** — browser.json menus allowlist trimming Firefox menubar and context menus (`src/browser/neeko/ · 2 files`)
7. **Privacy defaults** — No-telemetry default prefs plus startup privacy behavior browsers inherit automatically (`src/browser/neeko/, branding/ · 4 files`) → `.ruri/layers/privacy.md`
8. **App build** — Makefile plus bun/surfer tooling turning app folder into branded Firefox build and package (`./, tools/, configs/ +1 · 7 files`) → `.ruri/layers/app-build.md`
9. **Test harness** — Marionette end-to-end API, mitmproxy privacy, and release-identity checks (`tools/, helpers/ · 12 files`) → `.ruri/layers/test-harness.md`
10. **Firefox engine** — Pinned Firefox 156.0.1 source plus artifact binaries; tabs, session, extensions, rendering (`engine/`)

## How it flows

- **Custom UI action:** demo UI (ui/app.js) → neeko global (src/browser/neeko/neeko-api.js) → message-port RPC → API server (src/browser/neeko/NeekoAPI.sys.mjs) → Firefox window (NeekoWindow.sys.mjs) → Firefox engine (engine/)
- **Unhandled prompt fallback:** Firefox prompt event → API server (src/browser/neeko/NeekoAPI.sys.mjs) → no UI listener detected → fallback panels (src/browser/neeko/NeekoPanels.sys.mjs) → panel anchored to page top edge
- **App build and launch:** app folder (browser.json, ui/, branding/, helpers/) → build tooling (tools/app.ts) → helper links (dev) or signed copies (release) in neeko-helpers/ → surfer + mach artifact build (engine/) → dev profile launch (Makefile run) → window shell (src/browser/neeko/NeekoWindow.sys.mjs)
- **Browser-owned page:** pages/<name>.html → NeekoPages mapping to about:<name> → sandboxed about: content process → neekoPage child/parent actors → API server settings/search/tab calls

## Where things are

- ui/ — demo custom UI: index.html plus app.js built only on neeko API
- src/browser/neeko/ — all neeko privileged code: window hook, API server, panels, prefs
- src/browser/neeko/NeekoPages.sys.mjs plus NeekoPageParent/Child — about: pages mapping and neekoPage bridge, incl. private start page
- src/browser/neeko/NeekoTheme.sys.mjs plus neeko-theme.css/dialog — app theme on Firefox dialogs, doorhangers, bars
- src/browser/neeko/NeekoMenus.sys.mjs plus NeekoMenuNames — browser.json menus trimming
- src/browser/neeko/NeekoSettings.sys.mjs — shared UI/page settings store
- src/browser/neeko/NeekoBookmarks.sys.mjs — bookmark panel fallback and request event
- src/browser/neeko/NeekoHelpers.sys.mjs — app helper-process lifecycle, lazy start and restart
- src/browser/neeko/NeekoSecrets.sys.mjs plus NeekoSecrets.worker.js — per-profile OS keychain secrets (Keychain, libsecret), waiting event, never returned to UI or pages
- pages/ — browser-owned pages served as about: names with base href fix, incl. start/private
- branding/ — the app's icon and default prefs; can replace any Firefox branding file
- configs/ — per-OS build configs: common/, linux/, macos/, windows/
- configs/macos/helper.entitlements — signing entitlements for Mach-O helper binaries
- tools/ — app-folder build, new-browser scaffolder, API/privacy/release tests
- helpers/ — sample helper binaries used by helper-process tests
- docs/ — api.md, using-neeko.md, lessons, privacy inventory/decisions/research

## How to run it

- make — set up if needed, build, and launch with ui/ and throwaway profile
- make build — artifact dev build only using Mozilla prebuilt core
- make update — quit running dev build, rebuild, and relaunch
- make release — full from-source build packaged into dist/ as .app and .dmg
- python3 tools/test_api.py — end-to-end API and bundled UI checks, 10 seconds
- python3 tools/test_privacy.py — mitmproxy connection audit from fresh profile, ~6 minutes
- python3 tools/test_release.py — packaged app identity, prefs, and bundled UI check
- bun tools/new-browser.ts ../mybrowser --name MyBrowser — scaffold browser repo with neeko submodule

## Conventions

- Keep neeko code in its own folders; patches to Firefox files few and minimal
- Never modify engine code (dom/, layout/, netwerk/, js/, gfx/) without asking and explaining update cost
- Every new API feature must have a fallback, docs, and demo UI coverage
- neeko API only for browser's own UI, never web pages; treat web content as untrusted
- Verify every pref/build-flag against current Firefox source, never memory or chats
- Add features one at a time following ROADMAP.md; flag MPL-2.0 licensing questions
- Run privacy test after every Firefox update or network-touching change; new connections need approval
- After significant changes verify build works and patches still apply cleanly

## What it does

- Hides Firefox chrome; custom ui/ fills window before first paint
- Content slot via data-neeko-content positions real page
- macOS window buttons via data-neeko-window-buttons element
- Falls back to normal Firefox UI, keeping tabs/extensions/session working
- JS tabs, navigation, address bar API with favicon, sound, mute, crash, duplicate, move, groups, events
- Private windows use app start/private page; pages know neekoPage.private
- Profiles as containers, one per window, with picker, manage, clear, switchable ephemeral, events
- Default-browser check, set, and needed event
- Import bookmarks, history, logins incl multi-profile per-profile counts, plus file
- Fallback theming plus menu trimming for Firefox-drawn dialogs, doorhangers, bars, menus
- Notification bars and permission prompts API with actions, styling, no flash
- Find-in-page plus link/loading status events using Firefox engine
- Downloads list with progress, open, reveal, cancel, retry, remove
- Browser-owned about: pages from pages/ with neekoPage go/open/settings/search
- App-folder build from browser.json plus branding plus ui, artifact/full/release
- Lazily started helper binaries; streaming fetch proxied to them
