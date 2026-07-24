# Salah → APK: full steps

You have these files (keep them together, same folder):

    index.html              the app (renamed from salah.html)
    manifest.webmanifest    app metadata
    sw.js                   service worker (offline + installability)
    icon-192.png
    icon-512.png
    icon-maskable-512.png

The flow is: **host on HTTPS → run PWABuilder on that URL → download signed APK → sideload.**
You cannot skip the hosting step — PWABuilder reads a live URL, not a local file.

---

## PART A — Host it (GitHub Pages, free, ~5 min)

1. Create a GitHub account if you don't have one.
2. New repository → name it `salah` → Public → Create.
3. Click **Add file → Upload files**. Drag in all 6 files above. Commit.
4. Repo **Settings → Pages**. Under "Build and deployment", Source = **Deploy from a branch**, Branch = **main**, folder = **/ (root)**. Save.
5. Wait ~1 minute. The page shows your URL:

       https://YOURNAME.github.io/salah/

6. Open that URL on your phone to confirm it loads over HTTPS. Notifications, sound, and "Add to Home Screen" now work even before you build the APK.

### Alternative host: your Contabo VPS
    sudo mkdir -p /var/www/salah
    sudo cp index.html manifest.webmanifest sw.js icon-*.png /var/www/salah/
Point an nginx server block at /var/www/salah, then:
    sudo certbot --nginx -d salah.freeddns.org
Use https://salah.freeddns.org as your URL below.

---

## PART B — Build the APK (PWABuilder, free)

1. Go to **https://www.pwabuilder.com**
2. Paste your URL (`https://YOURNAME.github.io/salah/`) → **Start**.
3. It scores the PWA. Manifest + service worker + icons are already set, so it should pass. Fix anything it flags (usually nothing).
4. Click **Package For Stores → Android**.
5. Choose **Signed APK** (not just AAB — AAB is for the Play Store; APK is what you sideload).
6. Options:
   - Package ID: `com.ehab.salah` (or anything unique, reverse-domain style)
   - App name: Salah
   - Leave signing as **"Create new"** — PWABuilder generates a keystore for you.
   - **DOWNLOAD AND SAVE THE `signing.keystore` + PASSWORDS** it gives you in the zip. You need them to ship updates later. Losing them = new app identity next time.
7. Download the zip. Inside is `app-release-signed.apk`.

---

## PART C — Install on your phone (sideload)

1. Copy `app-release-signed.apk` to the phone (USB, Google Drive, Telegram to yourself).
2. Tap it. Android will say "install unknown apps" is blocked → allow it for your file manager / browser just this once.
3. Install → open. It's now a real app with a launcher icon.
4. First launch: tap **Enable sound** and **Turn on notifications** once, same as before.

---

## What the APK CAN and CANNOT do

CAN:
- Real launcher icon, full-screen, no browser bar
- Notifications when the app is backgrounded (much more reliable than the web version)
- Works offline for the shell (prayer times still need internet to refresh)

CANNOT (a wrapped web app is still a web app inside):
- Block porn / see other apps. That needs a native VpnService or Accessibility app.
  Use Cloudflare family DNS instead: phone Settings → Network → Private DNS →
  `family.cloudflare-dns.com`. Thirty seconds, blocks adult sites device-wide, no APK.
- Fire notifications when the app is fully swiped away / phone deep-asleep for hours.
  For that you'd need a push server. Ask if you want the web-push + FastAPI version.

---

## Safety note
Only use **PWABuilder (Microsoft)** or **Bubblewrap (Google)**. Avoid random
"HTML to APK" sites (Appsgeyser, Web2Apk, etc.) — they inject ads/trackers and
some return tampered APKs. The two above build transparently from your own URL.

## Bubblewrap alternative (terminal, you have Node on Ubuntu)
    npm i -g @bubblewrap/cli
    bubblewrap init --manifest https://YOURNAME.github.io/salah/manifest.webmanifest
    bubblewrap build
Produces app-release-signed.apk locally. Needs Java JDK installed.
