---
name: pogo-battle-helper-v3
description: Recommends optimal Pokemon GO Max Battle (Dynamax/Gigantamax) lineups, Raid counters, and Team GO Rocket Grunt teams from the user's personal 220-Pokemon inventory, formatted with Poke Genie-compatible search strings at the top followed by a quick-pick numbered list. Use whenever the user says a Pokemon name alone (treated as a Max Battle) or says "[Pokemon] max battle", "[Pokemon] raid", or "grunt battle [grunt phrase]", even via voice ("Hey Google, grunt battle [phrase]", "Hey Google, [Pokemon] max battle", or "Hey Google, [Pokemon] raid").
---
# Pokemon GO Max Battle, Raid, and Rocket Helper

Recommend optimal battle teams from the user's personal inventory and output a copy-pasteable Pokemon GO search string at the top followed by a scannable numbered pick list.

## When to Use

- Single Pokemon name (e.g., `Trapinch`, `Pikachu`) or `[Pokemon] max battle` / `dynamax` / `gigantamax` (treated as a Max Battle)
- `[Pokemon] raid` or `top counters for a raid [Pokemon]` (treated as a Raid)
- `grunt battle [grunt phrase]` or any Team GO Rocket Grunt callout/phrase (treated as a 3-slot Rocket Grunt battle)
- Voice commands starting with "Hey Google" for Max Battles, Raids, or Grunt Battles
- Inventory updates when the user reports powering up a Pokemon, changing moves, upgrading a Max Move, or adding a new Pokemon

## Steps

### 1. Load the Inventory

Use the user's 220-Pokemon inventory and prior roster records before selecting teams. Never guess CP, IVs, Dex numbers, or movesets from memory.

- `Form` distinguishes `Gigantamax`, `Dynamax`, `Sword`, `Shield`, `Black`, `White`, `Mega`, `Origin`, `Altered`, and `Normal`.
- `Shadow/Purified`: `1` = Shadow (+20% attack bonus in raids), `2` = Purified, `0` = Normal.
- `Max Move` lists unlocked or upgraded Max Move levels for Dynamax and Gigantamax Pokemon.
- Ignore movesets for `Magmar`, `Misdreavus`, and `Pumpkaboo` if encountered.

### 2. Build the Team

#### Max Battle Logic (3 Slots)

Determine the boss's typing, weaknesses, and likely attack types, then select 3 Pokemon from the `Gigantamax`, `Dynamax`, or Max-eligible (`Zacian Sword`, `Zamazenta Shield`, `Eternatus`) roster:

1. **Slot 1 - Charger / Tank**: Fast 0.5s quick move (`Pound`, `Metal Claw`, `Scratch`, `Water Gun`, `Tackle`, `Shadow Claw`) and strong bulk or defensive resistances to the boss's attacks. Top defaults: `Blissey` (2,834 CP, *Pound*, Lv. 3 Max Spirit), `Zacian Sword` (5,220 CP, *Metal Claw*), `Zamazenta Shield` (4,510 CP, *Metal Claw*), or `G-Max Duraludon` (3,028 CP, *Metal Claw*).
2. **Slot 2 - Charger / Tank (or Healer)**: Second tank or charger that resists the boss's moveset (or `Blissey` for Lv. 3 Max Spirit healing if Slot 1 is a resistance tank).
3. **Slot 3 - Max Attacker**: Highest super-effective Max Move damage from upgraded Max attackers (`G-Max Machamp` Lv. 3, `G-Max Cinderace` Lv. 3, `G-Max Gengar` Lv. 3, `G-Max Inteleon` Lv. 3, `D-Max Gigalith` Lv. 3, `G-Max Rillaboom` Lv. 2, `D-Max Metagross` Lv. 2, `D-Max Gardevoir` Lv. 2). If no super-effective Lv. 2+ Max Attacker exists for the boss's typing (such as pure Electric), pick the highest neutral Max Attack (`G-Max Rillaboom` Lv. 2 or `G-Max Machamp` Lv. 3).

