# C++ Character Class Integration
# Does not exist yet
## These are my notes

## Important

_If you have a plugin that gives you a character in C++ already, that you want to provide VaultIt functionality to, then this tutorial is for you._

_You can not do this in Blueprint, it is only accessible via C++_

***

_If you are using MoveIt then use the `MIVIBridge` plugin and use the `MIVI` versions of the `VI` classes instead, you don't need this tutorial, you need 
[this tutorial](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/MoveIt-Integration)._

***

_Class names are provided as an example using UE convention, you can use your own_

***

_This tutorial cannot factor in any unique edge cases for your plugin_

## Part 1 (`MyVICharacterBase`)

1. In your `<ProjectName>.Build.cs` add `"VaultIt"` and `"VIMotionWarping"` to your `PublicDependencyModuleNames`. You will also need to add your C++ plugin with the custom character class to this.
1. Make a new class (MyVICharacterBase.h and MyVICharacterBase.cpp), it can be empty or inherit from pretty much anything because you're going to replace all the content anyway
1. Copy all of the code from `VICharacterBase` into the .h and .cpp files and rename (don't refactor) `AVICharacterBase` to `AMyVICharacterBase` by doing a search/replace in the current document `VICharacterBase` -> `MyVICharacterBase` for both the .h and .cpp
    * Omitting the `A` prefix means it will get the generated include also
1. Replace `VAULTIT_API` with `<PROJECTNAME>_API`
1. Build and Test.

### Build Succeeded

You now have an abstract shell that can either be a blueprint base for non-performant vaulting, or better yet, a C++ base to continue implementing to get performant vaulting.

### Build Failed

If you get stuck then [join the Discord and ask for help](https://discord.gg/rk3VRYv).

## Part 2 (`MyVICharacterAbilityBase`)

_Note: `ASC` = `AbilitySystemComponent`_

This is the part where we provide the `UVIAbilitySystemComponent` as well as a helpful feature (changing replication mode in blueprint, allowing you to set AI replication mode to `Minimal` instead of `Mixed`)

1. Create `MyVICharacterAbilityBase` inheriting from `MyVICharacterBase`
1. Select your Pathway:
    * `Pathway A`: The character class you're inheriting from has a custom ASC (it uses one that extends `UAbilitySystemComponent`)
    * `Pathway B`: The character class you're inheriting from already has an ASC (it uses `UAbilitySystemComponent`)
    * `Pathway C`: The character class you're inheriting from does not have an ASC

### Pathway A (Extending custom ASC)

1. Double check you are using the correct Pathway! This is vital
1. Extend the 

### Pathway B (Replacing ASC with VaultIt's)

1. Double check you are using the correct Pathway! This is vital

### Pathway C (Adding VaultIt ASC to your character)