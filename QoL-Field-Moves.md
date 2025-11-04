![QoL Field Moves Header](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/5998c9b1-dae5-44f1-983e-57833f474219)

# Introduction
<img alt="Demo of QoL Field Moves Features" src="https://github-production-user-asset-6210df.s3.amazonaws.com/77138753/268829337-823b5832-cfe9-43d3-b463-4d10c15d9244.gif" width=480 height=320>

This branch allows developers to make the use of [Field Moves](https://bulbapedia.bulbagarden.net/wiki/Field_move) more convenient.

This is a combination of the features ["Surfboard instead of HM Surf"](https://www.pokecommunity.com/showpost.php?p=10407444) by Pyredrid, and ["HM Items"](https://www.pokecommunity.com/showpost.php?p=10386496) by NobodySociety.

**Thank you very much** to Archie for their contribution. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/qol-field-moves#contributors)

# Features 

## Relevant Field Moves
This branch provides the following functionality for the following moves: [Cut](https://bulbapedia.bulbagarden.net/wiki/Cut_(move)), [Fly](https://bulbapedia.bulbagarden.net/wiki/Fly_(move)), [Surf](https://bulbapedia.bulbagarden.net/wiki/Surf_(move)), [Strength](https://bulbapedia.bulbagarden.net/wiki/Strength_(move)), [Flash](https://bulbapedia.bulbagarden.net/wiki/Flash_(move)), [Rock Smash](https://bulbapedia.bulbagarden.net/wiki/Rock_Smash_(move)), [Waterfall](https://bulbapedia.bulbagarden.net/wiki/Waterfall_(move)), [Dive](https://bulbapedia.bulbagarden.net/wiki/Dive_(move)), [Teleport](https://bulbapedia.bulbagarden.net/wiki/Teleport_(move)), and [Sweet Scent](https://bulbapedia.bulbagarden.net/wiki/Sweet_Scent_(move)). This branch does not support [Milk Drink](https://bulbapedia.bulbagarden.net/wiki/Milk_Drink_(move)), [Soft-Boiled](https://bulbapedia.bulbagarden.net/wiki/Soft-Boiled_(move)), or [Secret Power](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#known-issues).

## Tools
<img alt="Gif of the player using the Sweet Scent Tool from the bag and a registered Key Item." src="https://github-production-user-asset-6210df.s3.amazonaws.com/77138753/268829331-8ed0c51f-e481-4292-9de3-c6fdbab187d1.gif" width=480 height=320>

Developers can give players items that allow them to use Field Moves without a Pokémon or the required [Gym Badge](https://bulbapedia.bulbagarden.net/wiki/Badge#HM_moves).

## Can Learn
<img alt="Gif of the player using Rock Smash without a Pokémon in the party that knows the move, but rather, a Pokémon that can learn it." src="https://github-production-user-asset-6210df.s3.amazonaws.com/77138753/268829354-04fbfe90-6097-4b3c-8b32-586b2db3f96b.gif" width=480 height=320>

Players can use Field Moves as long as a Pokémon in their party can learn that field move.

## Automatic and Silent Use
<img alt="Gif of the player using Surf automatically." src="https://github-production-user-asset-6210df.s3.amazonaws.com/77138753/268829347-5e73d07d-ed1b-4742-bf1c-643979675c46.gif" width=480 height=320>

Players do not need to interact with overworld objects or metatiles to activate Field Moves - they will automatically execute when relevant. Once a field move has been used, the game will not display a message for each subsequent use until the player leaves a dungeon.

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf-emerald https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf-emerald qol_field_moves # This pulls in the qol_field_moves feature branch
```

## Manual merge
If your project is:
* Too far behind `pokeemerald`
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/qol_field_moves/) as a guide. You will need to manually edit or create each of these files in your project to properly recreate the feature.

# Warnings
* All of the tools are named `FIELDMOVENAME_TOOL`, and do not have a sprite associated with them. Developers should change the [name of the tools](https://github.com/pret/pokeemerald/blob/master/src/data/items.h), and [assign a sprite](https://github.com/pret/pokeemerald/blob/master/src/data/item_icon_table.h) to them based on the theme of their game.
    * [Team Aqua's Asset Repo](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/) has some [icons available](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/tree/main/Cookie%20Softcore).
* One [variable](https://github.com/pret/pokeemerald/blob/master/include/constants/vars.h) and [four flags](https://github.com/pret/pokeemerald/blob/master/include/constants/flags.h) are consumed for this feature.

# Usage
## Tools
Tools can be used from the Bag or as a Registered Key Item. When a player has a Tool, they are able to use the associated Field move without any restrictions.

## Can Learn 
When the player meets all of the requirements when interacting with a field obstacle, the game will allow the player to use the relevant field move.
1. Player meets the specific requirement for that obstacle, such as facing water, or standing in a dark cave.
2. Player has a Pokémon in their party that can learn the field move via one of the following methods
    * its associated Technical Machine or Hidden Machine in `pokeemerald`
    * learns via Level-Up
    * learns via Move Tutor

NOTE: This does **not** show the relevant Field Move in the action list on the Pokémon Party Menu.

## Automatic and Silent Use
If a player has met the requirements for [Tools](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#tools-1) OR [Can Learn](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#can-learn-1), when the player approaches a relevant obstacle, the player will automatically perform them. If the player has used them more than once in a given location, the effect will automatically start without informing the player first.

[Field Move](https://bulbapedia.bulbagarden.net/wiki/Field_move) | [Can Learn](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#can-learn-1) | [Tools](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#tools-1) | [Automatic](https://github.com/PokemonSanFran/pokeemerald/wiki/QoL-Field-Moves#automatic-and-silent-use-1)
-- | -- | -- | --
[Cut](https://bulbapedia.bulbagarden.net/wiki/Cut_(move)) | ![Gif that shows the player using Cut without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/d471eb48-552c-4f94-aa1c-4f1e23d3557b) | ![Gif that shows the player using Cut with the ITEM_CUT_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/81eba762-3659-430e-b4e0-e1e6481a91ce)| ![Gif that shows the player using Cut by just approaching the obstacle](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/93d5f324-9ff7-49a7-aeae-932c79826d24)
[Fly](https://bulbapedia.bulbagarden.net/wiki/Fly_(move)) | n/a | ![Gif that shows the player using Fly with the ITEM_FLY_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/50161a5a-0c61-4a77-a161-0eb09df5465e) | n/a
[Surf](https://bulbapedia.bulbagarden.net/wiki/Surf_(move)) | ![Gif that shows the player using Surf without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/5383347e-2a7a-445e-a992-8e569a95f5b3) | ![Gif that shows the player using Surf with the ITEM_SURF_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/e9563e06-f42d-4167-a72a-41d4eb9660c7) | ![Gif that shows the player using Surf by just approaching the obstacle](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/a6d84ac6-ec8f-43b4-9810-d615a6d65ca6)
[Strength](https://bulbapedia.bulbagarden.net/wiki/Strength_(move)) | ![Gif that shows the player using Strength without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/fe709b0d-7bbe-44c4-8683-e750d3c6f2d5) | ![Gif that shows the player using Strength with the ITEM_STRENGTH_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/4cd704ec-8304-4158-953c-4b81034ab5bb) | ![Gif that shows the player using Strength by just approaching the obstacle](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/dc4e9031-4ec2-4ba2-84d8-c0d612957252)
[Flash](https://bulbapedia.bulbagarden.net/wiki/Flash_(move)) | ![Gif that shows the player using Flash without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/d5884107-8980-4dc7-8fe4-e75cc0ae80f4) | ![Gif that shows the player using Flash with the ITEM_FLASH_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/969ecb1f-0206-40d1-9426-43acb8b55bf9) | n/a
[Rock Smash](https://bulbapedia.bulbagarden.net/wiki/Rock_Smash_(move)) | ![Gif that shows the player using Rock Smash without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/2165a0a4-f67d-4a84-9564-14b92487e424) | ![Gif that shows the player using Rock Smash with the ITEM_ROCKSMASH_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/e796c6c7-7e54-44e1-b5e4-22ad447bd71e) | ![Gif that shows the player using Rock Smash by just approaching the obstacle](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/863a8dc2-197b-4a9c-8a68-8def7f497616)
[Waterfall](https://bulbapedia.bulbagarden.net/wiki/Waterfall_(move)) | ![Gif that shows the player using Waterfall without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/68152fdf-26d1-4913-b9c3-fc9d830620cd) | ![Gif that shows the player using Waterfall with the ITEM_WATERFALL_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/9abc3f5d-f1a4-4e44-bf75-562036a096ef) | ![Gif that shows the player using Waterfall by just approaching the obstacle](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/85c5eeec-c967-4442-a8e2-e793ca121db7)
[Dive](https://bulbapedia.bulbagarden.net/wiki/Dive_(move)) | ![Gif that shows the player using Dive without a Pokémon in their party that knows the move](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/fbdf1cc3-32dd-465b-ae18-d8643eaeda2a) | ![Gif that shows the player using Dive with the ITEM_DIVE_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/a3adc4df-f6ab-4303-959c-5f110045c0e9) | n/a
[Sweet Scent](https://bulbapedia.bulbagarden.net/wiki/Sweet_Scent_(move)) | n/a | ![Gif that shows the player using Sweet Scent with the ITEM_SWEETSCENT_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/e8236db2-f578-4cb2-959a-18b935c25806) | n/a
[Teleport](https://bulbapedia.bulbagarden.net/wiki/Teleport_(move)) | n/a | ![Gif that shows the player using Teleport with the ITEM_TELEPORT_TOOL from the bag and from a registered Key Item](https://github.com/PokemonSanFran/pokeemerald-expansion/assets/77138753/93c17b25-093a-41fe-b346-3b37fc7a6c6f)) | n/a

## Developer Options
These are enabled by uncommenting the relevant lines in [`include/qol_field_moves.h`](https://github.com/PokemonSanFran/pokeemerald/blob/qol_field_moves/include/qol_field_moves.h).

Option Name | Description | Example |
-- | -- | -- |
**`QOL_NO_MESSAGING`** | When this is enabled, when the player uses a Field Move automatically for the first time on a map, a message or animation does not appear.| ![Gif showing the player walking up to a tree on a new map and automatically cutting it](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/b6182c54-b52d-4dd6-81f6-1ed03e9111df) |

# Known Issues
I would love any and all PRs or advice to help solve these issues!

## Player Does Not Lock
![Gif showing the player pushing a boulder and then walking when field controls are locked](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/6cf09d76-fe39-4696-aa88-2d1297440da5)

If the player holds a direction after using the Strength Tool, they will continue to walk forward, even if the controls are locked.

## Secret Power
I did not have the patience to implement [Secret Power](https://bulbapedia.bulbagarden.net/wiki/Secret_Power_(move)), but I will happily accept a PR if somebody else manages to add the appropriate Tool and Automatic behavior.

## `PartyHasMonLearnsKnowsFieldMove`
[`PartyHasMonLearnsKnowsFieldMove`](https://github.com/PokemonSanFran/pokeemerald/blob/cf97c1f02e945a0ece578c1ed57c7df09e2062b3/src/qol_field_moves.c#L645C4-L645C4) takes the HM or TM constant as an input, instead of the move itself. If different moves have been assigned to those machines, then it will not appropriately check the move.

# Support
## Frequently Asked Questions (FAQ)
n/a

## Other Questions
If you have read all of the documentation here and still have questions, please [ask a good question](https://www.freecodecamp.org/news/how-to-ask-good-questions-as-a-developer-9f71ff809b63/) in the [pokeemerald channel of the pret Discord server](https://discord.gg/yG8zpMVr8x). You can tag `pkmnsnfrn` and we will try to help if we can.

# Donations
If you got some use out of this feature, please consider donating. 
We are currently not taking any donations, so please donate to some of our favorite charities.

* [Centre for Effective Altruism USA Inc.](https://www.charitynavigator.org/ein/471988398)
* [Doctors Without Borders, USA](https://www.charitynavigator.org/ein/133433452)
* [The Climate Reality Project](https://www.charitynavigator.org/ein/870745629)
* [First Nations Development Institute](https://www.charitynavigator.org/ein/541254491)

# Contributors 
## [DavidJCobb](https://github.com/DavidJCobb)
* Suggested an update to `CanUse_` functions to decrease the number of cycles used with every step

## [Zatsu](https://twitter.com/NotAnArchemage)
* Suggested to only check for `FIELD_MOVE_FAIL` to reduce conflicts with community branches

## [RavePossum](https://github.com/ravepossum)
* Updated branch to properly build when using modern compiler

## [Pyredrid](https://github.com/Pyredrid)
* Created the original ["Surfboard instead of HM Surf"](https://www.pokecommunity.com/showpost.php?p=10407444)

## [NobodySociety](https://github.com/NobodySociety/)
* Created the original ["HM Items"](https://www.pokecommunity.com/showpost.php?p=10386496)

## [archie#5000](https://www.youtube.com/channel/UCVVxdZT8jgRHNhmde63G77Q)
* Helped give a code review of the feature

## [devolov](https://gitlab.com/devolov)
* Introduced `ForcePlayerToPerformMovementAction` 

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
* A constant has been introduced to [`include/qol_field_moves.h`](https://github.com/PokemonSanFran/pokeemerald/blob/qol_field_moves/include/qol_field_moves.h) which impacts the Field Move related animations in [`object_event_anims.h`](https://github.com/PokemonSanFran/pokeemerald/blob/qol_field_moves/src/data/object_events/object_event_anims.h) which will allow developers to control the speed at which each Field Move occurs.
* Secret Power now has Tool, Can Learn and Automatic Use functionality.

## [1.1.3] - 2025-11-04
### Fixed
* Updated `CanUse_` functions to early return if a check fails, saving CPU cycles. ([DavidJCobb](https://github.com/DavidJCobb)) · ([ae68f3018](https://github.com/PokemonSanFran/pokeemerald/commit/ae68f3018e22d0b4d40b4ba75478178070ba274b))

## [1.1.2] - 2024-05-06
### Added
* Updated CheckForObjectEventCollision to explicitly look for `FIELD_MOVE_FAIL`. ([Zatsu](https://twitter.com/NotAnArchemage)) · ([a9977922d](https://github.com/PokemonSanFran/pokeemerald/commit/a9977922df4ef42cf5af7950d4b27349159204e5))

## [1.1.1] - 2024-04-03
### Added
* Updated branch to properly build when using modern compiler. ([RavePossum](https://github.com/ravepossum)) · ([453ee86e0](https://github.com/PokemonSanFran/pokeemerald/commit/453ee86e0e2bfebeb981699f442ea968b2a14f62))

## [1.1.0] - 2024-01-15
### Added
* `ForcePlayerToPerformMovementAction` is added to `UseSurf` which allows the player to instantly start using Surf without waiting for the walking animation to finish. ([devolov](https://gitlab.com/devolov)) · ([e3b81e52b](https://github.com/PokemonSanFran/pokeemerald/commit/e3b81e52b3790e3dd754fadf1f1c27c8a5a7d393))
* Fixed mixing of tabs and spaces ([devolov](https://gitlab.com/devolov)) · ([48cc36c9b](https://github.com/PokemonSanFran/pokeemerald/commit/48cc36c9b82970b6234d8e13086ab97dd95d9ec4))

## [1.0.2] - 2023-12-06
### Fixed
* `PartyHasMonLearnsKnowsFieldMove` was not properly returning `TRUE`, causing the player to stutter every step. Return cases have been added when success is found. ([ardorin](https://www.smogon.com/forums/members/m-dragon.21345/)) · ([300332d](https://github.com/PokemonSanFran/pokeemerald/commit/300332dc83ec0eb24ae63f3d288bbde4494dc813))

## [1.0.1] - 2023-11-13
### Fixed
* If the player used a Field Move while the Map Name Popup was visible, the popup would behave strangely. `HideMapNamePopUpWindow` was added to the beginning of every Field Move, which hides the Map Name Popup before executing the Field Move. ([archie#5000](https://www.youtube.com/channel/UCVVxdZT8jgRHNhmde63G77Q)) · ([9cf4e45](https://github.com/PokemonSanFran/pokeemerald/commit/9cf4e45bd4d1b18124b009b3184e7ca306d8c3f6))