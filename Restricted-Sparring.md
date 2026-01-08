![Restricted Sparring Header](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/f1ec30d5-b3d3-4bd8-94ec-323fa4e488b7)

# Introduction
<img alt="Demo of Master Dojo and Restricted Sparring" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/809a41b2-f177-4b9c-a86e-283e143e8d31" width=480 height=320>

This branch allows developers to add [Restricted Sparring](https://bulbapedia.bulbagarden.net/wiki/Restricted_Sparring) to their `pokeemerald` decompilation projects.

Restricted Sparring is a battle facility challenge introduced in [The Isle of Armor](https://bulbapedia.bulbagarden.net/wiki/The_Isle_of_Armor) that takes place in the Master Dojo's Battle Court. The goal is for challengers to win five consecutive battles using a team of three Pokémon of a common type.

This is not a 1:1 recreation of Restricted Sparring. The goal was able re-imagine Restricted Sparring as a [Battle Facility](https://bulbapedia.bulbagarden.net/wiki/Battle_facility) in pokeemerald, adhering to the common conventions of `pokeemerald` while retaining the original spirit of the battle mode. The feature is set up in a way that the developer could replace the Battle Arena in the Battle Frontier with the Master Dojo.

# Features 
## Monotype Check
<img alt="Gif of the player attempting to enter Restricted Sparring without having a party that matches the selected type" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/9daaac31-1857-4962-b47b-d8348c1ab7c2" width=480 height=320>

The player's party is checked to see if it matches the selected type.

## Type Records
<img alt="Gif of player scrolling through list of types, showing the number of wins for each type" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/0d740d30-e51e-480e-8bf5-e3a7c9761cca" width=480 height=320>

For each type and level mode, the game will remember the player's streak. Optionally, the game can remember [what Pokémon were used by the player](https://github.com/PokemonSanFran/pokeemerald/wiki/Restricted-Sparring#record-used-mons).

## Limited Heals
<img alt="Gif of player healing their Pokemon between battles" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/5c1729e5-1152-459c-93b7-35a7ca171f1f" width=480 height=320>

Over the course a challenge, players can only heal a limited number of times.

## BP Calculation
<img alt="Gif of the player getting BP after finishing a challenge" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/4c38c54f-8ae7-4f3f-96de-f3d12c5e9829" width=480 height=320>

At the end of the challenge, players will receive Battle Points based on length of their streak.

## Item / Sketch Restoration
<img alt="Gif of Alakazam using Trick, losing its item, and then getting it back after the battle" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/f6a8df84-e54a-4d4b-be5f-af0c8d04b470" width=480 height=320>

After battle, items are restored, unless they are consumable items like Berries.

## Max Difficulty
<img alt="Gif of the player running into a legendary during their first fight in the facility" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/014519b4-8f96-4958-87db-d291f20a1b27" width=480 height=320>

Restricted Sparring battles begin in the highest difficulty of Frontier Trainers, as opposed to building over the course of a streak.

## Frontier Features
### Record / Rest / Level
<img alt="Gif of the player recording their last battle and then taking a rest" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/2ada5d01-ce34-45c1-b0d0-d37afce46ddb" width=480 height=320>

Features from `pokeemerald`'s Battle Facilities return:

- Record: Use the Battle Recorder to save the player's last battle.
- Rest: Player can save and turn off the game in the middle of a challenge. Booting up the game returns to the challenge.
- Level Mode: 
    - Level 50: All opposing Pokémon are Level 50. The player can use Pokémon that are less than level 51.
    - Open Level: All opposing Pokémon match the level of the player's highest level Pokémon, but is no less than 60.

### Symbols
<img alt="Gif of the player getting the Gold Guts symbol" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/4c38c54f-8ae7-4f3f-96de-f3d12c5e9829" width=480 height=320>

After winning 50% of the types in a Level Mode, the player recieves the Silver Guts Symbol. After winning 100% of the types in a Level mode, the player recieves the Gold Guts Symbol.

## Optional

### Maps / Scripts
<img alt="Gif showing the maps for the BattleRoom and BattleLobby in Porymap" src="https://i.imgur.com/4PxbDgy.gif" width=480 height=320>

This branch comes with the scripts required for the entire facility to work. Optionally, the developer can pull the `restricted_sparring_maps` branch, which features the Lobby and Battle Room (copied from the Battle Arena). `.pory` files are also included for developers that utilize [poryscript](https://github.com/huderlem/poryscript/).

### Record Used Mons
<img alt="Screenshot showing the player with their cursor on the Normal type, and a window showing the Pokémon used to achieve the highest streak." src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/93883d26-e874-4aba-b360-c4997851c388" width=480 height=320>

Developers can enable the ability to save the Pokémon used to set a type's streak, which will appear when the player is choosing a type.

# Changes from Sword / Shield

## Save Requirement

Players will need to save when starting a challenge. Resetting the game in the middle of a challenge will render a challenge invalid - the player will not recieve any rewards, and their streak will reset to zero.

## Battle Points

Players will recieve Battle Points at the end of the challenge, not after every match.

## Level Scaling

There is no level scaling for opposing Trainers.

## Dynamax

Players cannot Dynamax.

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

If you would like the version of this branch that comes with maps, replace `restricted_sparring` with `restricted_sparring_maps` in all following instructions.

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf-emerald https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's `pokeemerald` branch as a remote repo.
git pull psf-emerald restricted_sparring # This pulls in the restricted_sparring feature branch
```

## Manual merge
If your project is:
* Too far behind `pokeemerald`
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/restricted_sparring/) as a guide. You will need to manually edit or create each of these files in your project to properly recreate the feature.

# Warnings
## Required Flags and Variables
Restricted Sparring requires two variables and one flag in order to function properly. These are set to `0` by default, and must be defined in `include/config.h`. **If these are not defined, the feature will not work.**
## Saveblock2 space
Restricted Sparring consumes 36 bytes of space in `gSaveblock2`, used for storing the number of wins for each types and each level mode.

If the developer enables `RESTRICTED_SPARRING_MONS`, Restricted Sparring consumes 684 bytes of space, storing the species and personality for the 3 Pokémon for each type and level mode. **`gSaveblock2` does not have 684 bytes of free space, so developers will need to free up more space before compiling.**

### Saving Space
A developer could save space by doing any of the following:

|Remove | Impact | % Saved | % Saved w/ `RESTRICTED_SPARRING_MONS`|
|---|---|---|---|
| Level Mode | Players can only enter the facility with the mon level defined by the developer. | 50 | 50 |
| Personality | Saved mons will only show a species but not the right form | n/a | 37 |

```c
struct RestrictedSparringMon
{
    u16 species; // 2 bytes
    u32 personality; // 4 bytes
}__attribute__((packed));

struct RestrictedSparring
{
    struct RestrictedSparringMon sparringMon[FRONTIER_PARTY_SIZE]; // FRONTIER_PARTY_SIZE * 6 = 18 bytes, optional
    u8 winStreak; // 1 byte
}__attribute__((packed));

struct RestrictedSparring restrictedSparring[NUMBER_OF_MON_TYPES][FRONTIER_LVL_MODE_COUNT]; // NUMBER_OF_MON_TYPES * FRONTIER_LVL_MODE_COUNT * 19 = 684 bytes
```
# Usage

## Script Dependency
⚠️ If you pulled the `restricted_sparring` branch, this feature will not work out of the box. ⚠️

* [`data/scripts/restricted_sparring.inc`](https://github.com/PokemonSanFran/pokeemerald/blob/restricted_sparring_maps/data/scripts/restricted_sparring.inc) has all of the scripts for Restricted Sparring to work, but all of the calls to map specific scripts have been commented out. You will need to manually re-enable them.
* [`data/maps/MasterDojo_Lobby/scripts.inc`](https://github.com/PokemonSanFran/pokeemerald/tree/restricted_sparring_maps/data/maps/MasterDojo_Lobby) has the mapscripts that are required to go in the entrance or lobby of your intended Battle Facility.
    * To start a Restricted Sparring challenge, run the script `RestrictedSparring_Entrance_EventScript_AskEnterChallenge`.
    * To check the Restricted Sparring records, run the script `RestrictedSparring_Entrance_EventScript_ShowResults`.
    * To read the Restricted Sparring rules, run the script `RestrictedSparring_EventScript_RulesBoard`.
*  [`data/maps/MasterDojo_BattleRoom/scripts.inc`](https://github.com/PokemonSanFran/pokeemerald/tree/restricted_sparring_maps/data/maps/MasterDojo_BattleRoom) has the mapscripts that are required to go in the arena of Battle Room of your intended Battle Facility.

All aforementioned directories contain `.pory` files are also included for developers that utilize [poryscript](https://github.com/huderlem/poryscript/).

## Lobby Pre Challenge

### Monotype Check
To start a challenge, the player talks to the attendant (`RestrictedSparring_Entrance_EventScript_AskEnterChallenge`) , chooses a level mode, and a type. If [`Sparring_CheckIfPartyMonMatchesType`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L355) does not detect that player has three Pokémon that matches the chosen type and level, the challenge registration is refused.

### Type Records
In the type menu, when the player's cursor is selecting a type that the player has previous won for the selected Level Mode, the longest streak for that type is shown by [`FillRestrictedSparringWinWindow`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L470). When enabled in [`include/config.h`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/include/config.h#L64), when the cursor is hovering over a type that the player has won, the Pokémon used are displayed by [`FillRestrictedSparringTypeMons`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L489).

## Battle Room

### Max Difficulty
[`GetRandomScaledFrontierTrainerId`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/battle_tower.c#L1105) looks at the number of consectutive challenges the player has won in that Battle Facility, and sets table that Pokémon are pulled from based on the progress - the greater the number, the more powerful the Pokémon are, up to 7. [`Sparring_SetChallengeNumToMax`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L406) bypasses this, always skipping to the hardest possible difficulty, mimicking the difficulty of the battles from Sword and Shield.

Developers can disable this by either removing the line where `Sparring_SetChallengeNumToMax` is called, or having that function always return `challegeNum`, and battles will resume the same difficulty curve found in `pokeemerald`.

### Limited Heals
Over the course of a challenge, players can only heal their Pokémon [`SPARRING_MAX_NUM_RESTORE`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/include/constants/restricted_sparring.h#L28) number of times. This is set to 2 by default, but can be changed by the developer.

### Type Win / Max Streak
When the player achieves `SPARRING_MIN_STREAK`, they are registered as having a win for that type and Level Mode. Players can keep going until they win `SPARRING_MAX_STREAK` times in a row, which will automatically end the battle. [By default, these are 5, and 255 respectively](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/include/constants/restricted_sparring.h#L39), but can be changed by the developer.

#### `SPARRING_MAX_STREAK`
Increasing this value past 255 requires the developer to also change the [`winStreak`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/include/global.h#L381) on the SaveBlock, or record will overflow to 0 after win 255.

#### Disable Stop
Developers can comment out [`RestrictedSparring_BattleCourt_EventScript_StopChallenge`](https://github.com/PokemonSanFran/pokeemerald/blob/fea8afc1f1f28faabbc4ea799be8ccce318fb5b4/data/scripts/restricted_sparring.inc#L480) from being called, which will allow players to continue the challenge until they retire or lose a battle. Battles over `SPARRING_MAX_STREAK` will not be counted towards a streak or rewards.

### Item / Sketch Restoration
After every battle, [`RestoreNonConsumableHeldItems`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L271) will restore the player's Pokémon's held item, unless the item belongs in `POCKET_BERRIES`. At the end of the challenge, all items are restored. To allow berries to be restored, develoeprs can disable the check for [`IsItemConsumable`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L259), or always return `FALSE`.

After every battle, if Sketch was used, [`ResetSketchedMoves`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L288) will revert the new move to Sketch and retore its PP. Disabling this will allow Sketch to retain the sketched move until the player ends the challenge and returns to the Lobby.

## Lobby Post Challenge

### Battle Points

[`CalculateBattlePoints`](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/src/restricted_sparring.c#L320) works as follows:

For every battle that the player wins, they recieve `SPARRING_BP_BASE` points.
For every battle won that is a multiple of `SPARRING_BP_BONUS_MATCH`, the player will instead recieve `SPARRING_BP_STREAK_BONUS`.
If the player achieves a streak of `SPARRING_BP_BONUS_MATCH` for that type and Level Mode for the first time, the player additionally recieves `SPARRING_BP_TYPE_WIN_BONUS`.

[Default values](https://github.com/PokemonSanFran/pokeemerald/blob/45da23c622990ecbe8d08c2b227eaf2edae68933/include/constants/restricted_sparring.h#L30) are as follows, but can be changed by the developer.

|Name | Value|
|---|---|
|`SPARRING_BP_BASE`|3|
|`SPARRING_BP_BONUS_MATCH`|`SPARRING_MIN_STREAK` (5)|
|`SPARRING_BP_STREAK_BONUS`|20|
|`SPARRING_BP_TYPE_WIN_BONUS`|30|

# Known Issues
<img alt="Screenshot showing the player with their cursor on the Normal type, and a window showing the Pokémon used to achieve the highest streak." src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/c1151b43-94a7-4648-81cd-26c4dc6a8d06" width=480 height=320>

There are not enough unused palettes in the overworld to support three unique mon icons. Using a [dynamic overworld palette management system](https://github.com/pret/pokeemerald/wiki/Feature-Branches/#dynamic-ow-pals) will resolve this issue.


# Unfinished Functionality
I will happily accept a pull request to add missing functionality. Please reach out if you'd like to collaborate! I am `pkmnsnfrn` on Discord.
## Mastered Types Crown
Generation 8 shows a crown icon next to the name of type in the list of Types that have been mastered. This has been started in `ShowRestrictedSparringMarkWindow`, but has not been finished.

# Support
## Frequently Asked Questions (FAQ)
n/a

## Other Questions
If you have read all of the documentation here and still have questions, please [ask a good question](https://www.freecodecamp.org/news/how-to-ask-good-questions-as-a-developer-9f71ff809b63/) in the [`pokeemerald` channel of the pret Discord server](https://discord.gg/yG8zpMVr8x). You can tag `pkmnsnfrn` and we will try to help if we can.

# Donations
If you got some use out of this feature, please consider donating. 
We are currently not taking any donations, so please donate to some of our favorite charities.

* [Centre for Effective Altruism USA Inc.](https://www.charitynavigator.org/ein/471988398)
* [Doctors Without Borders, USA](https://www.charitynavigator.org/ein/133433452)
* [The Climate Reality Project](https://www.charitynavigator.org/ein/870745629)
* [First Nations Development Institute](https://www.charitynavigator.org/ein/541254491)

# Contributors 
## [EightVelociraptors](https://www.twitch.tv/EightVelociraptors)
* Tested the feature from a player perspective

## [Joggel](https://www.pokecommunity.com/threads/pok%C3%A9mon-parallel-emerald-v1-2.525245/)
* Playtested and found bugs

## [`pokeemerald-expansion`](https://github.com/rh-hideout/pokeemerald-expansion)
* The wording around flags and vars that need to be defined was taken from expansion.

## [Pawkkie](https://www.twitch.tv/pawkkie)
* Tested and reviewed documentation

## [Jaizu](https://linktr.ee/Jaizu)
* Found a typo
* Found a OOB bug

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
n/a

## [1.0.2] - 2025-1-8
### Fixed
* OOB issue with saved pokemon data between type and level`. ([Jaizu](https://linktr.ee/Jaizu)) · ([de708def0))](https://github.com/PokemonSanFran/pokeemerald/commit/de708def038f638effff4a6198f8eda1c16db89c)) 

## [1.0.1] - 2025-12-27
### Fixed
* Fixed typo in `include/config.h`. ([Jaizu](https://linktr.ee/Jaizu)) · ([2a4a539))](https://github.com/PokemonSanFran/pokeemerald/commit/2a4a539e4b886403831b66f144ac26939c1d55ee)) 
