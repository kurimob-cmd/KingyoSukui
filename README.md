# Kingyo Sukui — Goldfish Scooping 🐟🏮

A Japanese summer-festival goldfish scooping game in a single HTML file.
Scoop goldfish with a fragile paper net (*poi*) — big, fast fish strain the wet
paper more, and when it tears, the game ends.

**Play:** https://kurimob-cmd.github.io/KingyoSukui/

## Features
- 12 goldfish varieties (Wakin, Demekin, Ranchu, Azumanishiki, Pearlscale,
  Sakura Kingyo, the legendary Golden Kingyo, …), each with its own shape,
  color pattern, size, speed, rarity and score
- Canvas-drawn fish with flowing tails, scales, fins and patterns; ripples,
  splashes and bubbles in the tank
- Poi durability: catches cost more for larger/faster fish, fast dragging and
  misses also wear the paper; tears appear as it weakens
- Encyclopedia (collection saved in `localStorage`), best score
- Result card PNG download, share URL (score + catches in the hash), X share
- Web Audio synthesized sound: water, splashes, taiko drum & shinobue-style
  festival BGM — no audio files
- Free, no sign-up, data stays on your device

## How to play
Press and drag to move the poi through the water. Release to lift it and scoop
every goldfish inside the ring. Collect all 12 varieties!

## Tech
Single `index.html`, vanilla JS + Canvas + Web Audio. Fonts: Yuji Syuku +
Kaisei Tokumin (Google Fonts).

Part of the 和 (Wa) mini-app series: KamonMaker, WagaraMaker, WairoMaker,
WaonMixer, OmamoriMaker, EkinameMaker, DarumaMaker, ZenGarden.
- When a new version is available, an update notice appears at the bottom of the page. Tap "Update" to switch to the latest version.
