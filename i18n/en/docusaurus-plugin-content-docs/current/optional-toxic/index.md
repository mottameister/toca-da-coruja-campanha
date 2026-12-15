---
title: "Toxic Club — optional encounters"
---

**2.1.0-alpha.1 candidate:** implemented in the test package. Minecraft battles, NPC spawning and dialogue still require validation. This is not an announcement of a published release.

Nine optional encounters inspired by Wolfey’s ranking. They belong to the `tdc` series with no prerequisite trainer or series defeats, and do not block the journey to Champion Motta. They are repeatable and do not challenge players on sight. Instance RCT level caps and other rules still apply.

The core combinations and play order come from [Wolfey’s video](https://www.youtube.com/watch?v=621lrISdNi8). Four-Pokémon teams, support, levels, EVs, items and characters are campaign recreations rather than imports of complete teams supplied by him. NPCs use the default RCT appearance.

| Rank | Trainer and strategy | Level |
|---|---|---|
| #10 | [Eco, o Imitador: Imprison + Transform](/optional-toxic/imprison) | 35 |
| #9 | [Dora, a Fiscal da Folga: Entrainment Trap](/optional-toxic/truant) | 45 |
| #8 | [Hugo, o Tudo ou Nada: No Guard + OHKO](/optional-toxic/ohko) | 65 |
| #7 | [Norma, a Padronizadora: Normalize Trap](/optional-toxic/normalize) | 60 |
| #6 | [Brisa, a Inalcançável: Drifblim: Minimize + Baton Pass](/optional-toxic/batonpass) | 50 |
| #5 | [Bis, o Repetidor: Encore + Disable Trap](/optional-toxic/encore) | 55 |
| #4 | [Cascalho, o Sem Vez: Rock Slide em dupla](/optional-toxic/rockslide) | 30 |
| #2 | [Breu, o Alquimista: Muk de Alola + Smeargle](/optional-toxic/moody) | 70 |
| #1 | [Clara, a Inabalável: Chansey + Shuckle](/optional-toxic/guardsplit) | 75 |

## What about Dive Cats?

The third-ranked strategy at [24:27](https://www.youtube.com/watch?v=621lrISdNi8&t=1467s) depends on priority Assist calling Dive, with Lagging Tail/Full Incense delaying the return. That generation-5 interaction was subsequently patched. The inspected RCT trainer loader accepts predefined generation-9 formats. **Dive Cats has therefore not been activated as a tenth trainer**: repeating Dive under modern rules would not recreate it. A retro encounter requires separate support and its own tests, without changing the entire campaign’s rules.

## How to challenge

Use the 2.1 candidate on server and clients with compatible Cobblemon 1.8.4, RCT API 0.16.2, RCT Mod 0.19.2 and Mega Showdown 1.4. It replaces the previous campaign JAR: do not load two copies of the same mod. Base campaign requirements, including ZA Mega, still apply. Encounters use RCT’s normal NPC system; they have not been placed in the server world.

## AI behaviour

The AI uses public battle history, explicit allied targets and legal moves. It does not alter randomness, damage, accuracy, flinch rates or Moody boosts. Normal battle rules may stop an attempted action. If a planned action is unavailable or the core is dismantled, it uses native RCT AI. This implementation covers the central combinations described in the profiles, not every situational decision or variant mentioned in the video.
