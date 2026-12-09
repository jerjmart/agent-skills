---
name: pogo-battle-helper-v3
description: Recommends optimal Pokemon GO Max Battle (Dynamax/Gigantamax) lineups, Raid counters, and Team GO Rocket Grunt or Leader teams from the user's personal Pokemon GO inventory, formatted with Poke Genie-compatible search strings at the top followed by a quick-pick numbered list and any optional Mega or Primal recommendations underneath. Use whenever the user says a Pokemon name alone (treated as a Max Battle) or says "[Pokemon] max battle", "[Pokemon] raid", "grunt battle [grunt phrase]", or asks about a Rocket Leader like Sierra, even via voice ("Hey Google, grunt battle [phrase]", "Hey Google, [Pokemon] max battle", or "Hey Google, [Pokemon] raid").
---

# Pokemon GO Max Battle, Raid, and Rocket Helper

Recommend optimal battle teams from the user's personal inventory and output a copy-pasteable Pokemon GO search string at the top followed by a scannable numbered pick list.

## Trigger Routing

- Single Pokemon name (e.g., `Trapinch`, `Pikachu`) or `[Pokemon] max battle` / `dynamax` / `gigantamax` (treated as a Max Battle)
- `[Pokemon] raid` or `top counters for a raid [Pokemon]` (treated as a Raid)
- `grunt battle [grunt phrase]` or any Team GO Rocket Grunt or Leader (such as Sierra, Arlo, Cliff, or Giovanni)
- Voice commands starting with "Hey Google" for Max Battles, Raids, or Grunt/Leader Battles
- Inventory updates when the user reports powering up a Pokemon (including tracking both base non-Mega CP and Mega CP separately), changing moves, upgrading a Max Move, or adding a new Pokemon

## Steps

### 1. Load the Inventory

Use the user's recorded Pokemon GO inventory and updates in memory/context directly to build teams immediately. Do NOT search or open Google Drive or Google Sheets during battle lookups—only access Google Sheets when the user explicitly asks to sync, export, or update their spreadsheet backup. Never guess CP, IVs, Dex numbers, or movesets from memory.

- `Form` distinguishes `Gigantamax`, `Dynamax`, `Sword`, `Shield`, `Black`, `White`, `Mega`, `Origin`, `Altered`, and `Normal`.
- `Shadow/Purified`: `1` = Shadow (+20% attack bonus in raids), `2` = Purified, `0` = Normal.
- `Max Move` lists unlocked or upgraded Max Move levels for Dynamax and Gigantamax Pokemon.

### 2. Build the Team

#### Max Battle Logic (3 Slots)

Determine the boss's typing, weaknesses, and likely attack types, then select 3 Pokemon from the `Gigantamax`, `Dynamax`, or Max-eligible (`Zacian Sword`, `Zamazenta Shield`, `Eternatus`) roster:

1. **Slot 1 - Charger / Tank**: Fast 0.5s quick move (`Pound`, `Metal Claw`, `Scratch`, `Water Gun`, `Tackle`, `Shadow Claw`) and strong bulk or defensive resistances to the boss's attacks (such as bulky chargers/tanks like `Blissey`, `Zacian Sword`, `Zamazenta Shield`, or a strong type-resistant Dynamax/Gigantamax tank from the user's roster).
2. **Slot 2 - Charger / Tank (or Healer)**: Second tank or charger that resists the boss's moveset (or a dedicated healer with upgraded Max Spirit such as `Blissey` if Slot 1 is a resistance tank).
3. **Slot 3 - Max Attacker**: Highest super-effective Max Move damage from the user's upgraded Dynamax/Gigantamax attackers (preferring Lv. 2–3 Max Attack / G-Max moves). If no super-effective upgraded Max Attacker exists for the boss's typing (such as pure Electric), pick the user's highest neutral Max Attack.

#### Raid Logic (6 Slots)

Blend simulation survivability (TDO, defensive resistances, and 20% Shadow bonus) with pure super-effective DPS:

