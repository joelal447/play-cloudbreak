# Cloudbreak: Sky Isles

A floating-island adventure that runs in a web browser. Bridge between islands, mine gold, wake a sleepy rival, meet New Zealand birds and break the red crystal.

**Play:** https://joelal447.github.io/play-cloudbreak/ · **Version:** 4.2

## How to play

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

Two birds visit small side islands in every solo or practice round. There are eight to meet, and the book is saved on that device.

## Duel (two devices)

Choose Duel. One player hosts and shares the eight-character code. Both devices need the same version and an internet connection. The matching service and library come from PeerJS.

## Technical notes

Everything is in `index.html`. It uses WebGL 2, lowers its own detail on slow devices, and falls back to a flat view if WebGL 2 is missing. Add `?flat` to the address to force the flat view. Progress is kept in the browser under `cloudbreak` and `cloudwins`.
