# C++ Third-Party Character Class Integration

_**Tutorial Level: `Advanced`**_

_**Notes:** C++ Only_

***

# Read First

## Are you using MoveIt?

_If you are using `MoveIt!` then [do this tutorial first](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/MoveIt-Integration)_

_Only continue if there is an additional plugin you are integrating with, otherwise the `MIVIBridge` plugin does all of this for you_

_If continuing, then replace `VI` prefixes with `MIVI`_

_**Warning**: This tutorial can not cover third-party integration with `MoveIt!` (only with `VaultIt!`); MoveIt integration can become very advanced because most plugins are simply not built to be extended even though `MoveIt!` is built specifically for it_

## Who this tutorial is for

_If you have a plugin that gives you a character in C++ already, that you want to provide VaultIt functionality to, then this tutorial is for you_

_You can not do this in Blueprint, it is only accessible via C++_

_You will need to know how to extend classes in C++ at minimum and build your project, if you are unable to do this and unwilling to learn first then you will be unable to integrate pre-existing characters_

## Class names

_Class names are provided as an example using UE convention, you can use your own_

## Potential integration issues

_This tutorial cannot factor in any unique edge cases for your plugin/character - not without the formation of psychic powers ;)_

_If you get stuck, the `#vaultit-integration` [Discord channel](https://discord.gg/rk3VRYv) is available to you but there is no direct developer support for this, however there is a growing 550+ member community who may know the issue_

***

# For Your Consideration

Even if you're not using MoveIt you could download the `MIVIBridge` plugin to see how I integrate the two plugins with each other and do the same for your plugin.

This tutorial creates three different characters to separate out the functionality, but once you're familiar with it, you could do it in a single character.

This tutorial also does the work inside the project but it is better suited to a plugin. It is simply easier to understand this way. If you do it in a plugin it keeps your project tidy and lets you re-use it in other projects easily.

# Part 1 (`MyVICharacterBase`)

_This is a one time reminder that if using `MIVIBridge` the class name becomes `AMyMIVICharacterBase` extending from `AMIVICharacterBase`_

1. In your `<ProjectName>.Build.cs` add `"VaultIt"`, `"VIMotionWarping"` and `"GameplayAbilities"` to your `PublicDependencyModuleNames`. You will also need to add your C++ plugin with the custom character class to this
    * If using MoveIt, download the `MIVIBridge` plugin [found here](https://comingsoon) and add `"MIVIBridge"` to the `PublicDependencyModuleNames` also
1. Make a new class (MyVICharacterBase.h and MyVICharacterBase.cpp), it can be empty or inherit from pretty much anything because you're going to replace all the content anyway
1. Copy the .h and .cpp from `VICharacterBase` to your `MyVICharacterBase`
1. Rename (don't refactor) `AVICharacterBase` to `AMyVICharacterBase` by doing a search/replace in the current document `VICharacterBase` -> `MyVICharacterBase` for both the .h and .cpp
    * Omitting the `A` prefix means it will get the generated include also
    * Ensure .cpp has correct include for the .h
1. Replace `VAULTIT_API` with `<YOURPROJECTNAME>_API`
1. Replace `public ACharacter` with `public AMyCustomCharacter` (using your actual custom character's class name)
    * Remove `#include "GameFramework/Character.h"` and replace it with the include for your custom character
1. Build and Test

## Build Succeeded

You now have an abstract shell that can provide a base for the next steps

## Build Failed

If you get stuck then [join the Discord and ask for help](https://discord.gg/rk3VRYv)

# Part 2 (`MyVICharacterAbilityBase`)

_Terminology: `ASC` == `AbilitySystemComponent`_

This is the part where we provide the `UVIAbilitySystemComponent` as well as a helpful feature (changing replication mode in blueprint, allowing you to set AI replication mode to `Minimal` instead of `Mixed`)

1. Do as you did for `Part 1` except copying from `VICharacterAbilityBase` to `MyVICharacterAbilityBase`
1. Select your Pathway:
    * `Pathway A`: The character class you're inheriting from has a custom ASC (it uses one that extends `UAbilitySystemComponent` eg. `AMyCustomAbilitySystemComponent`)
    * `Pathway B`: The character class you're inheriting from already has an ASC (it uses `UAbilitySystemComponent`)
    * `Pathway C`: The character class you're inheriting from does not have an ASC

## Pathway A (Extending custom ASC)

### Creating Custom ASC

1. Create `MyVIAbilitySystemComponent`, it does not matter what it inherits from because you will replace it similar to the character in `Part 1`
1. Copy the .h and .cpp from `UVIAbilitySystemComponent` to your `MyVIAbilitySystemComponent`
1. Rename (don't refactor) `UVIAbilitySystemComponent` to `UMyVIAbilitySystemComponent` by doing a search/replace in the current document `VIAbilitySystemComponent` -> `MyVIAbilitySystemComponent` for both the .h and .cpp
1. Replace `VAULTIT_API` with `<YOURPROJECTNAME>_API`
1. Replace `public UAbilitySystemComponent` with `public AMyCustomAbilitySystemComponent` (using your actual custom ASC's class name)
    * Remove `#include "AbilitySystemComponent.h"` and replace it with the include for your custom ASC
1. Proceed to `Pathway B`

## Pathway B (Replacing ASC with VaultIt's)

1. Remove `, public IAbilitySystemInterface` from your `MyVICharacterAbilityBase` since your custom character will already have this prior
1. Look at the .cpp for your custom character where it creates it's ASC, it will be in the constructor and look like `AbilitySystemComponent = CreateDefaultSubobject<UAbilitySystemComponent>(TEXT("ASC"))`
    * It may not be using the property named AbilitySystemComponent
    * If coming from `Pathway A` it wont be using `UAbilitySystemComponent` but the class derived from it
    * You are looking for what I typed as `TEXT("ASC")`
1. Remove everything, except the final line, from the `MyVICharacterAbilityBase` .cpp constructor and add:
    * `AbilitySystem = Cast<UVIAbilitySystemComponent>(GetAbilitySystemComponent());`
    * `AbilitySystemReplicationMode = (AbilitySystem ) ? AbilitySystem ->ReplicationMode : EGameplayEffectReplicationMode::Mixed;`
    * The final line should be `AbilitySystemReplicationMode = (EVIGameplayEffectReplicationMode)(uint8)AbilitySystem->ReplicationMode;`
        * If the editor crashes on this line, then something has gone wrong in the "Pathway" part of this tutorial likely resulting in the incorrect ASC being used (can optionally add null checking)
1. Replace `Super(OI)` with the following, and replacing my class names with your own:
    * `Super(OI.SetDefaultSubobjectClass<UMyVIAbilitySystemComponent>(TEXT("ASC")))`
        * `UMyVIAbilitySystemComponent` is your custom ASC
        * `TEXT("ASC"))` is what we searched for in the previous step (we need to use the same name so it knows what component we're replacing)
        * This is the code that actually changes what ASC is being used
1. Change `GetAbilitySystemComponent()` definition from `return AbilitySystem;` to: `return (AbilitySystem != nullptr) ? AbilitySystem : Super::GetAbilitySystemComponent()`;
    * This ensures the constructor's Cast actually succeeds by casting the super class' ASC instead of a nullptr
1. Build and Test
    * If it failed with an error about the property name `AbilitySystem` then rename it to `VIAbilitySystem` because it means your custom character is already using that property name

## Pathway C (Use VaultIt's ASC)

The custom character doesn't have an ASC at all, so you don't need to do anything advanced like `Pathway A` or `Pathway B`

Carry on!

# Part 3 (`MyVICharacter`)

1. Create a character derived from `MyVICharacterAbilityBase`
1. Look at `AVICharacter` to see the minimum you need to add to get a functional character
    * You can add the `VaultComponent` and/or `MotionWarping` component in the Blueprint derived from `MyVICharacter` and override the corresponding interface functions there instead but it is NOT recommended (Blueprint virtual machine is simply slow, avoid it)
    * Everything else is mandatory and required to function
1. Build and open the editor

# Part 4 (`BP_Character`)

Create a blueprint based on `MyVICharacter`