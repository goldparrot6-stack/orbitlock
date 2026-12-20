# Orbit Lock

A mobile-ready, one-tap timing mini game with score, combos, golden sweet spots, shield regeneration, dual-lock previews, procedural Web Audio chimes, and escalating levels.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fgoldparrot6-stack%2Forbit-lock)

## Features

- **Simple one-tap controls:** Tap anywhere, use the bottom `LOCK` thumb pad, or press `Space` / `Enter` / `ArrowUp` (`P`/`Esc` to pause, `M` to mute).
- **Addictive loop:** Every lock reverses orbit direction and builds your combo multiplier up to `×8`.
- **Golden sweet spot & shield healing:** Hit the center pip for `PERFECT`; chain 3 in a row to restore a shield (or earn `+50` when full).
- **Progressive levels:** Bonus diamond gems (Lv 2+), Dual Lock previews (Lv 4+), and drifting arcs (Lv 5+) with rotating palettes.
- **Mobile-ready & persistent:** Responsive canvas dial, `touch-action: none`, safe-area insets, haptics, synthesized audio, and `localStorage` best scores.

## Deploy on Vercel

1. Click the **Deploy with Vercel** button above, or import this repository in [Vercel](https://vercel.com/new) (static site — no build command or output directory needed).
2. Or deploy via CLI:
   ```bash
   npx vercel --prod
   ```
