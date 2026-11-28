# PhoneLink for iPhone (native app)

Wraps the PhoneLink page from your PC in a real iOS app: Taptic Engine haptics, locked landscape,
screen stays awake, native gyro, and no certificate warning.

## 1. Build the .ipa on GitHub (free, no Mac needed)
1. Create a GitHub repo and upload everything in this folder, including the hidden `.github` folder.
2. Open the repo's **Actions** tab. "Build PhoneLink.ipa" runs by itself (or press Run workflow). Takes a few minutes.
3. Open the finished run and download **PhoneLink-ipa** under Artifacts. Unzip it to get `PhoneLink.ipa`.

## 2. Install it on your iPhone from Windows
1. Install **Sideloadly** (sideloadly.io) and iTunes + iCloud from apple.com (not Microsoft Store versions, if Sideloadly asks).
2. Plug in your iPhone, open Sideloadly, drag in `PhoneLink.ipa`, enter your Apple ID, press Start.
3. On the iPhone: Settings > Privacy & Security > turn on **Developer Mode** (restart), then Settings > General >
   VPN & Device Management > trust your Apple ID.
4. Free Apple IDs: reinstall every 7 days. (Paid developer account lasts a year.)

## 3. Use it
1. Run PhoneLink on the PC. Open the app, type the PC address shown under the QR code (like 192.168.1.20).
2. Allow the Local Network prompt. Pair with the 6-digit code once.
3. Use "Change PC" on the start screen if your PC's address changes.

Not tested on a device by me: if the first GitHub build fails, open the failed run's log and send me the error.
