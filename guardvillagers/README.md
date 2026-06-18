# Guard Villagers Loot Table System

## Overview
This is a comprehensive loot table system for spawning guard villagers with location-based armor customization, weapons, food, and arrows.

## Project Goal
Create guard villagers that spawn with:
- **Full armor sets** based on location and randomization
- **Three armor categories**: Adventurer, Guard, and Special
- **Location-specific spawning rules**:
  - Villages: 60% Adventurer, 30% Guard, 10% Special
  - Fortified areas: 60% Guard, 30% Adventurer, 10% Special
  - End biomes: 40% Special, 35% Adventurer, 25% Guard
  - Warships: 70% Guard, 30% Special
- **Additional equipment**: Weapons (swords/axes/bows/crossbows), food, and arrows

## File Structure

### Main Entry Point
- `entities/guard.json` - Main entity loot table (references guard_armor.json)

### Armor Distribution
- `entities/guard_armor.json` - Location-based armor selection with 4 biome pools + weapons/food/arrows

### Armor Categories
- `entities/armor_sets/adventurer.json` - References 10 adventurer armor variants
- `entities/armor_sets/guards.json` - References 11 guard armor variants
- `entities/armor_sets/special.json` - References 10 special armor variants (equally weighted)

### Individual Armor Sets (32 files)
Each file contains a complete 4-piece armor set (helmet, chestplate, leggings, boots):

**Adventurer Armors:**
- adventurer_thief.json
- adventurer_warrior.json
- adventurer_wandering_wizard.json
- adventurer_wandering_magician.json
- adventurer_wooden.json
- adventurer_leather.json
- adventurer_wind_worshipper.json
- adventurer_fog_guard.json
- adventurer_evening_ghost.json
- adventurer_ronin.json

**Guard Armors:**
- guards_eclipse_soldier.json
- guards_golden_horns.json
- guards_chess_board.json
- guards_dark_cover.json
- guards_spark_of_dawn.json
- guards_redeemer.json
- guards_gilded_hunt.json
- guards_crucible_knight.json
- guards_dead_gladiator.json
- guards_ronin.json
- guards_heavy.json

**Special Armors:**
- special_dragonslayer.json
- special_hero.json
- special_dark_lord.json
- special_sunset_wings.json
- special_golden_execution.json
- special_twinned.json
- special_malenia.json
- special_ornstein.json
- special_lady_maria.json
- special_forgotten_trace.json

### Utility Loot Tables
- `entities/weapons.json` - Weapon selection (swords, axes, tridents, bows, crossbows) using tags
- `entities/food.json` - Food items (bread, cooked meat, apples, etc.) using tags
- `entities/arrows.json` - Arrow variants with randomized counts

## Technical Details

### Features Used
- **Location conditions** (`minecraft:location_check`) for biome-based selection
- **Nested loot tables** for category-based armor selection
- **Slot functions** (`guardvillagers:slot`) for proper equipment placement
- **Tags** for weapons, food, and arrows (not hardcoded items)
- **Weight-based probability** for random armor selection

### Armor Weights

**Adventurer:**
- Thief: 3/31
- Warrior: 6/31
- Wandering Wizard: 2/31
- Wandering Magician: 2/31
- Wooden: 6/31
- Leather: 4/31
- Wind Worshipper: 2/31
- Fog Guard: 1/31
- Evening Ghost: 2/31
- Ronin: 1/31

**Guard:**
- Eclipse Soldier: 8/35
- Golden Horns: 2/35
- Chess Board: 4/35
- Dark Cover: 3/35
- Spark of Dawn: 1/35
- Redeemer: 2/35
- Gilded Hunt: 3/35
- Crucible Knight: 5/35
- Dead Gladiator: 2/35
- Ronin: 2/35
- Heavy: 6/35

**Special:**
- All equally weighted: 1/10 each

## Known Issues / Testing Status

⚠️ **Current Status:** Guards spawn without equipment

### What's Been Tested
- JSON syntax validation (appears correct)
- Location conditions set up for multiple biome types
- Nested loot table references
- Slot functions for equipment placement

### Potential Issues
- The loot table may not be properly assigned to the guard entity in the mod
- Custom slot function (`guardvillagers:slot`) may require specific mod support
- Possible namespace/path resolution issues

## How to Test
1. Place this folder in your datapack's `/data/` directory
2. Spawn a guard villager in a village
3. Check if it equips with armor, weapons, food, and arrows

## Mod Requirements
- Custom loot table type: `guardvillagers:slot`
- Custom function: `guardvillagers:slot` (for slot assignment)
- Support for nested loot tables and location conditions

## Support
If guards spawn without equipment, please verify:
1. The mod correctly registers the `guardvillagers:slot` loot table type
2. The guard entity is calling the `guardvillagers:entities/guard` loot table
3. All JSON files are valid and properly formatted
4. The mod supports the custom slot function for equipment placement
