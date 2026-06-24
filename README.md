# 🚗 Family License Plate Game

A live, shared license-plate spotting game for road trips. Tap a state when you
spot its plate — everyone in the car sees it light up instantly on a cool map of
the United States.

## ▶️ Play now

**https://mschlotterbeck12-ai.github.io/license-plate-game/**

Share that link with the whole car. Each person enters their name, picks a color,
and starts tapping states as they spot the plates.

## How to play
1. Open the link on your phone.
2. Enter your name and pick a color.
3. When you spot a license plate from a state, **tap that state on the map**.
4. It lights up in your color for *everyone* — first to tap a state claims it.
5. Watch the **live leaderboard** and **feed** update in real time across all phones.

Tapped one by mistake? Tap your own state again to un-claim it. Need a fresh game?
Use **Reset game** (clears the board for everybody).

## Status: ✅ fully set up
Live syncing is already connected and working — nothing else to configure.

> **One future note:** the database runs in Firebase "test mode," which expires
> around **July 24, 2026**. If you're still playing after that, plates will stop
> saving. To keep it running forever: in the
> [Firebase console](https://console.firebase.google.com/project/plate-game-3dc33/database)
> open **Realtime Database → Rules**, set both `.read` and `.write` to `true`, and
> click **Publish**.

## Files
- `index.html` — the entire game (US map, UI, real-time logic)
- `firebase-config.js` — public Firebase project keys that connect the live sync

---
*Made for road trips.* 🇺🇸
