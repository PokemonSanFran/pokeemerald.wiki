![Vs Seeker Header](https://archives.bulbagarden.net/media/upload/9/93/VS_Seeker.png)

# Introduction
![Demo of Brendan opening the bag, using the VS Seeker and getting responses]()

This is a port of the Vs. Seeker from Pokémon FireRed/LeafGreen for use in decomp projects.

**Thank you very much** to Jaizu who originally wrote this implementation. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#contributions)

# Features
## Trainers Ready For Rematch

## Undefeated Trainers

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), and have a basic understanding of C. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)

From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf vs_seeker #This pulls in the vs_seeker feature branch
```

## Manual merge
If your project is:
* Too far behind pokeemerald
* Using a different base (pokeemerald-expansion)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/pret/pokeemerald/compare/master...PokemonSanFran:pokeemerald-fork:vs_seeker) as a guide. You will need to manually edit or create each of these files in your own project to properly recreate the feature.

## Warnings
## Match Call Disabled
pokeemerald already has a system for rematches, called [Match Call](https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9Nav#Match_Call). Having the two enabled at the same time would result in a user experience where Match Call and the Vs. Seeker would turn on and off the rematch state of Trainers independently of each other.

To fix this, Match Call's ability to toggle the rematch state of a Trainer has been disabled. This is further discussed in [Match Call Changes](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#match_call_changes).

## Animation Changes

### May / Brendan

### Trainers

# Vs. Seeker Functionality

## Charge Battery

## Usage

## Rematch Difficulty

## Valid Locations

## Gym Leader Rematches

# Developer Functionality

## Modifying Trainers

## Match Call Changes

## Enabling Animations

# Known Issues

There are none at this time!

# Support

## Frequently Asked Questions (FAQ)

There are none at this time.
If you have read all of the documentation here and still have questions, please [ask a good question](https://www.freecodecamp.org/news/how-to-ask-good-questions-as-a-developer-9f71ff809b63/) in the [pokeemerald](https://discord.gg/yG8zpMVr8x) channel of the pret Discord server. You can tag `psf` or `671gz` and we will try to help if we can.

# Donations
If you got some use out of this feature, please consider donating. 

* [Jaizu's Ko-fi](https://ko-fi.com/jaizu)
* [Centre for Effective Altruism USA Inc.](https://www.charitynavigator.org/ein/471988398)
* [Doctors Without Borders, USA](https://www.charitynavigator.org/ein/133433452)
* [The Climate Reality Project](https://www.charitynavigator.org/ein/870745629)
* [First Nations Development Institute](https://www.charitynavigator.org/ein/541254491)

# Contributors 
## [JaizuFangaming#2172](https://jaizu.moe/)
* Wrote the [original implementation](https://github.com/citrusbolt/pokeheliodor/tree/vs-seeker).

# CHANGELOG 
All changes to this project will be documented in this section. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project tries to adhere to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2023-??-??
### Fixed
* ???

### Removed
* ???

### Added
* ???
