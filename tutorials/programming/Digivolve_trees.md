Digivolution is handled by a seperate file and menu. It is not triggered like normal evolution. But this does mean that you still can use normal evoluiont (e.g. to trigger mistake evos).

# important files
[Digivolution.h](https://github.com/e-ReadMe/pokeemerald-expansion_Project_ReLoad/blob/master/src/data/pokemon/digivolution.h)
this is the main file the does all the work. 


# understanding the digivolution.h code
let's look at an example:
```
//SPECIES_CAPRIMON
static const struct Digivolution sCaprimonDigivolveTable[] = {
//  HP Atk Def SA SD Spd
    {0, 24, 0, 0, 0, 0, SPECIES_TOYAGUMON}, // 8/14/17
    {0, 0, 26, 0, 0, 0, SPECIES_HAGURUMON}, // 9/15/19
    {0, 0, 30, 0, 20, 0, SPECIES_KOKUWAMON}, // 11/18/26
    {0, 35, 0, 0, 0, 0, SPECIES_CLEARAGUMON}, // 13/21/27 a bit harder to reach than toyagumon
    #if digi_2000
    {0, 0, 37, 0, 0, 0, SPECIES_SOLARMON}, // 13/23/29 a bit harder to reach than hagurumon
    {60, 40, 0, 0, 0, 0, SPECIES_PHASCOMON}, // 18/25/31
    {0, 45, 0, 0, 0, 0, SPECIES_CLEARAGUMONBLACK}, // 17/28/35 bit harder again than clearagumon
    #endif
    {0, 0, 0, 0, 0, 0, SPECIES_CHOROMON}, // devolution. Keep as the last spot
    DIGIVOLUTION_END
};
```
