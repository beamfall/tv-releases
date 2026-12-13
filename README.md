# Beamfall TV releases

Signed builds of the Beamfall app for Android TV and Fire TV, published for sideloading.
This repository holds release assets only; the app's source lives elsewhere.

Each release carries:

- `beamfall-tv.apk`: the signed TV app
- `SHA256SUMS`: its SHA-256 checksum

The latest build is always at:

- https://github.com/beamfall/tv-releases/releases/latest/download/beamfall-tv.apk
- https://github.com/beamfall/tv-releases/releases/latest/download/SHA256SUMS

Verify a download before installing it:

```sh
shasum -a 256 -c SHA256SUMS
```

Fire TV devices running Vega OS cannot run this app; only Android-based Fire OS devices are supported.
