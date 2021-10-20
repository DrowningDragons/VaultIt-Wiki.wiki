# This doesn't exist yet

_**Tutorial Level: `Beginner`**_

_**Note:** You must complete this_

***

Put plugin in project not engine, so you can choose when to apply updates especially for paused projects

***

# What is GAS?
You're going to hear this term a lot because it's the foundation that VaultIt is built on. It means "Gameplay Abilities System" and it handles the net prediction used for vaulting. You do not need to be familiar with GAS to use VaultIt.

# Do I need to know GAS?
Absolutely not.

It is extremely advanced and C++ only, but if you want to learn, start [here](https://github.com/tranek/GASDocumentation) and then work your way through to [here](https://github.com/tranek/GASShooter) and ask questions on [Unreal Slackers `#gameplay-ability-system`](https://discord.gg/unreal-slackers)

# Is it a new project?

1. [Download the premade project here](doesntexistyet)
1. Add `VaultIt!` to the Plugins folder

_This is essentially the ThirdPersonTemplate but with requirements for `VaultIt!` added as well as some blueprints ready for your use_

_You may find reading the rest to familiarize yourself with `VaultIt!` requirements worthwhile_

## Using MoveIt?

Make sure to get the input file [from the MoveIt wiki!](https://github.com/DrowningDragons/MoveIt-Wiki/wiki) before proceeding

## Add Vault Input

How does vaulting occur in your game?

* If you only vault when pressing the "Jump" key, then you don't need an input
    * If using the premade project or duplicated the `VaultIt!` character blueprint then remove the `Vault` input or `V` key and associated functions
* If there is any scenario where an independent vault key can be used, or is used, then you should add a `Vault` input to your inputs under Project Settings
    * If using the premade project or duplicated the `VaultIt!` character then replace the `V` key input with your new `Vault` input

## Add GameplayTags

This is what you want, select the `Pathway` below that is most appropriate for you to achieve it

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_GameplayTags.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_GameplayTags.png)

### Pathway A

* You can download [DefaultGameplayTags.ini from here](comingsoon) if you don't have anything setup already
    * Place it in your /ProjectName/Config folder

### Pathway B
* Otherwise follow these steps:
1. (Toolbar) Edit -> Project Settings -> Project/GameplayTags
1. Add the following GameplayTags:
    * `Ability.Vault`
    * `State.Vaulting`
    * `State.VaultingRemoval`
1. Enable `FastReplication` unless you have a reason not to (read the tooltip) - if in doubt, DO enable this
1. Add the following to `Commonly Replicated Tags`:
    * `State.Vaulting`
    * `State.VaultingRemoval`