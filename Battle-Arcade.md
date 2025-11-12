# WARNING: this branch isn't ready for public usage, use at your own risk. there are optimizations I want to make before I release.

![Battle Arcade Header](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/47e08072-3d73-4efc-9a15-5f401031018f)

# Introduction
<img alt="Demo of Battle Arcade's game board" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/4b718bb8-497c-49e2-a96e-c46fbb10be52" width=480 height=320>

This branch allows developers to add the [Battle Arcade](https://bulbapedia.bulbagarden.net/wiki/Battle_Arcade) to their `pokeemerald` decompilation projects.

The Battle Arcade is a battle facility challenge introduced in [Pokémon Platinum](https://bulbapedia.bulbagarden.net/wiki/Pokemon_Platinum) that takes place in the Battle Frontier. The goal is for challengers to win seven consecutive battles while getting randomly assigned effects to their or the enemy's party.

This is not a 1:1 recreation of the Battle Arcade. The goal was able re-imagine the Battle Arcade as a [Battle Facility](https://bulbapedia.bulbagarden.net/wiki/Battle_facility) in `pokeemerald`, adhering to the common conventions of `pokeemerald` while retaining the original spirit of the battle mode. 

[Battle Arcade Documentation](https://github.com/PokemonSanFran/pokeemerald/wiki/arcade_documentation)

# Features 
## Duplicate Items Allowed
<img alt="Gif of the player entering the Battle Arcade while violating Item Clause" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/82946199-4502-4e5b-aabe-66a77f99ff56" width=480 height=320>

The Battle Facilities in `pokeemerald` typically enforce [Item Clause](https://bulbapedia.bulbagarden.net/wiki/Rule_variants#Rules), but this restriction is removed when registering for the Battle Arcade. Players will receive their items back at the end of the challenge. 

## Game Board

### User Interface
<img alt="Gif of the player playing the Game Board" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/d8979990-f376-4134-b5e5-66b4e5560f0d)" width=480 height=320>

The Game Board returns, with all of the same functionality from Generation 4. 

### Events 
<img alt="Gif of the player landing on an event and a battle beginning" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/58ef170e-40cc-46e8-a81a-941ffb23f725" width=480 height=320>

Most[\*](https://github.com/PokemonSanFran/pokeemerald/wiki/Battle-Arcade#fog--trick-room) of the events from Generation 4 return, and function exactly as they did in Generation 4. Events last for the same duration as they do in Generation 4 (one battle or one challenge). 

### Snow Overworld
<img alt="Gif of the hail event triggering" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/0f009502-a638-4985-8cbc-294b28cb03b1" width=480 height=320>

The Hail effect from the Game Board works by setting the Snow overworld effect. This effect is broken in vanilla `pokeemerald`, but [a fix](https://github.com/pret/pokeemerald/wiki/Fix-Snow-Weather) has been implemented.

### Minimally Invasive
Most of the functions used for the Battle Arcade minimally interact with the existing scripts for the Battle Frontier, in order to reduce conflicts and help developers more easily integrate the branch in their code base. It is possible for a developer to replace an existing facility with the Battle Arcade, as opposed to a standalone facility as it is now.

## Symbols
<img alt="Gif of the player getting the Silver Print" src="https://github.com/PokemonSanFran/pokeemerald/assets/77138753/317c997c-2e5b-4b7b-b6fd-50d483f45e94" width=480 height=320>

* After winning `ARCADE_SILVER_BATTLE_NUMBER` (default 21) battles in a row, the player receives `FLAG_ARCADE_SILVER_PRINT`. 
* After winning `ARCADE_GOLD_BATTLE_NUMBER` (default 49) battles in a row, the player receives `FLAG_ARCADE_GOLD_PRINT`.
* For each of the aforementioned milestones, the ~~Pike Queen~~ Arcade Star Dahlia will challenge the player.

## Optional

### Maps / Scripts
<img alt="Gif showing the maps for the BattleRoom and BattleLobby in Porymap" src="https://i.imgur.com/S0oiHHf.gif" width=480 height=320>

This branch comes with the scripts required for the entire facility to work. Optionally, the developer can pull the `battle_arcade_maps` branch, which features the Lobby and Battle Room (copied from the Battle Pike). `.pory` files are also included for developers that utilize [poryscript](https://github.com/huderlem/poryscript/).

### Fog / Trick Room

The Battle Arcade has two events for creating a Fog event and starting the battle with Trick Room. These do not exist in `pokeemerald` and therefore are disabled from ever being generated. 

If the developer is using `pokeemerald-expansion`, these will be automatically enabled. Developers using a custom implementation of Trick Room or Fog can manually enable these by removing the checks for `RHH_EXPANSION`.

# Changes from Generation 4

## Level Scaling
There is no level scaling. 
* In the Level 50 mode, all enemies are Level 50.
* In the Open Level mode, enemies will either be the same as the player's highest level Pokémon in their party OR Level 60, whichever is higher.

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

If you would like the version of this branch that comes with maps, replace `battle_arcade` with `battle_arcade_maps` in all following instructions.

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf-emerald https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's `pokeemerald` branch as a remote repo.
git pull psf-emerald battle_arcade # This pulls in the battle_arcade feature branch
```

## Manual merge
If your project is:
* Too far behind `pokeemerald`
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/battle_arcade/) as a guide. You will need to manually edit or create each of these files in your project to properly recreate the feature.

# Warnings
## Saveblock2 space
The Battle Arcade consumes 2 variables, 2 flags, and 34 bytes of space on `gSaveblock2`.
* Two variables for storing the item / berry that is given to the player or enemy for the "Give Item / Berry" event. This is generated at the beginning of a challenge and remains the same for the entirety of the challenge.
* Two flags to indicate that the player has achieved the Silver and Gold Prints.
* `CursorData` stores the speed at which the cursor moves, the position of the cursor at the end of the last game, and the mode of the cursor. These are generated at the end of every game and need to persist until the beginning of the next game. They are reset at the beginning of a challenge.

```c
struct CursorData
{
	u8 speed:3; // 3 bits
	u8 position:5; // 5 bits
	bool8 isRandom; // 1 bit
}__attribute__((packed));
// 2 bytes total

struct CursorData gameCursor; // 2 bytes (have to round up)
// FRONTIER_MODE_COUNT is 4
// FRONTIER_LVL_MODE_COUNT is 2
// u16 is 8 bytes
// FRONTIER_MODE_COUNT * FRONTIER_LVL_MODE_COUNT * u16 = 16 bytes
u16 arcadeWinStreaks[FRONTIER_MODE_COUNT][FRONTIER_LVL_MODE_COUNT]; // 16 bytes
u16 arcadeRecordWinStreaks[FRONTIER_MODE_COUNT][FRONTIER_LVL_MODE_COUNT]; // 16 bytes

// 34 bytes total
```

# Usage
## Script Dependency
If you pulled the `battle_arcade` branch, this feature will not work out of the box.

* [`data/scripts/battle_arcade_battle.inc`](https://github.com/PokemonSanFran/pokeemerald/blob/battle_arcade/data/scripts/battle_arcade_battle.inc) and [`data/scripts/battle_arcade_registration.inc`](https://github.com/PokemonSanFran/pokeemerald/blob/battle_arcade/data/scripts/battle_arcade_registration.inc) have all of the functions for the Battle Arcade to work, but all of the calls to map specific scripts have been commented out. You will need to manually re-enable them.
    * To start a Battle Arcade challenge, run the script `BattleArcade_Registration_EventScript_Attendant`.
    * To check the Battle Arcade records, run the script `BattleArcade_Registration_EventScript_AskModeResultsBoard`.
* [`data/maps/BattleArcade_BattleRoom/scripts.inc`](https://github.com/PokemonSanFran/pokeemerald/blob/battle_arcade/data/maps/BattleArcade_BattleRoom/scripts.inc) has the mapscripts that are required to go in the arena of the Battle Room of the Battle Arcade.

All aforementioned directories contain `.pory` files are also included for developers that utilize [poryscript](https://github.com/huderlem/poryscript/).

# Unfinished Functionality
I will happily accept a pull request to add missing functionality. Please reach out if you'd like to collaborate! I am `pkmnsnfrn` on Discord.

## Link Multi Battles
Generation 4 allows players to participate in the Battle Arcade with another human on a separate Nintendo DS system. The branch currently contains all of the text required for Link Multis, and some of the required registration scripts.

## Overworld Effects
The original Battle Arcade plays an overworld animation for the impacted participant during an event, and shows that effect on a monitor. 

## CRT Scanlines
The Game Board has an effect where scanlines appear, as if the board was being viewed on a CRT display.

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
## [Magpie](https://www.youtube.com/channel/UC870lm1bflmFQ22O2dahO1A)
* Discovered Performance Points

## [Joggel](https://www.pokecommunity.com/threads/pok%C3%A9mon-parallel-emerald-v1-2.525245/) | [PCG](https://github.com/PCG06) | [Aereon](https://github.com/aereon767455) | [The Chef](https://www.roblox.com/users/7867058229/profile)
* Playtested and found bugs

## [Kurausukun](https://github.com/Kurausukun)
* Translated and interpreted how Platinum's Battle Arcade worked

## [mystic magnetism](https://reliccastle.com/members/19612/)
* Created all sprites and backgrounds adapted from Platinum

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
n/a

## [1.0.1] - XXXX-XX-XX
### Fixed

# TODO
- verify saveblock and struct sizes to be exact
- take videos for each scenario describe
- PR Trick Room and Pledges refactor to expansion
- Verify that GameResult is using the correct bitfield
* add trick room effect after expansion PR
* remove all debug scripts and files
* triple check all files and diff
* Revert makefile, remove poryscript
* Remove extra lines from .inc file
* push battle_aracde to battle_arcade_maps
* Rip out maps and push to battle_arcade
