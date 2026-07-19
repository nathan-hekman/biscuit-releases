# Biscuit releases

Release artifacts for [Biscuit](https://biscuit.tel), a pixel dog for your Mac.

This repository exists so the app's updater has a feed it can read without a
token. The application source lives in a separate private repository; only
build outputs are published here.

Each release carries:

- `Biscuit-<version>-arm64.dmg` — what you download the first time
- `Biscuit-<version>-arm64.zip` — what the in-app updater installs from
- `latest-mac.yml` — the update feed electron-updater reads

To install Biscuit, buy it at [biscuit.tel](https://biscuit.tel). Downloading
a build here without a licence key will not unlock the app.
