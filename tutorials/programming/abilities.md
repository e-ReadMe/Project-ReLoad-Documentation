This document will talk you through how i added new abilities, and modified existing ones

Important files:
- src/data/abilities.h - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/abilities.h
- include/constants/abilities.h - https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/include/constants/abilities.h

# new abilities
*in ```src/data/abilities.h```*

1 - add your new entry for your ability. 
```
    [ABILITY_ANCIENT_WARRIOR] =
    {
        .name = _("Ancient_Warrior"),
        .description = COMPOUND_STRING("Boosts NULL moves"),
        .aiRating = 8,
    },
```

*in ```include/constants/abilities.h```*


2 - Add the ability name to the list, near the bottom. At time of writing, the Ancient Warrior ability is number 320, and the other abilities are numbered as ```ABILITY_ANCIENT_WARRIER + 1``` etc. This should mean that only Ancient Warrior needs updating, should new abilities be added to pokeemerald_expansion. 
```
//boost all attacks of X type
    ABILITY_ANCIENT_WARRIOR = 320,
    ABILITY_VIRUS_BUSTER = ABILITY_ANCIENT_WARRIOR + 1,
```

3 - Add custom code. In this instance, we want to boost damage for your side of the field, so we go to NOT FINISHED

# modified existing ones
*In src/data/abilities.h,* 

1 - find the ability you want to overwrite, and comment it out. This can be done with double slashes (//) but its better to do it with ctrl+/ to make commented out code blocks like ```/* code here */```

Example:
```
    //[ABILITY_STURDY] =
    //{
    //    .name = _("Sturdy"),
    //    .description = COMPOUND_STRING("Negates 1-hit KO attacks."),
    //    .aiRating = 6,
    //    .breakable = TRUE,
    //},
```
2 - add a new entry for your new ability. I've added these to the bottom of the list, but I dont think it matters
```
    [ABILITY_BABY_PROOF] =
    {
        .name = _("Baby Proof"),
        .description = COMPOUND_STRING("Survives OHKO's with 1 HP."),
        .aiRating = 0,
    },
```
*In include/constants/abilities.h,*

3 - comment out your old ability, and immediately replace it with your new ability. I typically add a comment explaining this too. 
```
    ABILITY_BATTLE_ARMOR = 4,
    //ABILITY_STURDY = 5,
    ABILITY_BABY_PROOF = 5, // Replaces Sturdy
    ABILITY_DAMP = 6,
```
4 - add the alias code to the bottom of that file. This makes it so that every instance of that originally ability still works, but is treated as the new ability instead. Now, Baby Proof works exactly like Sturdy did. Sturdy also works, and I don't to create any new code for Baby Proof (no "if ability is Sturdy OR Baby Proof"). Any pokemon with Sturdy will instead have Baby Proof now. 
```
//variants on existing abilities. these just overwrite existing abilities. for convenience, they take the number spot of the ability they replace. 
#define ABILITY_STURDY ABILITY_BABY_PROOF
#define ABILITY_RUN_AWAY ABILITY_TACTICAL_RETREAT
```
