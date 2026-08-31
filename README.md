# keepsake 🏷️

Your memories live in the things you touch. Tap a keepsake with your phone and the whole trip comes back — no app, no account, just the object.

A single-file NFC keepsake prototype that turns a tapped object into a *living, shared memory experience*: auto-generated daily reels, spotlights, stats, scan streaks, and multi-device pairing.

## Try it

Run it by opening `index.html` in a browser, or at the GitHub Pages URL:

**<https://vikranthl-18.github.io/keepsake>**

On any phone with NFC you could point that tag at this page — but for now it's a fully interactive demo you can drive in the browser (press `p` for the pairing panel).

## What it does

- **Home dashboard** — your keepsakes with device-aware greetings and activity feed
- **Scan reel** — tap a keepsake for a full-screen story of the memory
- **Today's Spotlight** — a hero moment picking a highlight with an AI-flavored reason
- **Memory stats** — streaks, album, and engagement
- **Multi-device pairing** — simulate multiple phones scanning the same tag; their taps, streaks, and moments merge into one group memory that persists across reloads

## Stack

- One self-contained `index.html` — inline CSS + vanilla JS, zero build step, zero dependencies
- Placeholder photos load from picsum.photos at runtime
- State persists in each browser's `localStorage` (demo simulation — a real backend would be needed for true cross-device sync)

## Notes

- This is a design prototype demonstrating the *experience layer* (the hub, pairing, streaks) behind an NFC keepsake. The NFC chip itself is commodity tech — the moat is the memory experience, not the tag.