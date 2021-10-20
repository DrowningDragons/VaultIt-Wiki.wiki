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

[Download the premade project here](doesntexistyet)

This is essentially the ThirdPersonTemplate but with requirements for `VaultIt!` added as well as some blueprints duplicated for your use

It is still worth reading the rest to familiarize yourself with `VaultIt!` requirements

## Using MoveIt?

Make sure to get the input file [from the MoveIt wiki!](https://github.com/DrowningDragons/MoveIt-Wiki/wiki)

## Add Vault Input

By default assigned to 'V' key, however there is a setting to allow Jump to vault with auto-selection which is the default option

## Add GameplayTags

This is what you want, select the `Pathway` below that is most appropriate for your needs to achieve it

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_GameplayTags.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_GameplayTags.png)

### Pathway A

* You can download [DefaultGameplayTags.ini from here](comingsoon) if you don't have anything setup already
    * Place it in your /ProjectName/Config folder

### Pathway B
* Otherwise follow these steps:
1. (Toolbar) Edit -> Project Settings -> Project/GameplayTags
1. Add the following:
    * `Ability.Vault`
    * `State.Vaulting`
    * `State.VaultingRemoval`
1. Enable `FastReplication` unless you have a reason not to (read the tooltip) - if in doubt, DO enable this
1. Add the following to `Commonly Replicated Tags`:
    * `State.Vaulting`
    * `State.VaultingRemoval`