![Pokévial Header](https://github.com/PokemonSanFran/pokeemerald/assets/77138753/03cdd3e2-da6d-4aa5-8699-78e708e7a45f)


# Introduction
<img alt="Demo of Pokévial Features" src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/8afcca9d-682b-4ab0-bfc0-85bd2cdc7b18" width=480 height=320>

This branch allows developers to use the Pokévial item in their decomp projects. This item (or similar items) is found in many classic RPGs. This implementation was inspired by the Pokévial found in [Inclement Emerald](https://www.pokecommunity.com/showthread.php?t=457039), [Radical Red](https://www.pokecommunity.com/showthread.php?t=437688), or the Temessence Phial from [Temtem](https://temtem.wiki.gg/wiki/Temessence_Phial).

**Thank you very much** to BuffelSaft and Karathan for their contributions. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/pokevial#contributors)

# Features 
## Heal Party
<img alt="Gif of the player using the Pokévial and healing their party." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/0cdddc8f-e412-4215-8878-c7fc3e56a877" width=480 height=320>

The Pokévial heals the player's party.

### Skip Party Cutscene
When `POKEVIAL_SKIP_CUTSCENE` is set to `TRUE` in `include/pokevial.h`, the Pokévial will not go to the party scene and simply print a message to indicate that the item worked.

| Field | Bag |
| --- | --- |
|![Player using the Pokévial from the field with the cutscene skipped.](https://github.com/user-attachments/assets/85698267-49bb-497b-85a6-76c84d9702f5) | ![Player using the Pokévial from the bag with the cutscene skipped.](https://github.com/user-attachments/assets/7749551b-7140-4752-9321-bb908a2cd076) |

## Doses / Size
<img alt="Gif of the player trying to use the Pokévial and having no doses left." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/dfccaf4f-c6c6-4cbd-a8bb-f2878d82b599" width=480 height=320>

The Pokévial can only be used a set number of times, measured in doses. The maximum number of doses a player can have at a time is measured by the size of the Pokevial. Once the doses are empty, the Pokévial cannot be used again until it is refilled.

Developers can control the number of doses or the size of the Pokevial, (up to 15).

## Refill
<img alt="Gif of the player having no doses, using a Pokemon Center, and then having doses." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/d4726bef-6229-4016-b259-318631dfeefd" width=480 height=320>

The Pokévial is refilled when the player heals their full party (either at a Pokemon Center or a rest stop).

## Dose Indicator
<img alt="Image of a vial that is 50% filled" src"" width=480 height=320><img alt="Image of a vial that is 75% filled" src"" width=480 height=32>

The item icon in the bag shows a visual indicator of the current number of doses, relative to the size of the Pokévial.

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf-emerald https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf-emerald pokevial # This pulls in the pokevial feature branch
```

## Manual merge
If your project is:
* Too far behind `pokeemerald`
* Using a different base (pokeemerald-expansion or pokefirered)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/pokevial/) as a guide. You will need to manually edit or create each of these files in your project to properly recreate the feature.

# Warnings
## Saveblock1 space
This item's memory consumes 8 bytes of space in `gSaveblock1`. 4 bytes for doses, and 4 bytes the Pokévial size. 15 is the largest value stored in 4 bytes, which means the Pokévial is limited to 15 doses. 
In theory, a developer could increase this size by either removing the bitfield delcaration on the members of `gSaveBlock1Ptr->pokevial`, or by increasing them from u8 to u16 or u32. This would also require manually redefining `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE`.
Conversely, a developer could decrease the size to a single byte by only storing a single dose - either the player can or cannot use the Pokévial.

# Usage
## Pokévial Player Flow
[![Mermaid chart explaining the flow of the Pokevial](https://mermaid.ink/img/pako:eNpdUkuP0zAQ_isjXyhSdlXn0aQ5wKVIVAgtYuGC04NJJiRaPyrHaQlt_zu20xaxByf-HvPNOPGJ1LpBUpJW6GPdcWPh26ZSlD0d0By1EQ1oA59wgq1FOewqFbPvAw7wRb_goefCMQljG-0pwSc00PEDgtQGwXZcwRIa7Qre75wzXbCtarWRN-8tBfoBUO7ttHtbqey1qx6NQWVBjfKng7qdI7139X_vwfZCwJE7s9UwDnjvEPrnjG0H2LtTTtCOQkzQIRfYBLF43daNb_9NePTJ4WxKA7Yt1tYPsF6wjy7jWvPGTeLTvUKXC_YVpXYVNAwcSLpgT3tUsw2ea4OovOCkh4d3sVuJW-cJh3PmNqsboF7OPVL6vHZvuvQP9_WvXDrD_FZQzHh1lSmJiEQjed-4v32qFEBFbIcSK1K6bcPNS0UqdXE-Plr9PKmalNaMGJFx33CLm57_MlySsuViuLMfmt5qcyf3XJHyRH6TMqHxY5wUq4TSZV6kWRyRiZTZY0qzJM9ius6LOEvzS0T-aO1SaUQwZH2eL2S4lyHwR9BDg8tfC4Hkmw?type=png)](https://mermaid.live/edit#pako:eNpdUkuP0zAQ_isjXyhSdlXn0aQ5wKVIVAgtYuGC04NJJiRaPyrHaQlt_zu20xaxByf-HvPNOPGJ1LpBUpJW6GPdcWPh26ZSlD0d0By1EQ1oA59wgq1FOewqFbPvAw7wRb_goefCMQljG-0pwSc00PEDgtQGwXZcwRIa7Qre75wzXbCtarWRN-8tBfoBUO7ttHtbqey1qx6NQWVBjfKng7qdI7139X_vwfZCwJE7s9UwDnjvEPrnjG0H2LtTTtCOQkzQIRfYBLF43daNb_9NePTJ4WxKA7Yt1tYPsF6wjy7jWvPGTeLTvUKXC_YVpXYVNAwcSLpgT3tUsw2ea4OovOCkh4d3sVuJW-cJh3PmNqsboF7OPVL6vHZvuvQP9_WvXDrD_FZQzHh1lSmJiEQjed-4v32qFEBFbIcSK1K6bcPNS0UqdXE-Plr9PKmalNaMGJFx33CLm57_MlySsuViuLMfmt5qcyf3XJHyRH6TMqHxY5wUq4TSZV6kWRyRiZTZY0qzJM9ius6LOEvzS0T-aO1SaUQwZH2eL2S4lyHwR9BDg8tfC4Hkmw)

## Doses
The player can use the Pokévial for as many doses as they currently have. The maximum number of doses is determined by the size of the Pokevial. The number of doses can be refilled.

### [GetDose](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L25)
Doses are stored in `gSaveBlock1Ptr->pokevial.Dose`. GetDose returns the current number of doses.

### [DoseDown](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L76C10-L76C10)
This is used to decrease the current number of doses. The current number of doses will never equal less than 0. One dose is automatically consumed every time player successfully uses the Pokévial. This can be changed by changing the value of [`VIAL_STANDARD_DOSE`](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/include/constants/pokevial.h#L30).

This can be used as a smaller punishment for players.

### [DoseUp](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L47)
This is used to increase the current number of doses. If the player's current number of doses + X would be greater than the Pokevial's current size, the player will be left with a number of doses equal to the current size. 

This can be used to help the player through a difficult dungeon or stretch of Trainers.

## Size
The size of the Pokévial limits the maximum number of doses that a player has at any given point in time. The size can be changed by the developer.

### [GetSize](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L30C2-L30C2)
Size is are stored in `gSaveBlock1Ptr->pokevial.Size`. GetSize returns the current size of the Pokévial.

### [SizeDown](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L60)
This is used to decrease the size of the Pokevial. The size of the Pokévial will never be less than [`VIAL_MIN_SIZE`](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/include/constants/pokevial.h#L31C7-L31C7). If the current number of doses is greater than the size of the Pokevial, the number of doses is reduced to match the size of the Pokevial.

This can be used by developers to modify the difficulty of a specific portion of the game, or punish the player for failing to complete a task.

### [SizeUp](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L35)
This is used to increase the size of the Pokevial. The size of the Pokévial will never be greater than [`VIAL_MAX_SIZE`](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/include/constants/pokevial.h#L32).

This can be used by developers to reward the player for completing a quest or winning a difficult battle.

## [Refill](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L88)
Increases the current number of doses to match the current size of the Pokevial. 

This automatically occurs when `HealPlayerParty`, which is the scripting command that is used to heal the player's party (both in and out of a Pokemon Center).

## [Scripting Macros](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/asm/macros/event.inc#L1943)
**`pokevialgetdose`**: Returns the current number of doses and stores it in `VAR_0x8006`.

**`specialvar X,PokevialGetDose`**: Returns the current number of doses and stores it in the location `X` specified by the developer, such as `VAR_0x8005`.

**`pokevial GET, DOSE`**: Returns the current number of doses, but does not store it anywhere.

**`pokevialremovedose`**: Removes `VIAL_STANDARD_DOSE` dose from the current number of doses.

**`pokevial VIAL_REMOVE, VIAL_DOSE X`**: Removes X doses from the current number of doses.

**`pokevialadddose`**: Adds `VIAL_STANDARD_DOSE` dose to the current number of doses.

**`pokevial VIAL_ADD, VIAL_DOSE X`**: Adds X doses to the current number of doses. 

**`pokevialgetsize`**: Returns the size of the Pokévial and stores it in `VAR_0x8006`.

**`specialvar X,PokevialGetSize`**: Returns the size of the Pokévial and stores it in the location `X` specified by the developer, such as `VAR_0x8006`.

**`pokevial GET, SIZE`**: Returns the current number of doses, but does not store it anywhere.

**`pokevialdecreasesize`**: Decreases the size of the Pokévial by 1.

**`pokevial VIAL_DECREASE,VIAL_SIZE X`**: Decreases the size of the Pokévial by X.

**`pokevialincreasesize`**: Increases the size of the Pokévial by 1.

**`pokevial VIAL_INCREASE,VIAL_SIZE X`**: Increases the size of the Pokévial by X.

**`pokevialreward`**: Increases the size of the Pokévial by 1, refills the Pokevial, returns the success status, and stores the result in `VAR_RESULT`.

**`pokevialrefill`**: Refills the Pokevial, returns the success status, and stores the result in `VAR_RESULT`.

**`specialvar X,PokevialRefill`**: Refills the Pokevial, returns the success status, and stores it in the location `X` spe cified by the developer, such as `VAR_0x8006`.

**`pokevial REFILL`**: Refills the Pokevial, returns the success status, but does not store it anywhere.

**`pokevial`**: The master macro for interacting with the Pokevial. It takes three arguments, mode, aspect, and amount, but the latter two optional.

### `pokevial` Arguments

**mode**: What operation are you trying to perform?

| mode | description | aliases|
| --- | --- | --- |
| `VIAL_GET` | Get the value of the aspect. | `VIAL_CHECK`
| `VIAL_UP` | Add to an aspect. | `VIAL_INCREASE`, `VIAL_ADD`, `VIAL_GROW`
| `VIAL_DOWN` | Subtract from an aspect. | `VIAL_DECREASE`, `VIAL_REMOVE`, `VIAL_SUBTRACT`, `VIAL_SHRINK`, `VIAL_REDUCE`
| `VIAL_REFILL` | Make the number of doses equal to size. | `VIAL_REFRESH`, `VIAL_RESTORE`

**aspect**: What property of the Pokévial do you want to use? Ignored in `VIAL_REFRESH` mode. When left blank, `aspect` assumes `VIAL_SIZE`.

| aspect | description |
| --- | --- |
| `VIAL_DOSE` | The current number of doses available to the player. |
| `VIAL_SIZE` | The total number of doses available to the player. |

**amount**: What value do you want Pokévial to add or remove? Ignored when in `VIAL_REFILL`, or `VIAL_GET` modes. When left blank, `amount` assumes `1`.

### Examples
* **`pokevial VIAL_CHECK,VIAL_DOSE`**: Check the number of current doses.
* **`pokevial VIAL_UP,VIAL_SIZE,15`**: Increase the size of the vial by 15.
* **`pokevial VIAL_DOWN,VIAL_DOSE,5`**: Reduce the current number of doses by 5. 
* **`pokevial VIAL_REFRESH`**: Set the current number of doses equal to the size of the Pokevial.
* **`pokevial VIAL_ADD,VIAL_DOSE,7`**: Increase the current number of doses by 7.
* **`pokevial VIAL_DECREASE,VIAL_SIZE,12`**: Decrease the size of the vial by 12. 

## [Initialize](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/src/pokevial.c#L11)
When `pokeemerald`'s save data is first initalized, the size of the Pokévial is set to 0. This means the vial cannot hold any doses, making it unusable. When the Pokévial is interacted with (loading the item icon, refilling, using the item) and size is 0, the vial size and the number of doses are set to `VIAL_MIN_SIZE`.

## [GetDoseIcon](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/src/pokevial.c#L97)
When the game loads the item icon for the Pokévial, (doses / size) is used to dynamically load a different icon for the Pokévial. This is a percentage, and so 1 dose in a 2 size vial will look the same as 4 doses in a 8 size vial. Developers can make this absolute instead of relative by modiyfying [`PokevialGetVialPercent`](https://github.com/PokemonSanFran/pokeemerald/blob/dbb0fb10a82267d3d99cbc4a5d5c0151df4478a8/src/pokevial.c#L82) to return dose directly. `VIAL_NUM_STATES`, and `pokevialIconIndex` will need to be updated to support `VIAL_MAX_SIZE` number of states.

# Known Issues
This isn't an issue, but I would love to figure out how to write a macro that automatically adjusts the values of `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE` based on the size of the `Pokevial` member.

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
## [BuffelSaft](https://github.com/BuffelSaft/)
* Provided the Pokévial sprite for use

## [Karathan#1337](https://github.com/SBird1337/)
* Refactored `Task_PokevialLoop`, 
* Suggested use of bitfields and converting `pokevial` into a struct for increased reability and use of use

## [RavePossum](https://github.com/ravepossum)
* Updated branch to properly build when using modern compiler

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
n/a

## [1.1.1] - 2025-09-16
### Fixed
* Changed pokevial script command from using `0xe3` to using the previously defined but unused `SCR_OP_POKEVIAL`. This solves a bug that randomly manifested when using some `pokevial` scripting commands. Discovered by `harbringerofruination`· ([e63dddecd](https://github.com/PokemonSanFran/pokeemerald/commit/e63dddecd703082ff95e0c33b5c71a479235d530))

## [1.1.0] - 2025-04-18
### Added
* Added ability to skip the Pokevial cutscene via the config `POKEVIAL_SKIP_CUTSCENE`. Suggested by `master1star`· ([8e130d13f](https://github.com/PokemonSanFran/pokeemerald/commit/8e130d13f9599805dc6168761f43108761aadf56))

## [1.0.1] - 2024-04-06
### Added
* Updated branch to properly build when using modern compiler. ([RavePossum](https://github.com/ravepossum)) · ([3438cff31](https://github.com/PokemonSanFran/pokeemerald/commit/3438cff3196e436a065e70c022f93e9be1c32809))
