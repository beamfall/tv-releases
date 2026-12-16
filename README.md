# Beamfall TV releases

Signed builds of the Beamfall app for Android TV and Fire TV, published for sideloading.
This repository holds release assets only; the app's source lives elsewhere.

Each release carries:

- `beamfall-tv.apk`: the signed TV app
- `SHA256SUMS`: its SHA-256 checksum

## Download and verify

Check [Releases](https://github.com/beamfall/tv-releases/releases) first. If there is no
published release, the download links below will return 404. Once a release is available,
download both files to the same folder on a computer.

- https://github.com/beamfall/tv-releases/releases/latest/download/beamfall-tv.apk
- https://github.com/beamfall/tv-releases/releases/latest/download/SHA256SUMS

On macOS, open Terminal in that folder and run the following command.

```sh
shasum -a 256 -c SHA256SUMS
```

Continue only if the result is `beamfall-tv.apk: OK`.

## Install on Fire TV

Beamfall requires Android-based Fire OS. It cannot run on Vega OS.

1. Copy the verified APK to your Fire TV using a file transfer app or compatible USB drive.
2. Open the APK with a file manager. If prompted, allow that app to install unknown apps
   under **Settings → My Fire TV → Developer Options**.
3. Select **Install**, then **Open**. Turn off the file manager's installation permission
   once Beamfall is installed.

If you use **Downloader** from the Amazon Appstore instead, enter the APK link above and
select **Go**. Check the downloaded file against `SHA256SUMS` before installing it.
Allow installation for Downloader only while you install Beamfall.

## Install on Android TV

Transfer the verified APK to the TV and open it with a file manager. If prompted, allow
installations from that file manager, select **Install**, then revoke the permission.
