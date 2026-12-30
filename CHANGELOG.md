# Changelog

## 1.6.0 - 8 December 2026

The Goblin and Orc release, built on 1.5.0. The 1.6.0-dev sections below list each test build.

- Goblin: poison barely hurts and the foraging bonus is smaller. On `rf-goblin-positive`, `poisonDamageFactor` -0.5 becomes -0.9 and `forageDropRate` 1.35 becomes 0.25. The two attribute lines are plain words.
- Orc: the extra hunger drain is gone. `saturationLossFactor` 0.4 is removed from `rf-orc-negative`. The big stomach (`maxSaturationFactor` 1.5 on `rf-orc-positive`) stays.
- Orc: the `ork` MaxCollisionBox height goes from 2.694 to 2.95, the cap on the Orc's collider height at the biggest body size.
- Orc: the `modeldesc-ork` text now reads "Loud, strong and big-stomached."
- No dependency changes from 1.5.0.
- Pairs with RF Mechanics 1.10 and Diet Setup 1.7: the Goblin and Orc traits and diets need all three.

For Vintage Story 1.22.6.

## 1.6.0-dev.4 - 7 December 2026

Text fixes, built on 1.6.0-dev.3. No stat or dependency changes.

- README: the version is 1.6.0-dev.4 and the headline now describes the Orc pass 2 changes.
- Orc: the `modeldesc-ork` text no longer says "always hungry". It now reads "Loud, strong and big-stomached."

For Vintage Story 1.22.6.

## 1.6.0-dev.3 - 6 December 2026

Test build for Orc pass 2 build 2, built on 1.6.0-dev.2.

- Orc: the extra hunger drain is gone. `saturationLossFactor` 0.4 is removed from `rf-orc-negative`, and its trait line is gone. The big stomach (`maxSaturationFactor` 1.5 on `rf-orc-positive`) stays.
- Player Model Library and Diet Setup now read no extra loss for the Orc.
- No dependency changes from 1.6.0-dev.2.

For Vintage Story 1.22.6.

## 1.6.0-dev.2 - 6 December 2026

Test build for Orc pass 2 build 1, built on 1.6.0-dev.1.

- Orc: the `ork` MaxCollisionBox height goes from 2.694 to 2.95. Width stays 0.940. This is a hard cap on the Orc's collider height at the biggest body size.
- Orc: the `modeldesc-ork` text now reads "Loud, strong and always hungry. An Orc follows blood, eats the kill where it falls and grows from the hunt." The old hunger and stomach sentence is gone.
- Orc: `rf-orc-negative` keeps `saturationLossFactor` 0.4. Player Model Library and Diet Setup both read that stat, so removing it would change hunger and Diet Setup's demand model. `rf-orc-positive` keeps `maxSaturationFactor` 1.5.
- No dependency changes from 1.6.0-dev.1.

For Vintage Story 1.22.6.

## 1.6.0-dev.1 - 5 December 2026

Test build for Goblin pass 2, built on 1.5.0.

- Goblin trait values: `rf-goblin-positive` `poisonDamageFactor` -0.5 becomes -0.9 and `forageDropRate` 1.35 becomes 0.25. `rf-goblin-negative` keeps `forageDropRate` -0.1.
- Goblin: the two changed attribute lines are plain words, "Poison barely hurts" and "Finds a little more when foraging".
- README pairs this build with RF Mechanics 1.10 and Diet Setup 1.6.
- No dependency changes from 1.5.0.

For Vintage Story 1.22.6.

## 1.5.0 - 3 December 2026

- Elf trait values: `rf-elf-positive` gains `bowsProficiency` 0.15 and `steadyAim` 0.2. `rf-elf-negative` loses `oreDropRate` -0.2 and gains `crossbowsProficiency` -0.25. `miningSpeedMul` -0.35 stays on `rf-elf-negative`; `bowDrawingStrength` 0.25, `rangedWeaponsAcc` 0.35 and `animalSeekingRange` -0.6 stay on `rf-elf-positive`.
- Elf: the `bowDrawingStrength` 0.25 attribute line now reads "Casts a fishing line well" instead of a bow draw percentage. The ore yield line is gone. Three new plain attribute lines, "Quick hands with a bow", "Steadier aim with a bow" and "Slow hands with a crossbow".
- `bowsProficiency` and `crossbowsProficiency` are read by Combat Overhaul and the crossbow mod; `steadyAim` is read by Combat Overhaul's aiming. Without them the new Elf values do nothing.
- No dependency changes from 1.4.0.
- Pairs with RF Mechanics 1.9 and Diet Setup 1.6: the Elf traits, diet and songs need all three.

For Vintage Story 1.22.6.

## 1.4.0 - 29 November 2026

