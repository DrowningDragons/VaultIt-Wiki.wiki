_**Tutorial Level: `Beginner`**_

_**Note:** You must complete this_

_Put plugin in the project, not just engine, so you can choose when to apply updates especially for projects that are on hold_

***

# What is GAS?
You're going to hear this term a lot because it's the foundation that `VaultIt!` is built on

It means `Gameplay Abilities System` and it handles the net prediction used for vaulting and is the only reasonable way to safely and properly use root motion in a multiplayer game

# Do I need to know GAS?
**No** - you do not

***

_But if you want to learn it:_
* _GAS is extremely advanced and C++ only_
* _You can start [here](https://github.com/tranek/GASDocumentation)_
* _Then work your way through to [here](https://github.com/tranek/GASShooter)_
* _Ask questions on [Unreal Slackers `#gameplay-ability-system`](https://discord.gg/unreal-slackers)_

# Is it a new project?

1. [Download the premade project here](doesntexistyet) - It is exactly what we're going to make right here
1. Add `VaultIt!` to the Plugins folder

_This is essentially the Third Person Template but with `VaultIt!` added as well as some blueprints ready for your use_

_If using MoveIt or another plugin based C++ character, delete the blueprints from the project_

## Using MoveIt?

Make sure to get the input file [from the MoveIt wiki!](https://github.com/DrowningDragons/MoveIt-Wiki/wiki) before proceeding

## Add Vault Input

How does vaulting occur in your game?

* If you only vault when pressing the "Jump" key, then you don't need an input
    * If using the premade project or duplicated the `VaultIt!` character blueprint then remove the `Vault` input or `V` key and associated functions
* If there is any scenario where an independent vault key can be used, or is used, then you should add a `Vault` input to your inputs under Project Settings
    * If using the premade project or duplicated the `VaultIt!` character then replace the `V` key input with your new `Vault` input

## Add GameplayTags

_If using the premade project, this has been done for you_

This is what you want, select the `Pathway` below that is most appropriate for you to achieve it

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_GameplayTags.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_GameplayTags.png)

### Pathway A

* You can download [DefaultGameplayTags.ini from here](comingsoon) if you don't have anything setup already
    * Place it in your /ProjectName/Config folder

### Pathway B
* Otherwise follow these steps:
1. Open (Toolbar) Edit -> Project Settings -> Project/GameplayTags
1. Add the following GameplayTags:
    * `Ability.Vault`
    * `State.Vaulting`
    * `State.VaultingRemoval`
1. Enable `FastReplication` unless you have a reason not to (read the tooltip) - if in doubt, DO enable this
1. Add the following to `Commonly Replicated Tags`:
    * `State.Vaulting`
    * `State.VaultingRemoval`

# Asset Manager

_If using the premade project, this has been done for you_

If you are not using any other GAS based plugin, you will need to assign `VIAssetManager`:
1. Open (Toolbar) Edit -> Project Settings -> Engine/General Settings
1. Click the dropdown arrow under `Default classes` Category
1. Assign `VIAssetManager` to `Asset Manager Class`

# Collision Setup

_If using the premade project, this has been done for you_

`VaultIt!` requires the following profile to be created:

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_CollisionProfile.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_CollisionProfile.png)