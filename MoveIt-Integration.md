_**Tutorial Level: `Beginner`**_

_**Notes:** Precompiled binaries for UE4 are included so C++ is not required_

***

# What is MoveIt?

[You can learn about MoveIt here](https://www.unrealengine.com/marketplace/moveit-locomotion-system)

`VaultIt!` and `MoveIt!` are both standalone plugins, however they are also designed to optionally be used together and the plugin provided here at no cost will do the integration for you

# Tutorial

You must be on `MoveIt!` version 2.328 or higher

1. [Download the plugin here](comingsoon)
    * There are precompiled binaries for 4.26 and 4.27, if using any UE5 branches you need to handle that yourself
    * Make sure you get the correct binaries
        * If using UE5 EA, you need 4.26
        * If using UE5 Main, you need 4.27
1. Add `MIVIBridge`, `VaultIt!`, and `MoveIt!` to your project and they will enable on next load.
    * `MIVIBridge` can not provide `VaultIt!` or `MoveIt!` for you

* If you aren't doing the tutorial [C++ Character Integration (Optional)](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/CPP-Character-Integration) then you should already have a character working with `MoveIt!` before proceeding
* If you are doing the above tutorial, then you should have a character working with your custom class where `MoveIt!` is concerned after completing the above tutorial

To get `MoveIt!` setup [check out the MoveIt! wiki](https://github.com/DrowningDragons/MoveIt-Wiki/wiki)

# Blueprints
In the `MIVIBridge Content` folder you can find multiple blueprints you can duplicate into your project to use as a starting point