![Vs Seeker Header](https://archives.bulbagarden.net/media/upload/9/93/VS_Seeker.png)

# Introduction
![Demo of Brendan opening the bag, using the VS Seeker and getting responses]()

This is a port of the Vs. Seeker from Pokémon FireRed/LeafGreen for use in decomp projects.

**Thank you very much** to Jaizu who originally written by Jaizu. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#contributions)

# Features
## Show Trainers Ready For Rematch

## Show Undefeated Trainers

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
pokeemerald already has a system for rematches, called [Match Call](https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9Nav#Match_Call). Having the two enabled at the same time
