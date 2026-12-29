# AGENTS.md

Read `~/git/personal/slopbro/TV-HANDOVER.md` first for the TV's IP/SSH
access, CDP, root exec bridge, and standing rules. This file covers what's
specific to this repo.

## What this is

`type: web` Homebrew app (`nl.arnolderuiter.grandprixradio`) — standalone
player for grandprixradio.nl with live now-playing info. Exists as a
**separate app**, not a feature bolted onto f1tv-webos, because F1TV's own
CSP (`frame-ancestors 'self'`) blocks embedding it there at all — confirmed,
not a design choice.

## Build

```sh
sh build.sh
```

Same hand-rolled `.ipk` pattern as f1tv-webos/family7-webos (see that
comment at the top of `build.sh`). Version from `appinfo.json`, but **don't
hand-bump it** — CI auto-derives from the release tag at build time.

## Testing changes live

Same pattern as the other apps: `scp` the changed files to
`/media/developer/apps/usr/palm/applications/nl.arnolderuiter.grandprixradio/`
on the TV, relaunch, verify before committing.

## Rules

- **Central app list:** this app is in `../webos-apps` (one Homebrew Channel repository for all our webOS apps). It is updated by hand:
  after every release here, run `ghm workflow run update.yml --repo ArnoldDeRuiter/webos-apps` (`ghm` is `gh` as ArnoldDeRuiter). When this repo is renamed, removed or made private, update `apps.json` there by hand.
- Never `git push` — Captain pushes himself.
