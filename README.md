# 🚗 Family License Plate Game

A live, shared license-plate spotting game for road trips. Tap a state when you
spot its plate — everyone in the car sees it update instantly on a cool map of the US.

**How to play:** open the site, enter your name + pick a color, and tap states as
you spot their plates. Whoever taps a state first "claims" it. The live feed and
leaderboard update on everybody's phone in real time.

---

## One-time setup (≈ 2 minutes) — turn on live sync

The map and game work on their own, but to make everyone's phones sync you need a
free Firebase database. No credit card required.

1. Go to **https://console.firebase.google.com** and click **Add project**.
   Name it anything (e.g. `plate-game`), accept defaults, skip Google Analytics.
2. In the left menu open **Build → Realtime Database → Create Database**.
   - Pick a location, then choose **Start in test mode** → Enable.
3. In the top-left, click the ⚙️ gear → **Project settings**. Scroll to **Your apps**,
   click the **`</>` (Web)** icon, give it a nickname, and **Register app**.
   Firebase shows you a `firebaseConfig = { ... }` block — copy those values.
4. Open **`firebase-config.js`** in this repo and paste each value in
   (keep the quotes). Make sure **`databaseURL`** is included.
5. Commit & push. Done — everyone now syncs live. 🎉

> Test mode lets anyone with the link read/write the game (perfect for family).
> It auto-expires in 30 days; if you're still road-tripping, in the Realtime
> Database **Rules** tab set both `.read` and `.write` to `true`.

---

## Where it's hosted

This repo is published with **GitHub Pages**. Your live link is:

```
https://mschlotterbeck12-ai.github.io/license-plate-game/
```

Share that link with the whole family.

---

## Files
- `index.html` — the entire game (map, UI, real-time logic)
- `firebase-config.js` — your database credentials (you fill this in)
