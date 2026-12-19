# Aemous Prism — releases

This repository is the release channel for **Aemous Prism**, the Aemous desktop
app that opens many profiles side by side as tabs (and, later, cloud phones).
Aemous Firefox is published in
[`codeno1r/aemous-releases`](https://github.com/codeno1r/aemous-releases) and
Aemous Chromium in
[`codeno1r/aemous-chromium-releases`](https://github.com/codeno1r/aemous-chromium-releases).

Only builds published here are accepted by the Aemous server: every official
build is attested, so a copy built elsewhere cannot sign in.

## Release layout

- One GitHub release per version, tagged `v<version>` (for example `v0.1.0`),
  **not** marked pre-release.
- Each release carries the Velopack output for that version:

  | File | Used by |
  |------|---------|
  | `AemousPrism-win-Setup.exe` | the download page and the dashboard (first install) |
  | `AemousPrism-<version>-full.nupkg` (and `-delta.nupkg` when there is one) | the app's built-in updater |
  | `releases.win.json` / `RELEASES` | the app's built-in updater |

  macOS files (`.dmg` / `.pkg`) are added here once the Mac build ships.
- The release body is shown as the release notes in the Community Hub.

## Publishing

From the `aemous` repository (Git Bash):

```bash
prism/scripts/publish.sh <version> [--notes-file notes.md]
```

The script builds the release, signs it, packs it with Velopack, creates the
release here, and posts the notes to the Community Hub. It targets this repo by
default; `BROWSER_RELEASES_REPO_PRISM` overrides the destination for the server.

## Consumers

- `GET /api/browser/check-update?currentVersion=&engine=prism&platform=`
- `GET /api/browser/releases?engine=prism`
- `GET /api/downloads/latest` (public; lists Prism only after its first release)
- The app's own updater (Velopack, reading this repo's latest release)

The first three are served by `server/src/lib/browser-releases.ts`, which caches
GitHub responses for five minutes per engine.