- Dwarf trait values: `rf-dwarf-positive` gains `fireDamageFactor` -0.5, `poisonDamageFactor` -0.3 and `crossbowsProficiency` 0.25. `heatDamageFactor` 0.6 and `bowDrawingStrength` -0.3 stay on `rf-dwarf-negative`.
- Dwarf: the Dwarven Craft trait text now says a Dwarf starts as an apprentice smith and miner, holds hot bronze in bare hands and can calm unstable stone with a hammer, and no longer says "not yet in effect".
- Dwarf: the `bowDrawingStrength` -0.3 attribute line now reads "Casts a fishing line poorly" instead of a bow draw percentage.
- Dwarf: three new plain attribute lines, "Fire hurts less", "Poison hurts less" and "Quick hands with a crossbow".
- Gnome: the REE patch `assets/raceframework/patches/racialequalityexpanded/gnome-char.json` now sets MinCollisionBox [0.40, 0], so the first-person camera stays outside blocks at every size (the near plane crossed the block face at a mid look-down pitch and when standing against a wall). Hitbox width at small sizes is wider than the body; height is unchanged.
- No dependency changes from 1.3.0.

For Vintage Story 1.22.6.

## 1.3.0 - 24 November 2026

- Adds the Halfling, a playable race built on Racial Equality Expanded's Hobbit model. It has a small body (size 0.70) and the six Race Framework classes. Hearth-Fed is the positive trait; its effects come from RF Mechanics 1.7 at runtime, so they need it installed. Light Head is the negative: hunger comes sooner and max health is lower.
- Adds the Gnome, a playable race built on Racial Equality Expanded's Gnome model. It has a small body (size 0.65) and the six Race Framework classes. Small Folk is the positive trait; its effects come from RF Mechanics 1.7 at runtime, so they need it installed. Soft Hands is the negative: gnomes have less health, mine slowly and, with Rustbound Magic installed, deal less spell damage.
- Gnome size slider: the character creator's size slider runs on a Gnome-specific range (SizeRange 0.385 to 1.0), so it covers small-body sizes, and the collision box follows the body size chosen on the slider.
- Gnome: adds `gnome-char.locked-values.json.txt`, a sibling patch file with every operation disabled. It ships on purpose (the game loads every file in the patches folder) and changes nothing until an operation is enabled.
- Halfling and Gnome patches carry `dependsOn` `racialequalityexpanded`, like the Frog's, so Racial Equality Expanded stays a soft dependency and nothing changes without it.
- Frog: the safe-fall trait line now reads "Safe falls up to 8 blocks" (the threshold is 8 blocks in total, not 8 more than normal).
- Half-giant and orc walk, sprint and sneak animations play slower to match their larger bodies (vanilla speed ÷ model scale: 2.1 and 1.30 for a Standard-band orc), through PlayerModelLib AnimationsMetaData overrides. Goblins and amphitari keep the human leg pace.
- No dependency changes from 1.2.0.

For Vintage Story 1.22.6.

## 1.2.0 - 24 October 2026

- Adds the Frog (Amphitari), a seventh playable race. It patches Racial Equality Expanded 0.1.6's `amphitari`
  model; every Frog patch carries `dependsOn` `racialequalityexpanded`, so REE stays a soft dependency and nothing
  changes without it. Gnome and hobbit are hidden from character selection (`Enabled` false).
- Frog body, on the goblin/half-giant pattern: ModelSizeFactor and GuiModelScale 0.54, StepHeight 0.6, the six RF
  classes, non-scaling CollisionBox [0.5, 1.25] and eye height 1.05 (EyeHeight, MinEyeHeight, MaxEyeHeight) with
  `SneakEyeHeightMultiplier` 0.76, so the camera never ends up inside a block. A standing Frog does not fit through
  a 1-block gap; Sneak gets it through crouched.
- Frog Wetskin trait (`rf-amphitari-positive`): swim speed +40%, jump height +90% (`jumpHeightMul` 0.9; an ordinary
  jump reaches about 2.5 blocks, vanilla about 1.4 by a model of vanilla jump physics), fall damage -50% with safe
  fall height +8 blocks (both confirmed vanilla 1.22 stat keys), drowning damage -70%, Hydrate or Diedrate land
  thirst rate x1.5 (trait `HoD:ThirstRateMul` 0.5, the exact attribute key HoD 2.5.5 reads), the dwarf darkvision
  set.
- Frog Coldblood trait (`rf-amphitari-negative`): walk speed -10%, max health -2.25, warmth -6°C, frost damage
  +80%, the dwarf dark-adaptation-loss set. Hunger rate +20% on `saturationLossFactor`, like the other five races,
  so Diet Setup's demand model sees it. Stomach size -25% (`maxSaturationFactor` -0.25), 1125 against a Human's
  1500 and near the goblin's 1050 for a slightly larger body: a full stomach lasts about 0.34 days (goblin 0.33,
  Human 0.54), matching the description's "modest meal". Captions read "+20% hunger rate" and "-25% stomach size".
- New `charattribute-*` lines only for Frog values with no existing entry; the shared dwarf darkvision lines cover
  the dv-* reuse.