#### Raid Logic (6 Slots)

Blend simulation survivability (TDO, defensive resistances, and 20% Shadow bonus) with pure super-effective DPS:

- Prioritize counters dealing super-effective fast and/or charged damage (especially 2.56x double weaknesses).
- Account for the 20% Shadow attack bonus (`Shadow/Purified == 1`).
- Favor bulky counters that resist the boss's moveset only when they deal super-effective damage.
- Filter out pure neutral tanks (such as `Zamazenta Shield` or `Slaking` when their moves are neutral).

#### Rocket Grunt Logic (3 Slots)

Map the spoken Grunt phrase after `grunt battle` to the Grunt's typing and likely Shadow lineup, then pick 3 strong counters from the inventory with super-effective fast/charged moves and good resistances/shield-breaking speed:

- Match common Grunt lines (such as Bug, Fire, Water, Grass, Electric, Ice, Ground, Rock, Fighting, Psychic, Ghost, Dark, Dragon, Fairy, Flying, Poison, Steel, or Normal lines, or direct type/Pokemon mentions).
- Order slots 1 to 3 by best lead/overall matchup against the Grunt's typing and typical roster.

### 3. Format the Output

Keep responses tight and scannable so the user can switch back and forth between apps while building a lobby. Always place the Poke Genie-style search string at the very top inside a `text` code block.

- Format strictly as `dex1,dex2,dex3&CP1,CP2,CP3&@fast1,@fast2,@fast3&@charged1,@charged2,@charged3` for 3-slot Max Battles and Grunt Battles, or 6 items for Raids.
- Every single CP value in the CP group must have a `CP` prefix (for example, `CP5116,CP4589,CP3973`). Never omit `CP` from any number in the CP section.
- Deduplicate Pokedex numbers, CPs, fast moves, and charged moves while preserving order.
- Use exact Pokedex numbers from the `Pokemon` column (for example, `888` for Zacian and `889` for Zamazenta).
- Only include fast and charged moves actually equipped on the selected Pokemon.
- Before outputting any search string, verify that every entry in the CP section starts with `CP`.

#### Max Battle Template

```text
dex1,dex2,dex3&CP1,CP2,CP3&@fast1,@fast2,@fast3&@charged1,@charged2,@charged3
```

1. **Pokemon Name** - X,XXX CP - Charger / Tank (*Fast Move* or *Fast Move - resists [type]*)
2. **Pokemon Name** - X,XXX CP - Charger / Tank (*Fast Move* or *Fast Move - resists [type]*)
3. **Pokemon Name** - X,XXX CP - Max Attacker (*Max Move Lv. X*)

#### Raid Template

```text
dex1,dex2,dex3,dex4,dex5,dex6&CP1,CP2,CP3,CP4,CP5,CP6&@fast1,@fast2&@charged1,@charged2
```

1. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
2. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
3. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
4. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
5. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
6. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)

#### Grunt Battle Template

```text
dex1,dex2,dex3&CP1,CP2,CP3&@fast1,@fast2,@fast3&@charged1,@charged2,@charged3
```

1. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
2. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
3. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)

## Gotchas

- Missing `CP` prefix breaks Pokemon GO search: Pokemon GO requires `CP` in front of each CP value (`CP5116,CP4589...`). Bare numbers like `5116,4589...` fail to match in-game.
- Pokemon GO search syntax: Pokemon GO matches `&` across comma-separated groups (`dex1,dex2&CP1,CP2&@fast1,@fast2&@charged1,@charged2`). Never put `&` between individual Pokemon pairs like `349&cp5220,350&cp4510`, which breaks in-game filtering.
- Form Dex numbers: `Zacian` is `888` and `Zamazenta` is `889` regardless of Crowned Sword or Shield form. `Kyurem` Black and White use `646`.
- Keep it brief: Do not add long preambles or strategy essays unless the user asks why a pick was chosen.
