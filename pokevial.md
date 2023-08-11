![Pokevial Header]()

# Introduction
![Demo of Pokevial features]()

This branch allows develoeprs to use the Pokévial item in their decomp projects. This item (or similar items) are found in many classic RPGs. This implemention was inspired by the Pokévial found in [Inclement Emerald](), [Radical Red](), or the Temessence Phial from [Temtem]().

**Thank you very much** to BuffelSaft for their contributions. [Please read more about their contributions and support their projects!]()

# Features 
## Heal Party
![Gif of player using the Pokevial and healing their party.]()

The Pokévial heals the player's party.

## Doses
![Gif of player trying to use the Pokevial and having no doses left.]()

The Pokévial can only be used a set number of times, measured in doses. Once the doses are empty, the Pokevial cannot be used again until it is refilled.

Developers can add or remove doses from the player at will.

## Size
![Gif of player checking the doses, talking to an NPC, and checking the doses again.]()

The Pokévial can store a set number of doses. This size can be increased, up to 15 doses.

Developers can increase or decrease the size of the Pokévial at will.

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

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/PokemonSanFran/pokeemerald/compare/pokevial/) as a guide. You will need to manually edit or create each of these files in your own project to properly recreate the feature.

### Saveblock1 space
This item consumes 8 bytes of space in `gSaveblock1` - 4 bytes for doses, and 4 bytes the Pokevial size. 15 is the largest value that can be stored in 4 bytes, which means the Pokevial is limited to 15 doses. In theory, a developer could increase this size by increasing the size of `gSaveBlock1Ptr->pokevial` to u16 or u32. This would require manually redefining `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE`.

Conversely, a developer could decrease the size to a single byte by only storing a single dose - either the player can or cannot use the Pokévial.

# Usage

## Item Usage
[![Mermaid chart explaining the flow of the Pokevial](https://mermaid.ink/img/pako:eNpdUsuu0zAQ_ZWRNxQp96rOo0mzgE2RqBC6iAsbki5MMiHRdezIcVpC239n7D4Qd-HHnHPmzPhxZJWukeWskfpQtcJY-LYpFS-e9mgO2sgatIFPOMPWYj_uShUW30cc4Yt-wX0nJCFRUWy0g6SY0UAr9gi9Ngi2FQqWUGtKeL8jZbwotqrRpr9pby7QjYD9YOfd21Ilr1XVZAwqC2rqf1Kom4ul067-rz3aTko4CBJbDdOI9wq-floU2xEGOuUMzSTlDC0KibUns9dlqX37r8ODc_ZnUxqwabCyroH1ovhIHtecN9SJc3cMXy6Kr9hryuC-YQ_yRfE0oLrI4LkyiMoRRD08vAtpRDROM46nhDarW8AdnbpI6dOaVr50E93-FYsvYXpLyOhyrhRnAevR9KKr6aWPpQIomW2xx5LltK2FeSlZqc6kE5PVz7OqWG7NhAGbhlpY3HTilxE9yxshxzv6oe6sNndwEIrlR_ab5REPH8MoW0WcL9MsTsKAzSxPHmOeRGkS8nWahUmcngP2R2ty5QFD7_X58hn9n_SGPzzvC5z_Atk849I?type=png)](https://mermaid.live/edit#pako:eNpdUsuu0zAQ_ZWRNxQp96rOo0mzgE2RqBC6iAsbki5MMiHRdezIcVpC239n7D4Qd-HHnHPmzPhxZJWukeWskfpQtcJY-LYpFS-e9mgO2sgatIFPOMPWYj_uShUW30cc4Yt-wX0nJCFRUWy0g6SY0UAr9gi9Ngi2FQqWUGtKeL8jZbwotqrRpr9pby7QjYD9YOfd21Ilr1XVZAwqC2rqf1Kom4ul067-rz3aTko4CBJbDdOI9wq-floU2xEGOuUMzSTlDC0KibUns9dlqX37r8ODc_ZnUxqwabCyroH1ovhIHtecN9SJc3cMXy6Kr9hryuC-YQ_yRfE0oLrI4LkyiMoRRD08vAtpRDROM46nhDarW8AdnbpI6dOaVr50E93-FYsvYXpLyOhyrhRnAevR9KKr6aWPpQIomW2xx5LltK2FeSlZqc6kE5PVz7OqWG7NhAGbhlpY3HTilxE9yxshxzv6oe6sNndwEIrlR_ab5REPH8MoW0WcL9MsTsKAzSxPHmOeRGkS8nWahUmcngP2R2ty5QFD7_X58hn9n_SGPzzvC5z_Atk849I)

## Initalize / GetData / SetData

## Doses

### GetDose
Doses are stored in the upper four bits of `gSaveBlock1Ptr->pokevialData`. GetDose returns the current number of doses.

#### Scripting Macros
##### `pokevialgetdose`
Returns the current number of doses and stores it in `VAR_0x8006`.

##### `specialvar output,pokevialgetdose`
Returns the current number of doses and stores it in the location `output` specified by the developer, such as `VAR_0x8005`.

##### `pokevial GET DOSE`
Returns the current number of doses, but does not store it anywhere.

### DoseDown
One dose is automatically consumed everytime the player successfully uses the Pokévial. This can be changed by changing the value of [`VIAL_STANDARD_DOSE`](). The developer can also decrease the active number of doses, but the number of doses will never equal less than 0.

#### Scripting Macros
##### `pokevialremovedose`
Removes `VIAL_STANDARD_DOSE` dose from the current number of doses.

##### `pokevial VIAL_REMOVE VIAL_DOSE X`
Removes X doses from the current number of doses. If the player has less than X doses, they will be left with 0 doses.

### DoseUp
The developer can increase the active number of doses, but the number of doses will never be greater than the current size of the Pokevial.

#### Scripting Macros
##### `pokevialadddose`
Adds `VIAL_STANDARD_DOSE` dose to the current number of doses.

##### `pokevial VIAL_ADD VIAL_DOSE X`
Adds X doses to the current number of doses. If the player's current number of doses + X would be greater than the Pokevial's current size, the player will be left with a number of doses equal to the current size.

## Size

### GetSize

#### Scripting Macros

### SizeDown 

#### Scripting Macros

### SizeUp

#### Scripting Macros

## Refill

#### Scripting Macros

# Known Issues
This isn't really a known issue, but I would love to figure out how to write a macro that automatically adjusts the values of `VIAL_DOSE_MASK`, `VIAL_SIZE_MASK`, and `VIAL_MAX_SIZE` based on the size of the `pokevialData` member.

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

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

n/a

## [1.0.1] - XXXX-XX-XX
### Fixed
