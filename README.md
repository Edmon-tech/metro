# Metro Rider – Android APK

Android app for Metro Market **riders**. It opens the rider login/dashboard of your live site
(`https://nemeats.ph/metromarket/rider/`) and keeps working with the screen off.

## Get the APK
1. Create a new GitHub repository and upload everything in this folder (keep the `.github` folder).
2. **Actions** tab → **Build APK** → wait ~3-5 min (it also runs on every push).
3. Open the finished run → **Artifacts → MetroRider-apk** → download, unzip, install `MetroRider.apk`
   (allow "Install unknown apps").

Tag a version (e.g. `v1.0`) and the APK is also published under **Releases** (a download link for your riders).

## Change the site address
Actions → Build APK → Run workflow → type the address, or set a repository variable `SITE_URL`.

## What it does for riders
- Asks once for **location** and **notifications**, then runs a foreground service ("Metro Rider is online") so GPS
  sharing and new-order polling are not frozen when the screen is off or Google Maps is open.
- Asks once to be excluded from battery optimisation (needed on Xiaomi/Oppo/Vivo/Samsung phones).
- Screen stays on while the rider pages are open; the session stays logged in.
- Microphone for in-app calls, camera/photo picker for the profile photo, downloads, Maya/QR Ph payment pages,
  "Open in Google Maps" opens the Maps app, phone links open the dialer.
- "No connection" screen with retry; Back button navigates inside the app.

## Notes
- Site must be on **https**. Google sign-in is blocked by Google inside any WebView – riders use the normal login.
- On some phones also set: Settings → Apps → Metro Rider → Battery → **Unrestricted**.
- `release.keystore` (password `metromarket`) is included so updates install over old versions. Fine for
  sideloading; for Google Play use your own key via `KEYSTORE_FILE / KEYSTORE_PASSWORD / KEY_ALIAS / KEY_PASSWORD`.
- Never upload your PHP `config.php` (DB password, Maya keys) to a public repository.