- Dwarf Heavy-Boned trait: healing -20% removed.
- Dwarf Mountain-Born trait: thick skull: head and neck damage -15% (Combat Overhaul stats; no effect without it).
- No dependency changes from 1.1.3.

For Vintage Story 1.22.6.

## 1.1.3 - 16 October 2026

- Goblin Scrounger trait: +30% backward speed (`backwardSpeed` 0.30). Vanilla has no backward penalty, so a goblin
  backpedals faster than it walks forward; pairs with the RF Mechanics 1.4 goblin cave stealth, where backing away
  from a creature in the dark is the intended retreat.
- Its caption appears on the character-selection screen ("+30% backward speed").
- Goblin Scrounger trait: animal detection range -20% instead of -85% (`animalSeekingRange` -0.20). RF Mechanics 1.4
  handles drifters, shivers, bells and bowtorn itself and ignores this trait for them, so it now only affects bears,
  hyenas and wolves; at -85% a wolf saw a goblin at 15% of its normal range in daylight.
- No other trait, value, class, model or dependency changes from 1.1.2.

For Vintage Story 1.22.6.

## 1.1.2 - 13 October 2026

- Each race's traits have names on the character-selection screen instead of "Positive Trait" and "Negative Trait":
  Dwarf Mountain-Born and Heavy-Boned, Elf Sylvan Grace and Slight Frame, Orc Night Hunter and Sun-Dazzled, Goblin
  Scrounger and Scrawny, Half-Giant Giant Blood and Giant's Burden.
- The Human trait shows as "Adaptable: no racial bonuses or drawbacks" instead of a raw text key.
- Dwarven Craft is shown in grey as not yet in effect. It has never had an effect.
- Nine trait effects that were missing from the screen are now listed: Dwarf darkvision brightness, stomach size and
  dark-adaptation ramp; Orc stomach size and ranged accuracy; Goblin wild crop yield, forage yield and sneak speed.
- Text only: no trait, value, class, model or dependency changes from 1.1.1.

For Vintage Story 1.22.6.

## 1.1.1 - 7 October 2026

- Each race's description on the character-selection screen now says how its body handles food: how much it holds
  and how soon it gets hungry.
- The Half-Giant description no longer calls its values a test build.
- No trait, class, model, balance or dependency changes from 1.1.0.

For Vintage Story 1.22.6.

## 1.1.0 - 4 October 2026

- Adds the Half-Giant, a sixth playable race: the Racial Equality Human at 2.1× size, cloned by JSON patch so no
  Racial Equality files are copied.
- Half-Giant traits: +100% melee damage, +30 max health, +25% walk and sprint speed, +7 °C warmth and +50% animal
  detection. Frost, heat, starvation, drowning and fire damage ×3; fall damage ×6.3. Model step height 2.1.
- Half-Giant hunger rate ×5.31 and stomach +630%: it eats like five Humans, and a full meal lasts about 1.4× a
  Human's.
- Orc: +40% hunger rate, stomach unchanged (+150%). A full stomach lasts about 1.8× a Human's, down from 2.5×.
- Elf: −47.5% hunger rate, stomach unchanged (−30%). A full stomach lasts about 1.33× a Human's, up from 0.7×.
- Removes the dwarf subraces; no race has subraces. Dwarves choose the six vanilla classes: commoner, hunter,
  malefactor, clockmaker, blackguard and tailor.

Known limitations:

- Existing worlds with Mountain or Hill Dwarf characters need RF Mechanics 1.2.0, which resets the retired class to
  `commoner` at login. Without it, Player Model Library's trait application raises an `ArgumentException` for the
  missing class when those characters load.
- The Half-Giant's stepping, wading and camera need RF Mechanics 1.2.0. RF Mechanics 1.1.2 does not recognise the
  Half-Giant and overrides its step height to 1.0.
- After a race change, the new stomach size applies once the world is reloaded.
- Racial diets in Diet Setup stay opt-in and need explicit bindings.

For Vintage Story 1.22.6. Half-Giant multiplayer testing remains limited.

## 1.0.0 - initial baseline, 7 September 2026

- Race traits and class choices for humans, dwarves, elves, orcs and goblins.
- Uses separately installed Player Model Library 1.23.8 and Racial Equality 0.1.28.
- RF Mechanics and Diet Setup remain optional; race diets require explicit bindings.
- Includes original-work MIT licensing, third-party notices and source/build identity.

Prepared for client/server deployment before the first ModDB release. Live gameplay and existing-world installation/removal acceptance remain unverified.

## 0.0.2-rc.1 ? candidate, unpublished

- Snapshot of current development for gameplay acceptance; not an approved stable release.
- Include MIT licensing for original work, credits and applicable third-party notices in packages.
- Add safe build/package commands, full source identity and immutable Release ZIPs.
- Document AI-assisted development, existing-save limitations and the development/stable release workflow.
