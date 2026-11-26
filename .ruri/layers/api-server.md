# neeko — API server

One layer of neeko's stack, owning `src/browser/neeko/NeekoAPI.sys.mjs, src/browser/neeko/NeekoDownloads.sys.mjs, src/browser/neeko/NeekoPanels.sys.mjs, src/browser/neeko/NeekoSettings.sys.mjs, src/browser/neeko/NeekoBookmarks.sys.mjs, src/browser/neeko/NeekoPages.sys.mjs, src/browser/neeko/NeekoPageParent.sys.mjs, src/browser/neeko/NeekoPageChild.sys.mjs, src/browser/neeko/NeekoHelpers.sys.mjs, src/browser/neeko/NeekoContainers.sys.mjs, src/browser/neeko/NeekoSecrets.sys.mjs, src/browser/neeko/NeekoSecrets.worker.js`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer api-server` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer api-server add|set|drop <section> …`. Where it and the code disagree, the code is right.

Privileged per-UI-page Firefox-side implementation of the neeko API: tabs (icons, mute, crash/error, duplicate, move, groups), navigation, prompts, fullscreen, downloads, bookmarks, browser-owned pages, profile containers, browser import, default-browser handling, fallback theming, find-in-page, status and events. It is built as message-port RPC exchanging only plain-data messages ({id, method/result/error} and {event, data}) so the same API can later run sandboxed. A newcomer must grasp: nothing live crosses the boundary, events are opt-in via events.listen, unhandled events fall back to Firefox's own UI, import/browser calls are click-gated so several profiles must go in one call, a window without a container loads nothing until the UI picks one, and a keychain call that waits on a system prompt is never cancelled but raises a waiting event. Helper processes, binaries declared in browser.json and found under neeko-helpers next to firefox, are a lazily started, product-neutral runtime in NeekoHelpers.sys.mjs.

## Where to change what

- **RPC request/response dispatch:** src/browser/neeko/NeekoAPI.sys.mjs
- **Tabs open/close/select/duplicate/move, favicon, sound, mute, crash/error state:** src/browser/neeko/NeekoAPI.sys.mjs
- **Tab groups (create/remove/update, groupId membership):** src/browser/neeko/NeekoAPI.sys.mjs
- **Profiles/containers per window (list/create/update/remove/clear, ephemeral switching, window binding, picker gating, replacement window placement on Linux):** src/browser/neeko/NeekoContainers.sys.mjs, src/browser/neeko/NeekoWindow.sys.mjs, src/browser/neeko/NeekoAPI.sys.mjs
- **Browser import (other browsers, bookmarks-file, single/multi-profile fromBrowser, result shapes):** src/browser/neeko/NeekoImport.sys.mjs, src/browser/neeko/NeekoAPI.sys.mjs, src/browser/neeko/NeekoPageParent.sys.mjs, src/browser/neeko/NeekoPageChild.sys.mjs
- **Navigation (go/back/forward/reload/URL) and fullscreen handling:** src/browser/neeko/NeekoAPI.sys.mjs
- **Event subscription (events.listen):** src/browser/neeko/NeekoAPI.sys.mjs
- **Permission prompts and bookmarks request with Firefox fallback:** src/browser/neeko/NeekoAPI.sys.mjs, src/browser/neeko/NeekoPanels.sys.mjs
- **Browser-owned pages (about: pages, neekoPage go/open/settings/search, private flag):** src/browser/neeko/NeekoPages.sys.mjs, src/browser/neeko/NeekoAPI.sys.mjs
- **Downloads list, state mapping, actions plus change events:** src/browser/neeko/NeekoDownloads.sys.mjs, src/browser/neeko/NeekoAPI.sys.mjs
- **Find in page (request event, find/next/previous/highlight/close):** src/browser/neeko/NeekoAPI.sys.mjs
- **Link status and loading messages:** src/browser/neeko/NeekoAPI.sys.mjs
- **Helper processes (browser.json-declared binaries under neeko-helpers, lazy start on first request, crash restart with backoff):** src/browser/neeko/NeekoHelpers.sys.mjs, src/browser/neeko/NeekoAPI.sys.mjs, src/browser/neeko/neeko-api.js
- **Secrets (keychain per profile: has/set/delete/change, waiting event while a system prompt is up; helper.fetch secrets option → X-Neeko-Secret-<name>):** src/browser/neeko/NeekoSecrets.sys.mjs, src/browser/neeko/NeekoSecrets.worker.js, src/browser/neeko/NeekoHelpers.sys.mjs

## How it works

