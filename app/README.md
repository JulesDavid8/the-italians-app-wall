# Mustard Seed Church — Mobile App

A mobile app for [Mustard Seed Church](https://mscmascoutah.com) (Mascoutah, Illinois), built as an installable Progressive Web App (PWA). It installs to the home screen on iPhone and Android with its own icon, launches full-screen like a native app, and keeps working offline.

## Features

- **Home** — welcome + mission, live countdown to Sunday worship (10:15 AM Central, switches to a "gathering now" banner during the service), daily rotating Scripture verse (KJV), and quick actions (directions, sermons, give, email).
- **Sermons** — one-tap access to the church's sermon podcast on Spotify, the current series (Book of Jude), and a link to read the passage.
- **Journal** — take sermon notes during the message and keep a personal prayer list (mark requests answered). Everything is stored privately on the member's device; notes can be shared via the phone's share sheet.
- **Give** — opens the church's real Tithe.ly giving form (one-time or recurring).
- **Connect** — address with Google/Apple Maps buttons, prayer request / contact form (opens the email app addressed to the church), service times, and About sections: mission, what we believe (1689 Baptist Confession, FIRE), the Five Solas, and church distinctives.
- **Installable + offline** — web app manifest, app icons, and a service worker that caches the app so it opens instantly and works without a connection.
- Automatic light and dark themes.

## Files

```
app/
├── index.html            The entire app (HTML + CSS + JS, no build step, no dependencies)
├── manifest.webmanifest  PWA manifest (name, icons, colors, standalone display)
├── sw.js                 Service worker (offline caching)
└── icons/                App icons (192/512, maskable, apple-touch)
```

## How to publish (free, ~5 minutes)

The app is static files — any web host works. The simplest option is **GitHub Pages**:

1. In this repository go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, select the branch and `/ (root)`, and save.
3. The app will be live at `https://<user>.github.io/<repo>/app/`.

You can also point a subdomain of the church site at it (e.g. `app.mscmascoutah.com`) or upload the `app/` folder to the church's existing WordPress host.

> **Note:** PWAs require HTTPS (GitHub Pages provides it automatically).

## How members install it

- **iPhone (Safari):** open the app URL → tap **Share** → **Add to Home Screen**. (The app shows this hint automatically on iOS.)
- **Android (Chrome):** open the app URL → tap the **Install app** button on the Home tab (or Chrome's own install prompt).

## Updating content

Everything editable lives near the top of `index.html`:

- **Service time:** search for `SERVICE_DOW` / `SERVICE_H` / `SERVICE_M` in the script (`0, 10, 15` = Sunday 10:15 AM Central) and the "Sundays · 10:15 AM" text.
- **Current sermon series:** search for "Book of Jude".
- **Links:** the Spotify show, Tithe.ly form, maps, and email addresses are plain URLs in the HTML.
- **Verses:** the `VERSES` array in the script.

After editing, bump the cache version in `sw.js` (`msc-app-v1` → `msc-app-v2`) so installed apps pick up the update.

## App stores (optional, later)

Because this is a standards-based PWA, it can be wrapped and submitted to the Google Play Store / Apple App Store later with tools like [PWABuilder](https://www.pwabuilder.com/) — no rewrite needed.
