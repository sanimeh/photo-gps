# Photo GPS

Android's **Photo Picker** hands apps photos without their GPS location. Photo GPS tries seven ways (A–G) to get a
photo with its location and shows which ones keep it on your phone. Each way has its own **Try** and **Reset**.

**Download** the newest APK from [Releases](https://github.com/sanimeh/photo-gps/releases) (Android 7 or newer):
- **Photo GPS · Android** (`PhotoGPS-Android-….apk`): native Kotlin app
- **Photo GPS · MAUI** (`PhotoGPS-MAUI-….apk`): the same app in .NET MAUI

## Install

1. On the phone, open [Releases](https://github.com/sanimeh/photo-gps/releases) and download the APK under **Assets**.
2. Open the file. If Android asks, allow your browser or file manager to install apps.
3. Newer versions install over older ones; your settings stay.

## Check that an APK is genuine

Every APK is signed with the same key. Its certificate's SHA-256 fingerprint is:

```
A5:37:8B:8F:80:ED:35:23:4F:16:BE:E1:6C:4E:4E:AA:32:DD:5D:00:1D:19:07:D0:3D:FE:E5:2E:AB:BE:2F:B4
```

Compare it with `apksigner verify --print-certs <file>.apk` (Android SDK build-tools). Each release also lists the
SHA-256 checksum of its APK.

## Results on the phones tested

Both apps showed the same result on every phone (✓ kept or added · ✗ removed by Android · – not possible here):

| Scenario | Galaxy S8<br>Android 9 · SDK 28 | Galaxy S10<br>Android 12 · SDK 31 | moto g stylus (2023)<br>Android 14 · SDK 34 | Pixel 7a<br>Android 17 · SDK 37 |
| --- | --- | --- | --- | --- |
| A · Photo Picker | ✓ location kept | ✓ location kept | ✗ location removed by Android | ✗ location removed by Android |
| B · Photo Picker with location access | – Not on this phone yet: needs a Google Play system update | – Not on this phone yet: needs a Google Play system update | – Not on this phone yet: needs a Google Play system update | – Not on this phone yet: needs a Google Play system update |
| C · Files app | ✓ location kept | ✓ location kept | ✓ location kept | ✓ location kept |
| D · Photo Picker, then add the location | ✓ location added afterwards (where the phone is now) | ✓ location added afterwards (where the phone is now) | ✓ location added afterwards (where the phone is now) | ✓ location added afterwards (where the phone is now) |
| E · App's own camera | ✓ location kept | ✓ location kept | ✓ location kept | ✓ location kept |
| F · Phone's camera app | ✓ location kept | ✓ location added by this app (the camera app saved none) | – Not on this phone: no camera app is switched on | ✓ location added by this app (the camera app saved none) |
| G · Choose image | ✓ location kept | ✓ location kept | ✗ location removed by Android | ✓ location kept |

On the Galaxy S8 and S10 A keeps the location because these phones have no system Photo Picker yet, so the
gallery opens instead. B needs Photo Picker extension 23, which Google delivers through Google Play system updates; none of the phones
tested had it yet.

## Report a problem

[Open an issue](https://github.com/sanimeh/photo-gps/issues/new/choose) with the app, its version (Settings → About)
and your phone. Please don't post coordinates or screenshots that show where you are. If the app crashes, it offers to
send a crash report by e-mail.

## Licence

Free to use, all rights reserved. See [LICENSE](LICENSE).
