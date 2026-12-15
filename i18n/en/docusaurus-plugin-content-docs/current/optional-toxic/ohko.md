---
title: "No Guard + OHKO"
---

**2.1.0-alpha.1 candidate:** implemented in the test package. Minecraft battles, NPC spawning and dialogue still require validation. This is not an announcement of a published release.

**Hugo, o Tudo ou Nada** · Lv. 65 · optional during the campaign

Reference: [Wolfey, #8 · 7:57](https://www.youtube.com/watch?v=621lrISdNi8&t=477s).

## The plan

Mega Hawlucha passes No Guard to allied Snorlax with Entrainment; Snorlax uses Fissure or Horn Drill. The AI avoids observed type immunities, revealed Sturdy and invalid level differences. In Trick Room it waits for the transfer before attempting the OHKO.

## Counterplay

No Guard does not bypass Protect, Sturdy, immunities or OHKO level restrictions. Interrupt Hawlucha before the transfer.

> I only need one hit. The problem is, now I can land it.

## Campaign team

| Pokémon | Ability | Item | Nature | EVs | Moves |
|---|---|---|---|---|---|
| Hawlucha | `limber` | `mega_showdown:hawluchanite` | jolly | HP 4, ATK 252, SPE 252 | `entrainment`, `closecombat`, `acrobatics`, `protect` |
| Snorlax | `thickfat` | `cobblemon:sitrus_berry` | careful | HP 252, DEF 252, SPD 4 | `fissure`, `horndrill`, `bodyslam`, `protect` |
| Clefairy | `friendguard` | `cobblemon:eviolite` | bold | HP 252, DEF 252, SPD 4 | `followme`, `helpinghand`, `moonblast`, `protect` |
| Incineroar | `intimidate` | `cobblemon:sitrus_berry` | careful | HP 252, ATK 4, SPD 252 | `fakeout`, `flareblitz`, `knockoff`, `partingshot` |

IVs: 31 in all stats. Empty bag; no bag-item uses. Rematch after 1,000 ticks (about 50 seconds at 20 TPS). Signature items are not presented as rewards.

[← Back to the Toxic Club](/optional-toxic/)
