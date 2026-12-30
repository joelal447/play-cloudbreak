# Cloudbreak: Sky Isles

A floating-island adventure that runs in a web browser. Solve nine puzzle islands, build a home island of your own, meet New Zealand birds and battle a sleepy rival.

**Play:** https://joelal447.github.io/play-cloudbreak/ · **Version:** 5.0

## Island voyage

Nine islands, each with its own kind of puzzle: bridges, limited blocks, pushing stones, a colour song in te reo Māori, crumbling tiles, mirrors, balancing scales, levers and Flint's keep. Light the beacon to finish an island and open the next. Each island also hides a pounamu.

Nothing is timed. **Z** undoes one step, **R** starts the island again and **H** gives bigger and bigger hints.

## My island

Build with blocks earned everywhere else. It saves after every change.

- **Earn blocks:** first beacon on an island 20, replay 5, pounamu 15, new bird 5, winning a battle 10 to 20, losing one 5.
- **Place:** click or press E. **Take back:** Q or right-click. You always get the block back.
- **Choose:** number keys, [ and ], or tap the bar. New pieces unlock as you light beacons.
- **Look up and down:** R and F, or drag.

Every bird you have met visits, and the island grows as you light beacons.

## Battle Flint

1. Mine gold to unlock Ruby, the red crystal. Easy needs one gold, Normal two islands' gold, Brave all three.
2. Flint sleeps until you mine your first gold. After that, he heads for your home crystal.
3. Break Ruby before Flint breaks your home crystal.

| Action | Keyboard | Tablet |
|---|---|---|
| Walk forward / back | Up / Down arrows, or W / S | Left pad |
| Turn | Left / Right arrows, or drag | Drag |
| Sidestep | A / D | Left pad |
| Look up / down | Drag | Drag |
| Jump | Space | Jump |
| Build a bridge | Hold B | Hold Bridge |
| Gather, stun, hit, greet a bird | Hold E (press E for birds) | Pulse |
| More power (3 crystals) | U | Power |
| Garden (3 blocks) / Fortify (1 crystal) | G / F | Tap the buttons on the left |
| Change view | V | Switch view |
| Pause | Esc or P | Pause |

Practice mode keeps Flint asleep. There are no countdowns and no rewards for speed. After a loss, your home starts the next round with extra shield.

## Bird book

Two birds visit small side islands in every battle or practice round. There are eight to meet, and the book is saved on that device.

## Duel (two devices)

Choose Online duel. One player hosts and shares the eight-character code. Both devices need the same version and an internet connection. The matching service and library come from PeerJS.

## Technical notes

Everything is in `index.html`. It uses WebGL 2, lowers its own detail on slow devices, and falls back to a flat view if WebGL 2 is missing. Add `?flat` to the address to force the flat view. Progress and the home island are kept in that browser only, under `cloudbreak` and `cloudwins`, so they do not follow you to another device.
