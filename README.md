# FLS Releases

Public build distribution for FLS Launcher. Each `games/<id>/manifest.json` describes one game and its current Windows, Linux, and optional server ZIPs in `games/<id>/builds/`.

The launcher discovers every manifest on the `main` branch, checks the SHA-256 digest in each manifest, and downloads the matching ZIP without a GitHub token. This repository contains release builds only; game source remains in its own repository.

Publishing a game means replacing its ZIPs and manifest together in one commit. The game workflow in `Ice-Burger/fragnock-2d-fighter` does that for Super Smashnock.

The game workflow needs the `FLS_RELEASES_TOKEN` Actions secret: a fine-grained token owned by `JDubbs89`, limited to this repository with **Contents: read and write**. This publishing credential stays in GitHub Actions; players do not need a token.

Launcher self-update binaries can be attached to GitHub releases of this repository. Game manifests and builds are read directly from `main` and do not require a GitHub release.
