# About `Project ReLoad`

**`Project ReLoad`** is a GBA ROM hack base that builds upon the Pokemerald-Expansion with the goal of becoming a foundation for making Digimon rom hacks. The goals of the project are as follows:
- Compaitibility with the base Pokememerald-Expansion to ensure that merges can still take place and Project ReLoad can take advantage of the continued improvments by that team.
- Digimon species are implemented
- Common mechanics of digimon games are implemented and incorproated into the Pokemon engine
- Custom art and sound is created and/or adapted from official Digimon media

Everything in the below list should be considered permanently in progress, even if it is ticked. Very few features will be finalized, as the constant addition of new digimon will increase the scope. Thefore:
- 🗹 indicates a feature is fully or partially implemented; the method is known and relatively finalized, and only requires being entered. e.g. data entry
- ☐ no progress has been made, either because we haven't worked out the code yet, or it is known but implementation hasn't started yet. 

# ✍️ Compatibility

Compatibility with Pokeemerald-Expansion should be maintained for as long as possible. Additions should be made in a way that prevents code conflicts, while achieving the other goals. Currently that makes use of subfolders for digimon species information, overwriting Pokemon-equivalents, and using #define functions to ensure compatibility
For example, this mod incorporates new types such as Insect, Plant, Filth and Light. Using a #define function we can tell the code to overwrite the Pokemon types of Bug, Grass, Poison and Psychic with these new types, without having to modify other existing code, and preserving compatibility.
This is the primary goal of this project, as all other goals should be implemented with this in mind. 


# 🦖 Digimon Species
The eventual goal is to incorporate all digimon species into the mod. Digimon have been organized into time eras, and then via evolution stage and then alphabetically. For the purposes of this project, stage VI and above digimon are grouped. 

