# Changelog

## v2.2 — Traversal Currents & Windroot Secrets

- Added a Windstep-powered updraft in the Forest region to reach a new elevated route.
- Added a Windroot Seal breakable wall that requires Windstep; breaking it activates a platform and reveals a one-time cache worth 65 crystals.
- Extended the Tide Breath water volume into a deeper channel and added a current that pushes the player upward and toward the Star Vein route.
- Reused existing persistent broken-object and chest records; no save reset or new save key is required.


## v2.1 — Ability-Gated Branch Routes

- Added four optional ability seals in the ruins, forest, fortress, and tide regions.
- Added Starblade-, Windstep-, and Tide Breath-gated branch routes with platforms that only become solid after opening their seal.
- Added four one-time Star Vein caches worth 40–60 crystals; route unlocks and cache claims persist.
- Added migration-safe save fields for opened ability gates and claimed branch caches; the existing local save key remains unchanged.


## v2.0 — Hidden Trial & Star-Sight Exploration

- Fixed the v1.9 water-zone drawing helper syntax issue identified by GitHub Actions.
- Added a hidden Star Vein Trial chamber in the Forest region, gated by the Starblade ability.
- Added a dedicated guardian encounter, trial checkpoint, saved trial progress, and a first-clear reward.
- Added the permanent Star Sight ability; it reveals three collectible Star Vein caches in the ruins, fortress, and tide regions.
- Preserved the original local save key and initializes all new progression fields without resetting existing saves.


## v1.9 — Dynamic Exploration & Tidal Swimming

- Added moving lift platforms to the fortress and Star Tide Archipelago, with player carry and collision support.
- Added a persistent ancient switch and sealed gate in the ruins; activating the switch opens a new route.
- Added a submerged exploration zone with buoyancy-based swimming and the permanently saved Tide Breath ability.
- Preserved the existing local save key and safely initializes the new progression fields for older saves.


## v1.8 — Expanded Exploration & Combat AI

- Added five new traversable side-route rooms and elevated platform routes across all regions.
- Added extra Star Crystal pickups and persistent regional exploration records.
- Added hunter enemies that pursue and lunge, guard enemies that block frontal attacks, and skirmishers that evade active attacks.
- Added boss-arena environmental hazards with visible warnings and region-specific patterns.
- Added four new multi-stage side quest lines and generalized regional quest progress.
- Kept the existing v1.6 local save key so current browser progress is retained; JSON exports now identify as v1.8.

## v1.7 — Browser Experience & Offline Cache

- Added a web app manifest and browser installation prompt where supported.
- Added a versioned service worker cache for offline reopening after the first successful visit.
- Added online/offline runtime status.
- Added fullscreen toggle for desktop and mobile browsers.
- Kept the existing v1.6 save keys to preserve current progress.

## v1.6 — Browser Release Preparation

- Added gamepad input support.
- Added configurable keyboard and mouse bindings.
- Added audio, visual-effects, screen-shake, and subtitle preferences.
- Added JSON save export and import.

## v1.5 — Weapon Progression

- Added weapon proficiency and weapon upgrades.
- Added the Polearm and Starfall Staff weapon styles.
- Added quick weapon switching and chained-attack bonus.

## v1.4 — Weapon Styles

- Added Star-Pattern Katana, Heavy Blade, and Twin Blades.
- Added weapon-specific techniques and a training area.

## v1.3 — Star Tide Archipelago

- Added the fifth region, Star Tide Archipelago.
- Added new enemies, multi-stage NPC quests, an optional hidden boss, equipment, and accessories.

## v1.2 — Presentation Improvements

- Improved hero and boss animation states.
- Added regional ambient effects and story introduction sequences.

## v1.1 — Boss Battle Improvements

- Added boss phases and dedicated attack patterns.
- Added Star Arc and combat sound effects.

## v1.0 — First Major Release

- Added the four-region main story, guardian boss encounters, skill trees, and ending.
- Added post-clear exploration.

## v0.x — Exploration Foundations

- Added the Star Lantern Village hub, NPCs, quests, shops, world map, room discovery, hidden rooms, checkpoints, and save progression.
- Added the core movement, combat, enemy, boss, and ability systems.
