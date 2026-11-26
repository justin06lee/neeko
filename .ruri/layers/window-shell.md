# neeko — Window shell

One layer of neeko's stack, owning `src/browser/neeko/NeekoWindow.sys.mjs, src/browser/neeko/neeko-ui.css, src/browser/neeko/neeko.css`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer window-shell` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer window-shell add|set|drop <section> …`. Where it and the code disagree, the code is right.

NeekoWindow.sys.mjs hooks every Firefox window before first layout to hide native UI, mount the custom UI frame, and overlay the page exactly over the UI's content slot. neeko.css hides Firefox chrome and stacks UI (z-index 1) under page (z-index 2); neeko-ui.css adds overridable helpers for UI pages. With no custom UI configured it does nothing and Firefox looks normal.

## Where to change what

- **Window hook / mount sequence:** src/browser/neeko/NeekoWindow.sys.mjs
- **UI source resolution (pref vs bundled):** src/browser/neeko/NeekoWindow.sys.mjs
- **Content-slot overlay positioning:** src/browser/neeko/NeekoWindow.sys.mjs, src/browser/neeko/neeko.css
- **API injection (neeko global):** src/browser/neeko/NeekoWindow.sys.mjs
- **Address-bar focus / fallback:** src/browser/neeko/NeekoWindow.sys.mjs
- **Firefox chrome hiding and stacking:** src/browser/neeko/neeko.css
- **Panel anchor for hidden-toolbar prompts:** src/browser/neeko/NeekoPanels.sys.mjs, src/browser/neeko/neeko.css
- **macOS window buttons and drag areas:** src/browser/neeko/neeko-ui.css, src/browser/neeko/NeekoWindow.sys.mjs, src/browser/neeko/neeko.css

## How it works

- **Window startup with custom UI:** NeekoWindow runs before first layout → Set neeko attribute so neeko.css hides Firefox UI without removing elements → Resolve UI URL from neeko.ui.path pref or bundled app, mount full-window #neeko-ui frame → Inject neeko API object into UI page → Track data-neeko-content element and position #tabbrowser-tabbox over it → Focus UI address bar via Cmd+L, else show Firefox address bar → Hang Firefox panels from top of page via NeekoPanels

## Key files

- src/browser/neeko/NeekoWindow.sys.mjs — per-window hook: hide chrome, mount UI frame, overlay page, inject API, focus address bar, wire panels
- src/browser/neeko/neeko.css — hides Firefox UI elements, stacks UI frame under page, defines panel anchor
- src/browser/neeko/neeko-ui.css — user-agent helpers for UI pages (e.g. macOS window buttons slot)

## Rules and traps

- Never remove hidden Firefox elements, only display:none them — Firefox logic depends on them staying in the document.
- Do nothing when no custom UI is configured; plain Firefox must be preserved.
- neeko-ui.css is a user-agent sheet: UI CSS must be able to override it.
- Page overlay must match the UI's data-neeko-content slot; default is zero-size until positioned.
- Window buttons and dragging: macOS places the buttons where the UI puts data-neeko-window-buttons, and the UI's -moz-window-dragging: drag areas move the window (NeekoWindow sets docShell.windowDraggingAllowed on every UI document; neeko.css keeps the page no-drag; neeko-ui.css makes controls no-drag). Linux keeps the system titlebar (firefox-neeko.js sets browser.tabs.inTitlebar 0 with GTK).

## What it talks to

- API client — injects the neeko global the UI page consumes
- API server — calls NeekoAPI for page API and NeekoPanels to re-anchor permission prompts
- Demo UI — provides index.html and the data-neeko-content slot this layer positions over
- Privacy defaults — reads neeko.ui.path pref to locate the custom UI
