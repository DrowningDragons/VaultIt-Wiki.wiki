# This doesn't exist yet
## These are just my notes

_**Tutorial Level: `Beginner`**_

_**Note:** You must complete this_

***

1. If you do not already have a blueprint prepared from any of the previous tutorials:
    * Create a blueprint based on your C++ character class that has been properly setup previously, OR
    * Create a blueprint based on `VICharacter`, OR
    * Duplicate one of the existing blueprints from the `VaultIt Content` folder
1. Make sure your skeletal mesh has LODs
    * These are used for considerable performance gains by disabling cosmetic systems at a distance that do traces
    * By default FBIK is not used above LOD level 2
        * [Learn about LODs with VaultIt! here](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/Performance-&-Optimization)
        * UE4 has amazing skeletal mesh auto LOD tools; use them!
        * LOD `0`, `1`, `2` == 3 LODs is what `VaultIt!` expects by default, but you can of course change it (in either direction)

Note to self: Retargeting Prep