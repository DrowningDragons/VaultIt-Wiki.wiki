# C++ Third-Party Character Class Integration
# INCOMPLETE

## Read First

### Are you using MoveIt?

_If you are using `MoveIt!` then grab the `MIVIBridge` plugin [from here](https://comingsoon)_

_If you are using `MIVIBridge` you must add both `VaultIt` and `MoveIt` plugins to your project, it does not include either and requires both_

_Only continue if there is an additional plugin you are integrating with, otherwise the `MIVIBridge` plugin does all of this for you_

_If continuing, then replace `VI` prefixes with `MIVI`_

_**Warning**: This tutorial can not cover third-party integration with `MoveIt!` (only with `VaultIt!`); that can become very advanced because most plugins are simply not built to be extended (even though `MoveIt!` is)_

### Who this tutorial is for

_If you have a plugin that gives you a character in C++ already, that you want to provide VaultIt functionality to, then this tutorial is for you_

_You can not do this in Blueprint, it is only accessible via C++_

_You will need to know how to extend classes in C++ at minimum and build your project, if you are unable to do this and unwilling to learn first then you will be unable to integrate pre-existing characters_

### Class names

_Class names are provided as an example using UE convention, you can use your own_

### Potential integration issues

_This tutorial cannot factor in any unique edge cases for your plugin/character - not without the formation of psychic powers ;)_

_If you get stuck, the `#vaultit-integration` [Discord channel](https://discord.gg/rk3VRYv) is available to you but there is no direct developer support for this, however there is a growing 550+ member community who may know the issue_

***

## Part 1 (`MyVICharacterBase`)

_This is a one time reminder that if using `MIVIBridge` the class name becomes `AMyMIVICharacterBase` extending from `AMIVICharacterBase`_

1. In your `<ProjectName>.Build.cs` add `"VaultIt"` and `"VIMotionWarping"` to your `PublicDependencyModuleNames`. You will also need to add your C++ plugin with the custom character class to this
    * If using MoveIt, download the `MIVIBridge` plugin [found here](https://comingsoon) and add `"MIVIBridge"` to the `PublicDependencyModuleNames` also
1. Make a new class (MyVICharacterBase.h and MyVICharacterBase.cpp), it can be empty or inherit from pretty much anything because you're going to replace all the content anyway
1. Copy all of the code from `VICharacterBase` into the .h and .cpp files and rename (don't refactor) `AVICharacterBase` to `AMyVICharacterBase` by doing a search/replace in the current document `VICharacterBase` -> `MyVICharacterBase` for both the .h and .cpp
    * Omitting the `A` prefix means it will get the generated include also
1. Replace `VAULTIT_API` with `<YOURPROJECTNAME>_API`
1. Replace `public ACharacter` with `public AMyCustomCharacter` (using your actual custom character's class name)
    * Remove `#include "GameFramework/Character.h"` and replace it with the include for your custom character
1. Build and Test.

### Build Succeeded

You now have an abstract shell that can either be a blueprint base for non-performant vaulting, or better yet, a C++ base to continue implementing to get performant vaulting.

### Build Failed

If you get stuck then [join the Discord and ask for help](https://discord.gg/rk3VRYv).

## Part 2 (`MyVICharacterAbilityBase`)

_Terminology: `ASC` == `AbilitySystemComponent`_

This is the part where we provide the `UVIAbilitySystemComponent` as well as a helpful feature (changing replication mode in blueprint, allowing you to set AI replication mode to `Minimal` instead of `Mixed`)

1. Create `MyVICharacterAbilityBase` inheriting from `MyVICharacterBase`
1. Select your Pathway:
    * `Pathway A`: The character class you're inheriting from has a custom ASC (it uses one that extends `UAbilitySystemComponent`)
    * `Pathway B`: The character class you're inheriting from already has an ASC (it uses `UAbilitySystemComponent`)
    * `Pathway C`: The character class you're inheriting from does not have an ASC

### Pathway A (Extending custom ASC)

1. Double check you are using the correct Pathway! This is vital
1. Create `MyVIAbilitySystemComponent`, it does not matter what it inherits from because you will replace it as with `Part 1`
1. 

### Pathway B (Replacing ASC with VaultIt's)

1. Double check you are using the correct Pathway! This is vital

### Pathway C (Adding VaultIt ASC to your character)