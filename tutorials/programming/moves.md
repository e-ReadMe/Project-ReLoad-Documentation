this tutorial will take you through how modes were implemented into the project. 

A big effort has been made to keep the project compatible with pokeemerald_expansion, so we can benefit from their hard work. because of this, instead of new moves being added, I've replaced existing moves. I've made a token effort to replace moves with similar ones (so for example, demi darts might replace absorb, because they both restore health) but this isn't really necessary. 

# important files
Moves Info - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/moves_info.h

This file is where move effects are described

constants/moves.h - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/include/constants/moves.h

This file is where moves are defined. This is the file that handles replacement of moves. 

# to add a new move (by overwriting an old move)
Let's say we're replacing the move rock throw, with comet hammer. 

## step 1, in constants/moves.h, 
comment-out the move we're replacing, and add the new move in its place. The project can get confused, and be confusing, if hundreds of new entries are added. so this is easier. 
```
    //MOVE_ROCK_THROW = 88,
    MOVE_COMET_HAMMER = 88,// digimon move, replaces rock throw
```
## step 2
Head down to the bottom, and add the alias code. I've organized this mostly by type, then power and effect, but that's just for organisational purposes. 
```
//--------beast------------------------------
#define MOVE_ROCK_THROW MOVE_COMET_HAMMER			//40 power physical move
```

# the actual code for what the move does

## step 3: in src/data/move_info, 
comment out the code for the move your overwriting. this can be done with // but its better to select the whole block and use ```Ctrl + /``` to add the multi-line comment block code. like 
```
/*
code here
*/
```
This is better because if the main pokeemerald_expansion updates that move, any line with // will be a conflict that needs to be manually resolved. so this just produces less conflicts and makes keeping in sync with the main project easier. 

## step 4
go down to the bottom of that same file and add the move data. The order doesn't matter, but try to keep it in roughly the same order as listed at the bottom of moves.h, just for organisational sake. 

```

    [MOVE_COMET_HAMMER] =
    {
        .name = COMPOUND_STRING("Comet Hammer"),
        .description = COMPOUND_STRING(
            "A move that sounds tough,\n"
            "but it doesn't do much."),
        .effect = EFFECT_HIT,
        .power = 40,
        .type = TYPE_BEAST,
        .accuracy = 100,
        .pp = 15,
        .target = TARGET_SELECTED,
        .priority = 0,
        .category = DAMAGE_CATEGORY_PHYSICAL,
        .battleAnimScript = gBattleAnimMove_RockThrow,
    },
```
## some notes
- Contest move data is removed. They'll default to a placeholder effect. The menu will be removed eventually.
- use the [box text tool](https://e-readme.github.io/Digimon-textbox-sim/) to help make sure your description will fit
