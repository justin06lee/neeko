# neeko — API client

One layer of neeko's stack, owning `src/browser/neeko/neeko-api.js`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer api-client` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer api-client add|set|drop <section> …`. Where it and the code disagree, the code is right.

UI-side `neeko` global injected into the custom UI page before page scripts run. It turns every API call into a message-port RPC (promise of the reply) and delivers server events to listeners. It never touches Firefox directly, so the same file works sandboxed; it carries only plain data.

## Where to change what

- **RPC call mechanism:** src/browser/neeko/neeko-api.js
- **Event subscription mechanism:** src/browser/neeko/neeko-api.js
- **neeko global surface:** src/browser/neeko/neeko-api.js

## How it works

- **API call:** UI calls neeko method → neeko-api.js assigns id and posts message with method plus params over port → pending promise stored by id → reply message resolves or rejects promise with result or error
- **Event delivery:** Firefox posts event message over port → neeko-api.js looks up listeners by event name → each listener invoked with event data, errors reported not propagated

## Key files

- src/browser/neeko/neeko-api.js — UI-side neeko global: message-port RPC plus event listeners

## Rules and traps

- File value is a function taking the MessagePort; do not leak other globals into the page.
- Keep all payloads plain data; nothing here touches Firefox directly.
- Isolate listener exceptions with reportError so one bad listener cannot break event delivery.

## What it talks to

- Window shell — receives the MessagePort from it and is injected by it before page scripts
- API server — every call is a message to it; every event arrives as a message from it
- Demo UI — the UI built only on this neeko global
