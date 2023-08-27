# if you are reading this, this branch is not ready for public consumption and I would not reccomend merging it at this time

![Vs Seeker Header](https://archives.bulbagarden.net/media/upload/9/93/VS_Seeker.png)

# Introduction
![Demo of Brendan opening the bag, using the VS Seeker and getting responses]()

This is a port of the Vs. Seeker from Pokémon Fire Red/LeafGreen for use in decomp projects.

**Thank you very much** to Jaizu who originally wrote this implementation. [Please read more about their contributions and support their projects!](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#contributions)

# Features
When the Vs. Seeker is used, the Trainers currently visible to the player will indicate one of three states:

## Ready For Rematch
This Trainer is ready for a rematch! Talking to them will statt another battle. These trainers will show a !! over the heads and begin to spin in place.

## Undefeated
This Trainer has not been defeated for the first time. These trainers will show a ! over their head.

## Not Ready For Rematch
This Trainer is not ready for a rematch. These Trainers will show a X over their heads.

# Installation
These instructions assume that you can build [pokeemerald](https://github.com/pret/pokeemerald), and have a basic understanding of C. If you do not, please watch the tutorials series from [Team Aqua's Hideout](https://youtube.com/playlist?list=PLLNv9Lq6kDmTIYfN5NvgQRvfOHTOXl0uU).

## git merge (recommended)
From the root directory of your project, run the following commands in your terminal program of choice:

```bash
git remote add psf_emerald https://github.com/PokemonSanFran/pokeemerald/ # This adds our team's pokeemerald branch as a remote repo.
git pull psf_emerald vs_seeker #This pulls in the vs_seeker feature branch
```

## Manual merge
If your project is:
* Too far behind pokeemerald
* Using a different base (pokeemerald-expansion)
* Some other reason that I can't think of

You can manually implement the features using [the diff between this branch and vanilla pokeemerald](https://github.com/pret/pokeemerald/compare/master...PokemonSanFran:pokeemerald:vs_seeker) as a guide. You will need to manually edit or create each of these files in your own project to properly recreate the feature.

## Warnings
## Match Call Disabled
pokeemerald already has a system for rematches, called [Match Call](https://bulbapedia.bulbagarden.net/wiki/Pok%C3%A9Nav#Match_Call). Having the two enabled at the same time would result in a user experience where Match Call and the Vs. Seeker would turn on and off the rematch state of Trainers independently of each other.

To fix this, when the player acquires the Vs. Seeker, the following changes occur.
* `UpdateRandomTrainerRematches` no longer runs when the player loads a new map. This means Trainers will never try to rematch outside of use of the Vs. Seeker.
* `IncrementRematchStepCounter` will no longer increment when the player walks, meaning only the Vs. Seeker's steps will count.

## Animation Changes
Fire Red and LeafGreen show custom animations for both the use and response of the Vs. Seeker. Those animations do not exist in Emerald, and this branch has been adapated as such. Developers can restore those animations, which is covered in [restoring animations](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#restoring_animations).

### May / Brendan
![Gif of Red using the VS Seeker in FRLG]()
![Gif of May using a Field Move in Emerald]()

The Vs. Seeker animation has been replaced with the Field Move animation.

### Trainers
![Gif of Trainer using raising their hand and jumping FRLG]()
![Gif of Trainer spinning in place in Dppt]()

Trainers who are ready to rematch do not raise their hand and jump in place, but instead will spin in place like they do in the Sinnoh games (Diamond, Pearl, Platinum, Brilliant Diamond, Shining Pearl).

# Functionality
## Charge Battery
Once the player recieves the Vs. Seeker,  the top half of `gSaveBlock1Ptr->trainerRematchStepCounter` increases by 1 everytime the player takes a step, until it equals `VSSEEKER_RECHARGE_STEPS` (which is default 100).

The Vs. Seeker cannot be used until the Vs. Seeker is charged, and attempting to do so will return an error message.

![Gif of the user trying to use the Vs. Seeker when the battery is not fully charged.]()

> The battery isn't charged enough.

> No. of steps required to fully

> charge the battery: N

## Usage
If the Vs. Seeker is charged and used in a [valid location](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#valid_locations), the Trainers that are on screen will indicate their state Talking to the Trainers that have a [valid battle state](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#features), will begin a rematch battle against them. The [difficulty level](https://github.com/PokemonSanFran/pokeemerald/wiki/vs_seeker/_edit#rematch_difficulty) will depend on the player's progress throughout the game.

## Functional Changes from Fire Red
This branch aims to replicate the Vs. Seeker as close as possible, only making changes to fit things that are specific to Kanto or the plot of Fire Red / LeafGreen.

### Gym Leader Rematches 
#### [`src/vs_seeker.c`]()
Emerald's Match Call supports Gym Leader rematches, but Fire Red / Leaf Green's VS Seeker does not.

To enable these rematches, the Vs. Seeker will function inside Gyms. Gym Leaders will respond as regular Trainers do.

### Valid Locations
#### [`src/item_use.c`]()
The Vs. Seeker can only be used in places that are:

**Fire Red / Leaf Green**: 
* Towns (`MAP_TYPE_TOWN`)
* Cities (`MAP_TYPE_CITY`)
* Routes (`MAP_TYPE_ROUTE`)
* or are not:
    * [Viridian Forest]()
    * [Mt. Ember's Exterior]()
    * [Berry Forest]()
    * [Pattern Bush]()

**Emerald**:
* Towns (`MAP_TYPE_TOWN`)
* Cities (`MAP_TYPE_CITY`)
* Routes (`MAP_TYPE_ROUTE`)
* Ocean Routes (`MAP_TYPE_OCEAN_ROUTE`) 
* Indoor (`MAP_TYPE_INDOOR`) **and** a [Pokémon Gym]()
* or are not:
    * [Mt Pyre's Summit]()
    * [Safari Zone Areas]()
    * [Sky Pillar's Top]()
    * [Southern Island]()

### Rematch Difficulty
#### [`src/vs_seeker.c`]()

Some Trainers that can be rematched have several different teams that increase in difficulty. When a trainer is rematched, the `trainerID` that is loaded depeneds on the player's progress through the game. These checkpoints are when the player: 

**Fire Red / Leaf Green**:
1. gets the Vs. Seeker (`FLAG_GOT_VS_SEEKER`)
2. visits in Celdaon City for the first time (`FLAG_WORLD_MAP_CELADON_CITY`)
3. visits in Fuschia City for the first time (`FLAG_WORLD_MAP_FUCHSIA_CITY`)
4. becomes the Pokemon League Champion for the first time (`FLAG_SYS_GAME_CLEAR`)
5. delivers the Sapphire to Celio (`FLAG_SYS_CAN_LINK_WITH_RS`)

**Emerald**: 
1. visits Lavaridge Town for the first time (`FLAG_VISITED_LAVARIDGE_TOWN`)
2. visits Fortree City for the first time (`FLAG_VISITED_FORTREE_CITY`)
3. becomes the Pokemon League Champion for the first time (`FLAG_SYS_GAME_CLEAR`)
4. defeats Steven in Meteor Falls (`FLAG_DEFEATED_METEOR_FALLS_STEVEN`)

# Developer Functionality

## Trainers
#### [`src/battle_setup.c`]()
The Vs. Seeker and Match Call use the same table for rematches, `gRematchTable`.

##### Adding new Trainers
Each row in the table starts with a rematch constant, defined in [`include/gym_leader_rematch.h`](). Each TrainerId (defined in [`include/constants/opponents.h`]() ) is then placed in the `REMATCH` macro. Each Trainer has four rematch variants. The final member of the row is the `MAP_NUM` that the Trainer is found on.

##### Change existing Trainers
This can be done by either changing the constant to point to a different Trainer in `gRematchTable`, or directly modifiing a Trainer's party in [`src/data/trainer_parties.h`]().

## Restoring Animations
![Red using Vs. Seeker and Trainers jumping in response]()
Enabling animations will require the developer to either create sprites for the desired case.

### Brendan / May
![Brendan Vs. Seeker Sprite Sheet]()
The Vs. Seeker animation for protagaonists requires its own sprite sheet, arranged as seen above. The animation will then need to be enabled. Uncommenting the listed items in the following files will enable the animation for that protagonist.

#### src/field_player_avatar.c
* `PLAYER_AVATAR_STATE_VSSEEKER` (both instances)

#### include/constants/event_objects.h
* `OBJ_EVENT_GFX_BRENDAN_VS_SEEKER`
* `OBJ_EVENT_GFX_MAY_VS_SEEKER`

#### src/data/object_events/object_event_pic_tables.h
* `sPicTable_MayVSSeeker`
* `sPicTable_BrendanVSSeeker`

#### src/data/object_events/object_event_graphics_info.h
* `gObjectEventGraphicsInfo_BrendanVSSeeker`
* `gObjectEventGraphicsInfo_MayVSSeeker`

#### src/data/object_events/object_event_graphics_info_pointers.h
* `&gObjectEventGraphicsInfo_BrendanVSSeeker`
* `&gObjectEventGraphicsInfo_MayVSSeeker`

#### src/data/object_events/object_event_graphics.h
* `gObjectEventPic_BrendanVSSeeker`
* `gObjectEventPic_MayVSSeeker`

### Trainers
![Trainer Sprite Sheet with raised hand and jump animation]()
To give a specific NPC the raise hand and jump animation, their spritesheet must be modified to include states those states. 

For each NPC, in `GetRunningBehaviorFromGraphicsId`, the applicable NPC's switch case will need to be changed from `MOVEMENT_TYPE_ROTATE_CLOCKWISE`.

In this example, the Beauty has been given the new animation.

```diff

    switch (graphicsId)
    {
        case OBJ_EVENT_GFX_TUBER_M:
        case OBJ_EVENT_GFX_TUBER_F:
        case OBJ_EVENT_GFX_GENTLEMAN:
-       case OBJ_EVENT_GFX_BEAUTY:
        case OBJ_EVENT_GFX_BLACK_BELT:
        case OBJ_EVENT_GFX_BUG_CATCHER:
        case OBJ_EVENT_GFX_EXPERT_F:
        case OBJ_EVENT_GFX_EXPERT_M:
        case OBJ_EVENT_GFX_FISHERMAN:
        case OBJ_EVENT_GFX_CAMPER:
        case OBJ_EVENT_GFX_TWIN:
        case OBJ_EVENT_GFX_LITTLE_BOY:
        case OBJ_EVENT_GFX_MAN_3:
        case OBJ_EVENT_GFX_PICNICKER:
        case OBJ_EVENT_GFX_YOUNGSTER:
        case OBJ_EVENT_GFX_LITTLE_GIRL:
        case OBJ_EVENT_GFX_LASS:
        case OBJ_EVENT_GFX_WOMAN_1:
        case OBJ_EVENT_GFX_WOMAN_2:
        case OBJ_EVENT_GFX_HIKER:
        case OBJ_EVENT_GFX_SAILOR:
            return MOVEMENT_TYPE_ROTATE_CLOCKWISE;
-           //return MOVEMENT_TYPE_RAISE_HAND_AND_JUMP;
+       case OBJ_EVENT_GFX_BEAUTY:
+           return MOVEMENT_TYPE_RAISE_HAND_AND_JUMP;
        case OBJ_EVENT_GFX_TUBER_M_SWIMMING:
        case OBJ_EVENT_GFX_SWIMMER_M:
        case OBJ_EVENT_GFX_SWIMMER_F:
            //return MOVEMENT_TYPE_RAISE_HAND_AND_SWIM;
            return MOVEMENT_TYPE_ROTATE_CLOCKWISE;
        default:
            //return MOVEMENT_TYPE_RAISE_HAND_AND_STOP;
            return MOVEMENT_TYPE_FACE_DOWN;
    }
```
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