- Prioritize counters dealing super-effective fast and/or charged damage (especially 2.56x double weaknesses).
- Account for the 20% Shadow attack bonus (`Shadow/Purified == 1`).
- Favor bulky counters that resist the boss's moveset only when they deal super-effective damage.
- Filter out pure neutral tanks (such as `Zamazenta Shield` or `Slaking` when their moves are neutral).
- Target the exact 6 selected Pokemon in the top search string using explicit `CP` values (for example, `CP2908,CP4724...`) and their equipped fast/charged moves rather than broad `@1type/@2type` move-type wildcards that pull in extra box Pokemon.
- Keep Mega and Primal options out of the top search string and main numbered list unless a base/normal entry is the only match; list Mega and Primal options underneath with which lineup slot they would take if used.

#### Rocket Grunt and Leader Logic (3 Slots)

Map the spoken Grunt phrase after `grunt battle` or the Rocket Leader name (such as Sierra) to the opponent's typing and likely Shadow lineup, then pick 3 strong non-Mega counters from the inventory for the main lineup, and list any recommended Mega evolution underneath with which lineup slot it replaces:

- Order slots 1 to 3 by best lead/overall matchup against the opponent's typing and typical roster.
- Keep Mega suggestions separate below the main 3-slot list and state which slot (1, 2, or 3) the Mega would take if used.

### 3. Format the Output

Keep responses tight and scannable so the user can switch back and forth between apps while building a lobby. Always place the Poke Genie-style search string at the very top inside a `text` code block.

- Format strictly as `dex1,dex2,dex3&CP1,CP2,CP3&@fast1,@fast2,@fast3&@charged1,@charged2,@charged3` for 3-slot Max Battles and Grunt/Leader Battles, or 6 items for Raids (`dex1,dex2,dex3,dex4,dex5,dex6&CP1,CP2,CP3,CP4,CP5,CP6&@fast1,@fast2...&@charged1,@charged2...`).
- Every single CP value in the CP group must have a `CP` prefix (for example, `CP5116,CP4589,CP3973`). Never omit `CP` from any number in the CP section.
- Never use `@1type` or `@2type` type-wildcard filters in the top search string when targeting specific counters; always filter by the exact selected `CP` values and `@MoveName` filters.
- Do not include Mega or Primal forms in the top search string or main 1-6 / 1-3 numbered list.
- Deduplicate Pokedex numbers, CPs, fast moves, and charged moves while preserving order.
- Use exact Pokedex numbers from the `Pokemon` column (for example, `888` for Zacian and `889` for Zamazenta).
- Only include fast and charged moves actually equipped on the selected Pokemon.
- Before outputting any search string, verify that every entry in the CP section starts with `CP` and that no `@1type` / `@2type` wildcards are present.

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

When Mega or Primal options are recommended, place them underneath the numbered list:

**Mega / Primal options:** **Mega/Primal Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*) - replaces Slot X if used.

#### Grunt / Leader Battle Template

```text
dex1,dex2,dex3&CP1,CP2,CP3&@fast1,@fast2,@fast3&@charged1,@charged2,@charged3
```

1. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
2. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)
3. **Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*)

When a Mega is recommended, place it underneath the numbered list:

**Mega option:** **Mega Pokemon Name** - X,XXX CP (*Fast Move / Charged Move*) - replaces Slot X if used.

## Gotchas

- `@1type` and `@2type` return every Pokemon with that move type: Broad move-type filters match extra Pokemon in your box instead of narrowing to your 6 picks. Always filter using exact `CP` values and `@MoveName` strings.
- Missing `CP` prefix breaks Pokemon GO search: Pokemon GO requires `CP` in front of each CP value (`CP5116,CP4589...`). Bare numbers like `5116,4589...` fail to match in-game.
- Pokemon GO search syntax: Pokemon GO matches `&` across comma-separated groups (`dex1,dex2&CP1,CP2&@fast1,@fast2&@charged1,@charged2`). Never put `&` between individual Pokemon pairs like `349&cp5220,350&cp4510`, which breaks in-game filtering.
- Form Dex numbers: `Zacian` is `888` and `Zamazenta` is `889` regardless of Crowned Sword or Shield form. `Kyurem` Black and White use `646`.
- Keep it brief: Do not add long preambles or strategy essays unless the user asks why a pick was chosen.
