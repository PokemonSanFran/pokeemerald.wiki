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

## Refill

There are 30 blank parent quests for you to edit. 

### [`include/constants/quests.h`](https://github.com/PokemonSanFran/pokeemerald/tree/unbound-quest-menu/include/constants/quests.h)
```c
#define QUEST_29        28
#define QUEST_30        29
#define QUEST_INFINITY_STONES 30
#define QUEST_COUNT     (QUEST_INFINITY_STONES + 1)
```
Add a quest definition at the end of this list. You can name these whatever you want, like `QUEST_INFINITY_STONES`. These are the names you will use when you are scripting to refer to the quests. You will also need to update the value of QUEST\_COUNT to be your last quest in the list, +1.

### [`src/strings.c`](https://github.com/PokemonSanFran/pokeemerald/tree/unbound-quest-menu/src/strings.c)
```c
const u8 gText_SideQuestName_31[] = _("Endgame");
const u8 gText_SideQuestDesc_31[] =_("Help fix the balance of the universe!\nGather the Infinity Gems.");
const u8 gText_SideQuestDoneDesc_31[] = _("All in balance, as it should be.");
const u8 gText_SidequestMap31[] = _("New York City");
```
These are all of the strings being used for your quest. 

### [`include/strings.h`](https://github.com/PokemonSanFran/pokeemerald/tree/unbound-quest-menu/include/strings.h)
```c
extern const u8 gText_SideQuestName_31[];
extern const u8 gText_SideQuestDesc_31[];
extern const u8 gText_SideQuestDoneDesc_31[];
extern const u8 gText_SidequestMap31[];
```
You will also need to define them in the header file.

### [`src/quests.c`](https://github.com/PokemonSanFran/pokeemerald/tree/unbound-quest-menu/src/quests.c)
```c
side_quest(
      gText_SideQuestName_31, //side quest name string
      gText_SideQuestDesc_31, //side quest description string 
      gText_SideQuestDoneDesc_31, //side quest complete description string
      gText_SideQuestMap31, //side quest map string
      OBJ_EVENT_GFX_MAXIE, //quest sprite id
      OBJECT, //quest sprite type
      NULL, //subquest struct
      0 //number of subquest
),
```
Add a quest as the last member of the `sSideQuests` struct.

## Size 

## Using the Pokévial

## Scripting Commands