- 🗹 Digimon are defined according to their translated names, as determined by one of our leads. This will often, but not always, be consistent with [Wikimon](https://wikimon.net/). Digimon's 'dub names' are also defined, and will be consistent with the current English translation used by the TCG. Both are defined in the species info for future-proofing
- 🗹 [custom font characters](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/tree/master/graphics/fonts) to allow extremely long character names. note these are prone to breaking if the main assembly implements new custom fonts, requiring them to be reassigned
- 🗹 All attacks will be 'digimon attacks' with no pokemon moves remaining, unless they coincidentally share both a name, such as [Splash](https://www.grindosaur.com/en/games/digimon-world-next-order/moves/splash) and [Splash](https://bulbapedia.bulbagarden.net/wiki/Splash_(move)).
- ☐ custom attack animations. 
- 🗹 a branching evolution tree. Players can use a Digivice menu to evolve their digimon into one of several options, provided they meet stat requirements. Upon evolution they will learn a 'signature attack' which is otherwise treated as a normal move. Digimon can also revert to previous stages via this menu.
- 🗹 Custom abilities, either adapted from other [media](https://www.grindosaur.com/en/games/digimon-story-cyber-sleuth/support-skills) or invented. 

**Goals**
- ☐ Remaining digimon implemented
- ☐ death evolution (e.g. Angemon -> Devimon or MetalGreymon -> Koromon). 
- ☐ failure evolution (e.g. Agumon -> Numemon via level up with low friendship. Supported by friendship reduction effect on items) 
- ☐ other evolution methods (e.g. Jogress) 
- ☐ Game start settings toggle to allow the player to select between Sub and Dub names.

# 🖥️ Digimon Game Mechanics
Currently this functionality is partially developed
- 🗹 Branching digivolution tree via digivice menu, with stat requirements for evolution. 
- 🗹 all battles are double battles by default
- 🗹 Digimon start off as custom eggs 
- 🗹 if the player encounters a stage 1, the game dynamically initiates a safari style catching mode, where the player cannot use Digimon, only throw balls. 
- 🗹 Respawning building materials can be found on maps, which can be used to upgrade buildings

<img width="477" height="314" alt="hatchanegg" src="https://github.com/user-attachments/assets/d0cc48ee-9eb2-4497-a8c2-b29a87fd7994" />



# 🎨 Art and sound
- 🗹 front and back sprites for battles. Ideally these would be custom, but can default to [DIM style](https://humulos.com/digimon/vbdm/) sprites if available. Ideally back sprites would be different from front sprites, and front sprites would be animated, but this isn't present in placeholders.
- 🗹 Party sprites. These should be adapted from the [pendulum style](https://humulos.com/digimon/penc/list/) sprites, and use a custom set of party [pallets](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/tree/master/graphics/pokemon/icon_palettes) which better match the colours used in this style. 
- 🗹 Overworld digimon follower sprites. These will need to be custom, and will also be used for NPC overworld characters 
- ☐ NPC overworld characters and battle sprites
- ☐ Digimon-ified assets, e.g. buildings, bag, UI
- 🗹 custom start menu
- 🗹 digimon items
- 🗹 player character overworld design
- ☐ Battle backgrounds
- ☐ battle sprites for player and opposing trainers
- ☐ portraits for each digimon when talking to overworld characters or following digimon.
- ☐ replace pokemon cries with digimon cries from [the ps1 Digimon World](https://sounds.spriters-resource.com/playstation/digimonworld/)
- 

**Things to implement** 
- ☐ Quest type - Recruitment of NPCs to unlock new buildings
- ☐ Quest type - NPCs that enable specific evolutions
- ☐ Quest type - gym for grinding stats to reach evolution requirements
- ☐ Quest type - gathering generic materials to upgrade buildings
- ☐ Training gym for grinding stats via simple micro games
- ☐ [unbound quest menu](https://www.pokecommunity.com/threads/unbound-quest-menu.477500/)

**Relevant files** 
- [the 97-99 species list](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/pokemon/species_info/digi_1997_1999.h) for species basic info
- [the 97-99 graphics folder](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/tree/master/graphics/pokemon/digimon/1997_1999)  for digimon battle and overworld sprites
- [the digivolutions file](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/pokemon/digivolution.h) for the tree and species' digivolution requirement
- [the regular moves page](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/moves_info.h) for custom attack effects, and [the move constants page](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/include/constants/moves.h) for a list of moves, organized by type and power.
- [The ability list](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/abilities.h) for all abilities.

**Custom tools**
- [Textbox sim](https://e-readme.github.io/Digimon-textbox-sim/) to help with planning text and dialogue
- [species tool](https://e-readme.github.io/digimon-species-tool/) to help churn through species info. Meant to be used in tandem with the python-generated placeholder species docs
- [Digivolution and stat helper](https://github.com/e-ReadMe/digi_stat_designer/tree/main) to help create stat thresholds for digivolution targets



# About `pokeemerald-expansion`

![Gif that shows debugging functionality that is unique to pokeemerald-expansion such as rerolling Trainer ID, Cheat Start, PC from Debug Menu, Debug PC Fill, Pokémon Sprite Visualizer, Debug Warp to Map, and Battle Debug Menu](https://github.com/user-attachments/assets/cf9dfbee-4c6b-4bca-8e0a-07f116ef891c) ![Gif that shows overworld functionality that is unique to pokeemerald-expansion such as indoor running, BW2 style map popups, overworld followers, DNA Splicers, Gen 1 style fishing, OW Item descriptions, Quick Run from Battle, Use Last Ball, Wild Double Battles, and Catch from EXP](https://github.com/user-attachments/assets/383af243-0904-4d41-bced-721492fbc48e) ![Gif that shows off a number of modern Pokémon battle mechanics happening in the pokeemerald-expansion engine: 2 vs 1 battles, modern Pokémon, items, moves, abilities, fully customizable opponents and partners, Trainer Slides, and generational gimmicks](https://github.com/user-attachments/assets/50c576bc-415e-4d66-a38f-ad712f3316be)

<!-- If you want to re-record or change these gifs, here are some notes that I used: https://files.catbox.moe/05001g.md -->

**`pokeemerald-expansion`** is a GBA ROM hack base that equips developers with a comprehensive toolkit for creating Pokémon ROM hacks. **`pokeemerald-expansion`** is built on top of [pret's `pokeemerald`](https://github.com/pret/pokeemerald) decompilation project. **It is not a playable Pokémon game on its own.**

# [Features](FEATURES.md)

**`pokeemerald-expansion`** offers hundreds of features from various [core series Pokémon games](https://bulbapedia.bulbagarden.net/wiki/Core_series), along with popular quality-of-life enhancements designed to streamline development and improve the player experience. A full list of those features can be found in [`FEATURES.md`](FEATURES.md).

# [Credits](CREDITS.md)

 [![](https://img.shields.io/github/all-contributors/rh-hideout/pokeemerald-expansion/upcoming)](CREDITS.md)

If you use **`pokeemerald-expansion`**, please credit **RHH (Rom Hacking Hideout)**. Optionally, include the version number for clarity.

```
Based off RHH's pokeemerald-expansion 1.17.2 https://github.com/rh-hideout/pokeemerald-expansion/
```

Please consider [crediting all contributors](CREDITS.md) involved in the project!

# Choosing `pokeemerald` or **`pokeemerald-expansion`**

- **`pokeemerald-expansion`** supports multiplayer functionality with other games built on **`pokeemerald-expansion`**. It is not compatible with official Pokémon games.
- If compatibility with official games is important, use [`pokeemerald`](https://github.com/pret/pokeemerald). Otherwise, we recommend using **`pokeemerald-expansion`**.
- **`pokeemerald-expansion`** incorporates regular updates from `pokeemerald`, including bug fixes and documentation improvements.

# [Getting Started](INSTALL.md)

❗❗ **Important**: Do not use GitHub's "Download Zip" option as it will not include commit history. This is necessary if you want to update or merge other feature branches.

If you're new to git and GitHub, [Team Aqua's Asset Repo](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/) has a [guide to forking and cloning the repository](https://github.com/Pawkkie/Team-Aquas-Asset-Repo/wiki/The-Basics-of-GitHub). Then you can follow one of the following guides:

## 📥 [Installing **`pokeemerald-expansion`**](INSTALL.md)
## 🏗️ [Building **`pokeemerald-expansion`**](INSTALL.md#Building-pokeemerald-expansion)
## 🚚 [Migrating from **`pokeemerald`**](INSTALL.md#Migrating-from-pokeemerald)
## 🚀 [Updating **`pokeemerald-expansion`**](INSTALL.md#Updating-pokeemerald-expansion)

# [Documentation](https://rh-hideout.github.io/pokeemerald-expansion/)

For detailed documentation, visit the [pokeemerald-expansion documentation page](https://rh-hideout.github.io/pokeemerald-expansion/).

# [Contributions](CONTRIBUTING.md)
If you are looking to [report a bug](CONTRIBUTING.md#Bug-Report), [open a pull request](CONTRIBUTING.md#Pull-Requests), or [request a feature](CONTRIBUTING.md#Feature-Request), our [`CONTRIBUTING.md`](CONTRIBUTING.md) has guides for each.

# [Community](https://discord.gg/6CzjAG6GZk)

[![](https://dcbadge.limes.pink/api/server/6CzjAG6GZk)](https://discord.gg/6CzjAG6GZk)

Our community uses the [ROM Hacking Hideout (RHH) Discord server](https://discord.gg/6CzjAG6GZk) to communicate and organize. Most of our discussions take place there, and we welcome anybody to join us!


# Art

## sprites
//contents :
//stage 1 -----------------
BOTAMON
- [ ] Art
  - [x] Front Sprite
  - [x] Back Sprite
  - [ ] Party Sprite
  - [x] Overworld 
  - [x] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BUBBMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CHOROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MOKUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
NYOKIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PITCHMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
POYOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PUNIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
YUKIMIBOTAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
YURAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ZURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
//stage 2 -----------------
CAPRIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KODOKUGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KOROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MOCHIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
- [ ] Mugshot
NYAROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PAGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PETITMERAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PUKAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PYOKOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TANEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TOKOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TSUNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
//stage 3 -----------------
AGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
YUKIAGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BAKUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BETAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MODOKIBETAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CANDMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CHUUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ELECMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
FLORAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GABUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PSYCHEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GANIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GAZIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GIZAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GOBLIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SHAMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SNOWGOBLIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GOMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GOTSUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HAGURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KOKUWAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KUNEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DOKUNEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MUSHMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OTAMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PALMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ALRAUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PATAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TSUKAIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PENMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MUCHOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PICODEVIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PIYOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PLOTMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SHAKOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TENTOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TOYAGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CLEARAGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BUN
//stage 4 -------------------------------
AIRDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ANGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PIDMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BAKEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SOULMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BIRDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SABERDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CENTARUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CLOCKMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
COELAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CYCLOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DARKTYRANNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DELTAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DEVIDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DEVIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ICEDEVIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DOKUGUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DRIMOGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
NISEDRIMOGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
EBIDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
EVILMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
FLARELIZARMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DARKLIZARMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
FLYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GARURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GURURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GEKOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GESOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GOKIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GOLEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GORIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GREYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GUARDROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HANUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ICEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
IGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
IKKAKUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KABUTERIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KARATUKINUMEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KIWIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KOKATORIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
AKATORIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KUWAGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
LEOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MECHANORIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MERAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MINOTAURMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MOJYAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
JUNGLEMOJYAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetOCHROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MUSYAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
NANIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
NUMEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GEREMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OCTOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OGREMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
FUGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HYOGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
RAREMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
REVOLMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
RUKAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SEADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SHELLMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MORISHELLMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SNIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
STARMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SUKAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PLATINUMSUKAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TAILMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TANKMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
THUNDERBALLMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TOGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TORTOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TUSKMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TYRANNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
UNIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SHIMAUNIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VEEDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VEGIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ZASSOUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
REDVEGIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WHAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset_ADULT
WIZARMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WOODMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
YANMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SANDYANMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
YUKIDARUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TSUCHIDARUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
//stage 5 ------------------------------------------
AEROVEEDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ANDROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ANGEWOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ANOMALOCARIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ASURAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ATLURKABUTERIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetR
ATLURKABUTERIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetB
BIGMAMEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BLOSSOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BLUEMERAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BRACHIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CHIMAIRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
CYBERDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DAGOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DEATHMERAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DELUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DIGITAMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ETEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
EXTYRANNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GARUDAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GERBEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GIGADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GIROMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TEKKAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HANGYOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HOLYANGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
INSEKIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
JYAGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
JYUREIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KNIGHTMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
LADYDEVIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
LILIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MAMEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MAMMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MARINEDEVIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MASTERTYRANNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MEGADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MEGASEADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WARUSEADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALGREYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALGREYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetV
METALMAMEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALTYRANNOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetZAEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MUMMYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
NANOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OKUWAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OROCHIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PANJYAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PARROTMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PHANTOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PICCOLOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PUMPMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SKULLGREYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SKULLSATAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TONOSAMAGEKOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
TRICERAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VADERMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VAMDEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VERMILIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WARUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] LearnsetZAEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WEREGARURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WHAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset_PERFECT
ZUDOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
//stage 6 and above ----------------------------------------
APOCALYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BABAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
BOLTMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DEVITAMAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
DIABLOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GODDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
GRIFFOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HERAKLEKABUTERIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HOLYDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
HOUOUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
JIJIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
KINGETEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MARINEANGEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALETEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALGARURUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
METALSEADRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MILLENNIUMMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
MUGENDRAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
OMEGAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PIEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PINOCCHIMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PLESIOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
PUKUMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ROSEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SABERLEOMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
SKULLMAMMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
VENOMVAMDEMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
WARGREYMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
ZANBAMON
- [ ] Art
  - [ ] Front Sprite
  - [ ] Back Sprite
  - [ ] Party Sprite
  - [ ] Overworld 
  - [ ] Mugshot
- [ ] Sound
  - [ ] Cries
- [ ] Stats
  - [ ] Base Stats
  - [ ] Evolution Tree
  - [ ] Learnset
