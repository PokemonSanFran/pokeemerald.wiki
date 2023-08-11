![Pokévial Header](https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/48c847d9-71c0-4f52-869b-6beceaa9ab55)

# Introduction
<img alt="Demo of Pokévial Features" src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/8afcca9d-682b-4ab0-bfc0-85bd2cdc7b18" width=480 height=320>

This branch allows developers to use the Pokévial item in their decomp projects. This item (or similar items) is found in many classic RPGs. This implementation was inspired by the Pokévial found in [Inclement Emerald](https://www.pokecommunity.com/showthread.php?t=457039), [Radical Red](https://www.pokecommunity.com/showthread.php?t=437688), or the Temessence Phial from [Temtem](https://temtem.wiki.gg/wiki/Temessence_Phial).

**Thank you very much** to BuffelSaft and Karathan for their contributions. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/pokevial#contributors)

# Features 
## Heal Party
<img alt="Gif of the player using the Pokévial and healing their party." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/0cdddc8f-e412-4215-8878-c7fc3e56a877" width=480 height=320>

The Pokévial heals the player's party.

## Doses / Size
<img alt="Gif of the player trying to use the Pokévial and having no doses left." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/dfccaf4f-c6c6-4cbd-a8bb-f2878d82b599" width=480 height=320>

The Pokévial can only be used a set number of times, measured in doses. The maximum number of doses a player can have at a time is measured by the size of the Pokevial. Once the doses are empty, the Pokévial cannot be used again until it is refilled.

Developers can control the number of doses or the size of the Pokevial, (up to 15).

## Refill
<img alt="Gif of the player having no doses, using a Pokemon Center, and then having doses." src="https://github.com/PokemonSanFran/pokeemerald-fork/assets/77138753/d4726bef-6229-4016-b259-318631dfeefd" width=480 height=320>

The Pokévial is refilled when the player heals their full party (either at a Pokemon Center or a rest stop).

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), have a basic understanding of C, and are familiar with using the in-game scripting language. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf pokevial # This pulls in the unbound-quest-menu feature branch
```

## Manual merge
If your project is:
* Too far behind pokeemerald
* Using a different base (pokeemerald-expansion
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/pokevial/) as a guide. You will need to manually edit or create each of these files in your project to properly recreate the feature.

# Warnings
## Saveblock1 space
This item consumes 8 bytes of space in `gSaveblock1`. 4 bytes for doses, and 4 bytes the Pokévial size. 15 is the largest value stored in 4 bytes, which means the Pokévial is limited to 15 doses. In theory, a developer could increase this size by increasing the size of `gSaveBlock1Ptr->pokevial` to u16 or u32. This would require manually redefining `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE`.

Conversely, a developer could decrease the size to a single byte by only storing a single dose - either the player can or cannot use the Pokévial.

# Usage
## Pokévial Player Flow
[![Mermaid chart explaining the flow of the Pokevial](https://mermaid.ink/img/pako:eNpdUsuu0zAQ_ZWRNxQp96rOo0mzgE2RqBC6iAsbki5MMiHRdezIcVpC239n7D4Qd-HHnHPmzPhxZJWukeWskfpQtcJY-LYpFS-e9mgO2sgatIFPOMPWYj_uShUW30cc4Yt-wX0nJCFRUWy0g6SY0UAr9gi9Ngi2FQqWUGtKeL8jZbwotqrRpr9pby7QjYD9YOfd21Ilr1XVZAwqC2rqf1Kom4ul067-rz3aTko4CBJbDdOI9wq-floU2xEGOuUMzSTlDC0KibUns9dlqX37r8ODc_ZnUxqwabCyroH1ovhIHtecN9SJc3cMXy6Kr9hryuC-YQ_yRfE0oLrI4LkyiMoRRD08vAtpRDROM46nhDarW8AdnbpI6dOaVr50E93-FYsvYXpLyOhyrhRnAevR9KKr6aWPpQIomW2xx5LltK2FeSlZqc6kE5PVz7OqWG7NhAGbhlpY3HTilxE9yxshxzv6oe6sNndwEIrlR_ab5REPH8MoW0WcL9MsTsKAzSxPHmOeRGkS8nWahUmcngP2R2ty5QFD7_X58hn9n_SGPzzvC5z_Atk849I?type=png)](https://mermaid.live/edit#pako:eNpdUsuu0zAQ_ZWRNxQp96rOo0mzgE2RqBC6iAsbki5MMiHRdezIcVpC239n7D4Qd-HHnHPmzPhxZJWukeWskfpQtcJY-LYpFS-e9mgO2sgatIFPOMPWYj_uShUW30cc4Yt-wX0nJCFRUWy0g6SY0UAr9gi9Ngi2FQqWUGtKeL8jZbwotqrRpr9pby7QjYD9YOfd21Ilr1XVZAwqC2rqf1Kom4ul067-rz3aTko4CBJbDdOI9wq-floU2xEGOuUMzSTlDC0KibUns9dlqX37r8ODc_ZnUxqwabCyroH1ovhIHtecN9SJc3cMXy6Kr9hryuC-YQ_yRfE0oLrI4LkyiMoRRD08vAtpRDROM46nhDarW8AdnbpI6dOaVr50E93-FYsvYXpLyOhyrhRnAevR9KKr6aWPpQIomW2xx5LltK2FeSlZqc6kE5PVz7OqWG7NhAGbhlpY3HTilxE9yxshxzv6oe6sNndwEIrlR_ab5REPH8MoW0WcL9MsTsKAzSxPHmOeRGkS8nWahUmcngP2R2ty5QFD7_X58hn9n_SGPzzvC5z_Atk849I)

## Doses
The player can use the Pokévial for as many doses as they currently have. The maximum number of doses is determined by the size of the Pokevial. The number of doses can be refilled.

### [GetDose](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L25)
Doses are stored in the upper four bits of `gSaveBlock1Ptr->pokevialData`. GetDose returns the current number of doses.

### [DoseDown](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L76C10-L76C10)
This is used to decrease the current number of doses. The current number of doses will never equal less than 0. One dose is automatically consumed every time player successfully uses the Pokévial. This can be changed by changing the value of [`VIAL_STANDARD_DOSE`](). 

### [DoseUp](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L47)
This is used to increase the current number of doses. If the player's current number of doses + X would be greater than the Pokevial's current size, the player will be left with a number of doses equal to the current size. 

This can be used to help the player through a difficult dungeon or stretch of Trainers.

## Size
The size of the Pokévial limits the maximum number of doses that a player has at any given point in time. The size can be changed by the developer.

### [GetSize](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L30C2-L30C2)
The Pokevial's size is stored in the lower four bits of `gSaveblock1->pokevialData`. GetSize returns the size of the Pokevial.

### [SizeDown](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L60)
This is used to decrease the size of the Pokevial. The size of the Pokévial will never be less than `VIAL_MIN_SIZE`. If the current number of doses is greater than the size of the Pokevial, the number of doses is reduced to match the size of the Pokevial.

This can be used by developers to modify the difficulty of a specific portion of the game, r punish the player for failing to complete a task.

### [SizeUp](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L35)
This is used to increase the size of the Pokevial. The size of the Pokévial will never be greater than `VIAL_MAX_SIZE`. 

This can be used by developers to reward the player for completing a quest or winning a difficult battle.

## [Refill](https://github.com/PokemonSanFran/pokeemerald/blob/020003fcf36a2b5094f2bde820ea1cc6f9a178cb/src/pokevial.c#L88)
Increases the current number of doses to match the current size of the Pokevial. 

This automatically occurs when `HealPlayerParty`, which is the scripting command that is used to heal the player's party (both in and out of a Pokemon Center).

## Scripting Macros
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

**`pokevial`** The master macro for interacting with the Pokevial. It takes three arguments, mode, aspect, and amount, but the latter twe optional.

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

## Initialize / GetData / SetData
When `pokeemerald`'s save data is first initalized, the size of the Pokévial is set to 0. This means the vial cannot hold any doses, making the unusable. When the Pokévial is interacted with in any way and it is detected to have a size of 0, the vial size and the number of doses are set to `VIAL_MIN_SIZE`.

`GetData` retrieves the entirety of `pokevialData` from the saveblock.
`SetData` writes the entirety of `pokevialData to the saveblock.

These functions do not need to be called by the developer, and automatically run as a part of other functions.


# Known Issues
This isn't an issue, but I would love to figure out how to write a macro that automatically adjusts the values of `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE` based on the size of the `pokevialData` member.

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
* Refactored `Task_PokevialLoop`

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased
n/a

## [1.0.1] - XXXX-XX-XX
### Fixed
