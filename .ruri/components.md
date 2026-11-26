# Component library

Every piece of this project's interface ruri has on file: the user's own
name for it, its handle, and its files. When the user names something
here, this is what they mean — go straight to its files rather than
searching for their words. Before building interface, look here first
and reuse what exists: `ruri search <words>` finds one, `ruri show <slug>`
reads it with its code and its pictures, `ruri add <slug>` copies it into
place, `ruri help` says the rest.

ruri maintains this file. Don't edit it by hand; it is rewritten whenever
the library changes.

## helper-panel — the helper panel
Demo UI: ⋯ menu's Helper items (Ask/Stop/Give it a secret) and the tab list's Helper section: streams the demo helper's answer via neeko.helper.fetch, and a password field that keeps a secret in the keychain via neeko.secrets
Its files: ui/index.html
