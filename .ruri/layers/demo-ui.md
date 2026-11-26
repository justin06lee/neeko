# neeko — Demo UI

One layer of neeko's stack, owning `ui/`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer demo-ui` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer demo-ui add|set|drop <section> …`. Where it and the code disagree, the code is right.

Demo UI is a plain HTML/CSS/JS browser interface that demonstrates every neeko API feature and nothing else. It talks only to the global `neeko` object (see docs/api.md) and is intentionally replaceable. A newcomer must grasp: it owns no privilege — all browser work goes through the API, while shell-provided mount points position the page and window controls, drag/no-drag areas are marked in CSS for macOS window moving, and every new API feature lands here as a demo, including the window container/profile picker.

## Where to change what

- **Tab list:** ui/app.js, ui/index.html, ui/style.css
- **Address bar and back/forward/reload navigation:** ui/app.js, ui/index.html
- **Permission prompt bar with click-delay:** ui/app.js, ui/index.html
- **Downloads list:** ui/app.js, ui/index.html
- **Fullscreen button:** ui/app.js, ui/index.html
- **Tab details round 2 (favicon, mute, crash, duplicate, move):** ui/app.js, ui/index.html, ui/style.css
- **Tab groups:** ui/app.js, ui/index.html, ui/style.css
- **Browser's own pages and settings/search demo:** ui/app.js, ui/index.html
- **Window profile/container picker:** ui/app.js, ui/index.html, ui/style.css
- **Window drag regions:** ui/style.css
- **Layout and dark theme:** ui/style.css, ui/index.html

## How it works

- **Tab updates render:** API emits tab/event updates → app.js keeps tabs/items maps and currentId → rebuilds tab list item (title, close, status) → updates address bar unless user is editing → updates back/forward/reload state
- **Permission prompt round-trip:** prompt event stored in prompts map by id → app.js renders promptBar with delayed Allow/Deny buttons → PROMPT_DELAY (500ms) guards against click-jacking → user answer sent back through neeko API → bar cleared
- **Download progress:** download events update downloadList → section unhidden while active → entries show progress/status until done

## Key files

- ui/app.js — tab/address/prompt/download logic built only on global `neeko`
- ui/index.html — shell mount points (data-neeko-content, data-neeko-window-buttons) plus toolbar/tabs/prompt/downloads elements
- ui/style.css — grid layout (tab sidebar, toolbar, content), dark theme, window-drag regions

## Rules and traps

- Build only on the `neeko` global; no privileged Firefox access from this layer.
- Do not remove or rename data-neeko-content and data-neeko-window-buttons mount points.
- Do not overwrite the address bar while the user is typing (editing guard).
- Keep the prompt-button delay; never answer prompts instantly on appearance.
- Keep CSP script-src chrome:; no remote or inline scripts.
- Mark window drag regions in the stylesheet; a drag style added to an already-showing element does not take effect until it is redrawn.

## What it talks to

- API client — every tab, navigation, prompt, fullscreen, and download call goes through the `neeko` global
- Window shell — shell mounts this page, overlays page content on data-neeko-content, and places macOS window buttons at data-neeko-window-buttons