### Open Quest Menu
![Demo of QUEST\_MENU\_OPEN.](https://user-images.githubusercontent.com/77138753/178154612-cd3478c8-5550-4617-9a6f-f65686ae1ee9.png)

```c
openquestmenu
```
```c
questmenu QUEST_MENU_OPEN 0
```
Either of these will open the quest menu in-game.

### Set Start Menu Flag
![Demo of FLAG\_SYS\_QUEST\_MENU\_GET.](https://user-images.githubusercontent.com/77138753/178154605-20ef6c19-bb85-428c-9aff-d0bcb85b565f.png)

```c
setflag FLAG_SYS_QUEST_MENU_GET
```
When this flag is set, the option to look at Quest Menu will be added to the Start Menu.

### Change State 
![Demo of SET\_STATE functionality.](https://user-images.githubusercontent.com/77138753/178154598-09fe8d98-cf5d-4f93-8ac2-293ac3890661.png)

```c
questmenu QUEST_MENU_SET_ACTIVE QUEST_INFINITY_STONES
subquestmenu QUEST_MENU_COMPLETE_QUEST, QUEST_INFINITY_STONES, SUB_QUEST_3

questmenu QUEST_MENU_SET_REWARD QUEST_1 

questmenu QUEST_MENU_COMPLETE_QUEST QUEST_2 
openquestmenu
```
Set `QUEST_INFINITY_STONES`'s state to active, `SUB_QUEST_3` of `QUEST_INFINITY_STONES` to Complete, `QUEST_1`'s state to Reward, and `QUEST_2`'s state to Complete, and then open the menu.

### Announce State Change
![Demo of startquest / completequest functionality.](https://user-images.githubusercontent.com/77138753/183271050-5bf514bb-8304-4b29-88fa-5df70ae4f78a.png)

```c
openquestmenu
startquest QUEST_INFINITY_STONES
openquestmenu
completequest QUEST_INFINITY_STONES
openquestmenu
end
```
Open the quest menu, set `QUEST_INFINITY_STONES`'s state to active & announce the player of this change. Open the quest menu, set `QUEST_INFINITY_STONES`'s state to complete & announce this change, open the quest menu. These do not exist for quest states, but can easily be added.

### Check State
![Demo of CHECK\_STATE functionality.](https://user-images.githubusercontent.com/77138753/178154600-a862c949-ffa9-4e6c-b0d4-930db20bc096.png)

```c
    setflag FLAG_SYS_QUEST_MENU_GET
    questmenu QUEST_MENU_COMPLETE_QUEST QUEST_INFINITY_STONES
    questmenu QUEST_MENU_CHECK_COMPLETE QUEST_INFINITY_STONES
    msgbox QuestState, MSGBOX_SIGN
    goto_if_eq VAR_RESULT, TRUE, CelebrateEndgame
    end

CelebrateEndgame::
    special DoDomeConfetti
    return
```
If `QUEST_INFINITY_STONES` is completed,`gSpecialVar_Result` / `VAR_RESULT` will return true. If not, will return false. This also works for `QUEST_MENU_CHECK_INACTIVE`, `QUEST_MENU_CHECK_ACTIVE`, and `QUEST_MENU_CHECK_REWARD`.

In this example, set `QUEST_INFINITY_STONES`'s state to complete, check to see if `QUEST_INFINITY_STONES` has the complete state, and if so, shower confetti.

#### Extra Macros
This branch also comes with a series of macros to provide similar functionality but with shortcuts for easier scripting. They are as follows:

* `returnqueststate`

* `goto_if_quest_inactive`
* `goto_if_quest_active`
* `goto_if_quest_reward`
* `goto_if_quest_complete`

* `goto_if_quest_not_inactive`
* `goto_if_quest_not_active`
* `goto_if_quest_not_reward`
* `goto_if_quest_not_complete`

* `call_if_quest_inactive`
* `call_if_quest_active`
* `call_if_quest_reward`
* `call_if_quest_complete`

* `call_if_quest_not_inactive`
* `call_if_quest_not_active`
* `call_if_quest_not_reward`
* `call_if_quest_not_complete`

The above example can be performed in a number of different ways using these macros.

```c
    questmenu QUEST_MENU_COMPLETE_QUEST QUEST_INFINITY_STONES
    goto_if_quest_complete QUEST_INFINITY_STONES, CelebrateEndgame
```

```c
    questmenu QUEST_MENU_COMPLETE_QUEST QUEST_INFINITY_STONES
    goto_if_quest_not_reward QUEST_INFINITY_STONES, CelebrateEndgame
```

```c
    questmenu QUEST_MENU_COMPLETE_QUEST QUEST_INFINITY_STONES
    call_if_quest_not_reward QUEST_INFINITY_STONES, CelebrateEndgame
```

```c
    questmenu QUEST_MENU_COMPLETE_QUEST,QUEST_INFINITY_STONES
    returnqueststate QUEST_INFINITY_STONES

    switch VAR_RESULT
	case 3, DoSomethingElse
	case 4, CelebrateEndgame
    //case 1: inactive state
    //case 2: active state
    //case 3: reward state
    //case 4: complete state
```

#### Check Subquest State 

```c
    subquestmenu QUEST_MENU_CHECK_COMPLETE, QUEST_INFINITY_STONES, SUB_QUEST_3
```
This can also be used to check the completion of subquests.

### Buffer Quest Name
![Demo of BUFFER\_QUEST\_NAME functionality.](https://user-images.githubusercontent.com/77138753/178154597-d2286aa0-8bb5-4063-8e57-47ed031adb7e.png)

```c
    questmenu QUEST_MENU_BUFFER_QUEST_NAME QUEST_INFINITY_STONES
    msgbox QuestName MSGBOX_SIGN

QuestName: .string "{STR_VAR_1}$"
```
Store the name of `QUEST_INFINITY_STONES` in `gStringVar1` / `{STR_VAR_1}`, or the `QUEST_INFINITY_STONES` sub quest 3's name.

In this example, buffer the name of `QUEST_QUEST_INFINITY_STONES`. This buffer is then called when displaying a sign message box.

#### Buffer Subquest Name
```c
    subquestmenu QUEST_MENU_BUFFER_QUEST_NAME QUEST_INFINITY_STONES SUB_QUEST_3
    msgbox QuestName MSGBOX_SIGN

QuestName: .string "{STR_VAR_1}$"
```
This can also be used for subquests.

### Unlock Quest
```c
questmenu QUEST_MENU_UNLOCK_QUEST QUEST_QUEST_INFINITY_STONES
```
Set `QUEST_INFINITY_STONES`'s state to unlocked. There is no reason for this ever to be used because it will happen automatically when applying to any other state.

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
