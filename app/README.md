# Mustard Seed Church — Mobile App

A mobile app for [Mustard Seed Church](https://mscmascoutah.com) (Mascoutah, Illinois), built as an installable Progressive Web App (PWA). It installs to the home screen on iPhone and Android with its own icon, launches full-screen like a native app, and keeps working offline.

## Features

- **Home** — welcome + mission, live countdown to Sunday worship (10:15 AM Central, switches to a "gathering now" banner during the service), daily rotating Scripture verse (KJV), and quick actions (directions, sermons, give, email).
- **Sermons** — one-tap access to the church's sermon podcast on Spotify, the current series (Book of Jude), and a link to read the passage.
- **Journal** — take sermon notes during the message and keep a personal prayer list (mark requests answered). Everything is stored privately on the member's device; notes can be shared via the phone's share sheet.
- **Members** — a private members area:
  - **Profiles** — each member says who they are, lists their family (wife, husband, sons, daughters), and adds address, email, and phone. Each contact detail has its own share switch — nothing appears in the directory unless that member turned it on.
  - **Directory** — approved members browse the church family, with tap-to-call, tap-to-email, and tap-for-directions on whatever each person shared.
  - **Messages** — private one-to-one conversations between members, with a familiar chat-bubble interface.
  - **Approval process** — anyone can create an account, but it starts in a "waiting for approval" state: no directory, no messaging, just their own profile setup. The church admin sees every request (name + email) in a queue at the top of the Directory and taps **Approve** or **Decline**. Members can tap "Check approval status" to see when they've been let in. In demo mode, a "see the admin side" button lets you play both roles.
- **Give** — opens the church's real Tithe.ly giving form (one-time or recurring).
- **Connect** — address with Google/Apple Maps buttons, prayer request / contact form (opens the email app addressed to the church), service times, and About sections: mission, what we believe (1689 Baptist Confession, FIRE), elders & deacons, the Five Solas, and church distinctives with full descriptions. All of this — everything on the church website — is open to everyone, no account needed; only the members directory/messaging requires sign-in.
- **Website-matched design** — the app uses the church's actual brand: the logo's green (#26A659) with the site's white/near-black palette, black buttons, and a MUSTARD·SEED wordmark header, in light and dark themes.
- **Installable + offline** — web app manifest, app icons, and a service worker that caches the app so it opens instantly and works without a connection.
- Automatic light and dark themes.

## Files

```
app/
├── index.html            The entire app (HTML + CSS + JS, no build step, no dependencies)
├── manifest.webmanifest  PWA manifest (name, icons, colors, standalone display)
├── sw.js                 Service worker (offline caching)
├── firestore.rules       Security rules for the members area (see below)
└── icons/                App icons (192/512, maskable, apple-touch)
```

## The members area: demo mode vs. live

Member accounts, the directory, and messaging need a shared database so members see each other across devices. Out of the box the app runs the members area in **demo mode** — fully functional, but stored only on each device, with sample members — so you can explore it immediately.

To go **live** for the whole congregation, connect a free [Firebase](https://console.firebase.google.com) project (Google's app platform; the free "Spark" plan is plenty for a church this size):

1. Go to console.firebase.google.com → **Add project** (any name, e.g. "mustard-seed-app").
2. **Build → Authentication → Get started** → enable **Email/Password**.
3. **Build → Firestore Database → Create database** (production mode, any US location).
4. In **Firestore → Rules**, paste the entire contents of `firestore.rules` from this folder and click **Publish**. These rules enforce the privacy model — don't skip this step.
5. **Project settings (gear icon) → Your apps → Web (</>)** → register the app → copy the `firebaseConfig = { ... }` object.
6. In `index.html`, find `var FIREBASE_CONFIG = null;` and replace `null` with that object. Bump the version in `sw.js` and redeploy.
7. Sign up in the app once, then in Firebase console → Firestore → `members` collection, open your own document and set `approved: true` and `isAdmin: true`. From then on you approve everyone else with one tap inside the app (pending members appear at the top of the Directory).

### Privacy model

- The directory is **never public** — only signed-in, leader-approved members can read it.
- New signups see nothing until approved.
- Address, email, and phone appear in the directory **only** while that member's own share switch is on; the app never uploads an unshared detail.
- Messages are readable only by the two people in the conversation (enforced server-side by `firestore.rules`).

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
