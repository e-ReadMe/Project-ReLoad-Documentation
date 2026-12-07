this tutorial will take you through how modes were implemented into the project. 

A big effort has been made to keep the project compatible with pokeemerald_expansion, so we can benefit from their hard work. because of this, instead of new moves being added, I've replaced existing moves. I've made a token effort to replace moves with similar ones (so for example, demi darts might replace absorb, because they both restore health) but this isn't really necessary. 

# important files
Moves Info - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/moves_info.h

This file is where move effects are described

constants/moves.h - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/include/constants/moves.h

This file is where moves are defined. This is the file that handles replacement of moves. 

# to add a new move (by overwriting an old move)
Let's say we're replacing the move rock throw, with comet hammer. 
in constants/moves.h
```
    //MOVE_ROCK_THROW = 88,
    MOVE_COMET_HAMMER = 88,// digimon move, replaces rock throw
```
