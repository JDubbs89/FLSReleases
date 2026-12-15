# FLS Releases

Public build distribution for FLS Launcher. Each `games/<id>/manifest.json` describes one game and its current Windows, Linux, and optional server ZIPs in `games/<id>/builds/`.

The launcher discovers every manifest on the `main` branch, checks the SHA-256 digest in each manifest, and downloads the matching ZIP without a GitHub token. This repository contains release builds only; game source remains in its own repository.

Publishing a game means replacing its ZIPs and manifest together in one commit. The game workflow in `Ice-Burger/fragnock-2d-fighter` does that for Super Smashnock.
