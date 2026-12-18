# FLS Releases

Public build distribution for Jade Eye Launcher. Each `games/<slug>/manifest.json` describes one game: its version, its Windows, Linux, and optional server ZIPs, and an optional Android APK.

The launcher discovers every manifest on the `main` branch, checks the SHA-256 digest in each manifest, and downloads the matching build without a GitHub token. This repository contains release builds only; game source remains in its own repository.

## Releases

Two kinds of GitHub release live here, told apart by their tag:

| Release | Tag | "Latest" |
| --- | --- | --- |
| Launcher | `vMAJOR.MINOR.PATCH` | yes |
| Game | `<slug>-vMAJOR.MINOR.PATCH` (e.g. `super-smashnock-v0.15.2`) | never |

A game's builds are attached to its release, and its manifest names that release in `"release"`. Launcher 1.2.0 and later download from `https://github.com/JDubbs89/FLSReleases/releases/download/<slug>-v…/<asset>` and accept no other release for that game. The launcher picks its own updates by `vX.Y.Z` tag, not by GitHub's "latest" label. Older launchers still read that label, so a game release must never be marked latest. Builds are no longer committed to `games/<slug>/builds/`: git history keeps every committed build forever, and GitHub refuses files over 100 MB.

## Adding a game

1. Add `games/<slug>/manifest.json` (schema 1: `id`, `repository`, `title`, `platforms` with each build's `asset` name and `executable`) and a banner. The slug is lowercase letters, digits and dashes.
2. Give the game's repository an `FLS_RELEASES_TOKEN` secret with **Contents: write** on this repository.
3. At the end of the game's release job, after building:

```yaml
- uses: JDubbs89/FLSReleases/.github/actions/publish-game@main
  with:
    slug: my-game
    version: ${{ inputs.tag }}   # vX.Y.Z
    token: ${{ secrets.FLS_RELEASES_TOKEN }}
    files: |
      dist/my-game-*.zip
```

The action ([.github/actions/publish-game](.github/actions/publish-game/action.yml)) creates the `<slug>-vX.Y.Z` release (not latest) with the files, records each build's size and SHA-256 in the manifest, sets `version` and `release`, pushes the manifest, deletes all but the newest 3 releases of that game (`keep:` to change), and refreshes `<slug>-current`: a release holding the same files at a URL that never changes, `https://github.com/JDubbs89/FLSReleases/releases/download/<slug>-current/<asset>`, for servers that update themselves (an AMP instance, for example). Like game releases, it is never marked latest.