- **UI method call:** UI page sends {id, method, params} as plain data → Per-page NeekoAPI instance dispatches to Firefox internals → Result converted to plain data, returned as {id, result} → Failure returned as {id, error: {message}}
- **Event with fallback:** UI declares interest via events.listen → Firefox occurrence emits only to listening pages as {event, data} → If UI handles it (e.g. prompts.open, downloads.start), Firefox panel stays closed and UI answer is carried out → If nobody listens, Firefox's own panel/UI steps in
- **Helper call:** neeko.helper.fetch / neekoPage.helper.fetch → NeekoAPI or NeekoPageParent picks the caller (ui|page:<name>, container, private) → NeekoHelpers starts <GreBinD>/neeko-helpers/<name> on first request, reads {"port":N} → system-module fetch to 127.0.0.1 adds Authorization: Bearer and X-Neeko-* headers (caller-set ones are refused) → body streams back as helper.chunk/helper.end messages into a real Response
- **Keychain call waiting on a system prompt:** A keychain call (set/has/delete/change, or the secret read in a helper request) starts in NeekoSecrets → If it is still outstanding after one second, a waiting event fires with { waiting: true } → The call is never cancelled or timed out; it returns when the user answers the system prompt → On return, a waiting event fires with { waiting: false }

## Key files

- src/browser/neeko/NeekoAPI.sys.mjs — per-UI-page RPC server: tabs, navigation, prompts, fullscreen, events and fallback logic
- src/browser/neeko/NeekoHelpers.sys.mjs — lazy lifecycle of browser.json-declared helper processes
- src/browser/neeko/NeekoContainers.sys.mjs — profile/container store, userContextId binding, ephemeral switching with wipe, wipe/clear and change events, and re-placing a replacement window on Linux until it stays
- src/browser/neeko/NeekoWindow.sys.mjs — per-window container binding, picker gating and pending-URL handling
- src/browser/neeko/NeekoImport.sys.mjs — imports from other browsers with plain-data result shapes, single profile or multi-profile profiles[] map
- src/browser/neeko/NeekoPanels.sys.mjs — hangs Firefox's panels (prompts, passwords, add-on installs, downloads) from the page top; hands permission prompts to a listening UI and keeps the downloads panel shut while the UI shows downloads
- src/browser/neeko/NeekoDownloads.sys.mjs — window downloads as plain data plus change events over Firefox Downloads list
- src/browser/neeko/NeekoPages.sys.mjs — private-window first-tab start-page swap and neekoPage private flag
- src/browser/neeko/NeekoPageParent.sys.mjs — page-side parent actor including click-gated container/import calls
- src/browser/neeko/NeekoPageChild.sys.mjs — page-side child actor exposing click state and container id
- src/browser/neeko/neeko-api.js — UI/page-side client for the plain-data contract
- helpers/hello.py — the demo app's helper (tools/test_helper.py is the echo helper test_api.js runs against)
- src/browser/neeko/NeekoSecrets.sys.mjs — secrets API (names, validation, change events, waiting event) and readSecret, which only NeekoHelpers uses
- src/browser/neeko/NeekoSecrets.worker.js — ChromeWorker: js-ctypes to macOS Security.framework SecItem* or Linux libsecret, with test-only keychain redirection

## Rules and traps

- Only plain data crosses UI boundary; never pass live Firefox objects.
- Send an event only to pages that subscribed via events.listen.
- Nobody listening means Firefox's own UI handles it; do not suppress native panels by default.
- Tab and download ids are small session-unique numbers via WeakMap so they survive UI reloads.
- One NeekoAPI/NeekoDownloads view per UI page; lifetime ends with the page.
- Listening for find or status hides Firefox's find bar / status bubble; unknown menu names are rejected by the build.
- Helper processes start lazily on the first request, never at startup; an app with the feature off must have no process and no traffic.
- Helper binaries are looked up at <GreBinD>/neeko-helpers/<name>; the neeko.helpers.path pref overrides that for tests only.
- Shipped helpers must be real signed files, not symlinks; only dev builds link them.
- A helper must exit when its stdin closes, because make stop does not kill helper processes and a leftover helper can hold its port.
- Neeko stays product-neutral: no keys, secrets or product-specific details in its code or docs.
- Helper requests reject unknown options (like the rest of the API); callers can't set Authorization, Host or X-Neeko-* headers, a request that tries is refused, not stripped.
- Secret values never return to the UI or a page, nor appear in errors or logs; only NeekoHelpers reads one (readSecret), for a request that names it. No keychain means reject, never a file.

## What it talks to

- API client — UI side neeko-api.js speaks the {id,method}/{event,data} plain-data contract documented in docs/api.md
- Window shell — per-window hook creates the per-page NeekoAPI and injects it into the mounted UI
- Firefox engine — wraps native tabs, session, Downloads.sys.mjs/DownloadsCommon, permission notifications, and toolbar panels
- Build packaging — helper binaries declared in browser.json are packaged by tools/app.ts and the Makefile into the dev build (as links), the macOS .app (as signed copies) and the Linux archive/installer under neeko-helpers/ (app-build layer)
