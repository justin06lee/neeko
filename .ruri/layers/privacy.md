# neeko — Privacy defaults

One layer of neeko's stack, owning `src/browser/neeko/firefox-neeko-privacy.js, src/browser/neeko/firefox-neeko.js, src/browser/neeko/NeekoPrivacy.sys.mjs, branding/prefs.js`. The whole stack, and how the layers connect, is in `.ruri/architecture.md`.
Don't edit this file: ruri writes it. `ruri layer privacy` prints it with every line numbered, what git says changed in this layer lately and what sessions learned working here; once you have read it that way, put right what your work changed — `ruri layer privacy add|set|drop <section> …`. Where it and the code disagree, the code is right.

This layer sets Neeko's no-telemetry baseline: default prefs in firefox-neeko-privacy.js plus a few non-privacy defaults in firefox-neeko.js, with branding/prefs.js as the per-browser override point. Startup-only behavior that prefs cannot express lives in NeekoPrivacy.sys.mjs (DRM-gated plugin updates). Browsers built on Neeko inherit all of it automatically from first launch unless they explicitly override it.

## Where to change what

- **No-telemetry / privacy default prefs:** src/browser/neeko/firefox-neeko-privacy.js
- **DRM-gated codec/plugin update behavior:** src/browser/neeko/NeekoPrivacy.sys.mjs
- **Custom UI path default:** src/browser/neeko/firefox-neeko.js
- **Helper-process executable fallbacks:** src/browser/neeko/firefox-neeko.js
- **Per-browser pref overrides:** branding/prefs.js

## How it works

- **Startup pref precedence:** Firefox reads defaults/preferences in reverse alphabetical order → Firefox's firefox.js sets its own values → firefox-neeko-privacy.js and firefox-neeko.js override them → branding firefox-branding.js / prefs.js overrides Neeko → User about:config / Settings changes win at runtime
- **DRM-gated plugin updates:** NeekoPrivacy.init() runs once before first window → Check media.eme.enabled; if DRM on, default media.gmp-manager.updateEnabled to true → Observe media.eme.enabled for later user opt-in → Firefox waits ~10s after DRM opt-in before checking aus5.mozilla.org

## Key files

- src/browser/neeko/firefox-neeko-privacy.js — the privacy defaults: KILL-list off-switches plus approved defaults
- src/browser/neeko/NeekoPrivacy.sys.mjs — startup privacy behavior prefs cannot express (DRM-gated plugin updates)
- src/browser/neeko/firefox-neeko.js — non-privacy Neeko defaults: neeko.ui.path plus helper-process fallbacks
- branding/prefs.js — this browser's own defaults, read after Neeko's so they win

## Rules and traps

- Defaults, not locks: any pref here can be switched back by the browser's own prefs or by the user in about:config/Settings.
- Do not rename firefox-neeko*.js casually: reverse-alphabetical load order is what makes Neeko beat firefox.js and lose to firefox-branding.js.
- NeekoPrivacy.init() only ever turns plugin updates on after DRM opt-in; it must never turn them off or override a browser that defaults them on.
- What prefs cannot do (e.g. app updates) belongs elsewhere, not in the privacy pref file.

## What it talks to

- Firefox engine — every pref was verified against Firefox 156.0.1 source; load order comes from modules/libpref/Preferences.cpp
- App build — Makefile / tooling places these pref files and NeekoPrivacy into the branded build and wires neeko.ui.path
- Window shell / API server — run after this layer; they inherit the privacy baseline set here at startup
