_**Tutorial Level: `Beginner`**_

_**Note:** You must complete this_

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

# Using MoveIt?

Make sure to get the input file [from the MoveIt wiki!](https://github.com/DrowningDragons/MoveIt-Wiki/wiki) before proceeding

# Add Vault Input

How does vaulting occur in your game?

* If you only vault when pressing the "Jump" key, then you don't need an input
* If there is any scenario where an independent vault key can be used, or is used, then you should add a `Vault` input to your inputs under Project Settings

# Add GameplayTags

This is what you want, follow the steps below to achieve it

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_GameplayTags.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_GameplayTags.png)

1. Open (Toolbar) Edit -> Project Settings -> Project/GameplayTags
1. Add the following GameplayTags:
    * `Ability.Vault`
    * `State.Vaulting`
    * `State.VaultingRemoval`
1. Enable `FastReplication` unless you have a reason not to (read the tooltip) - if in doubt, DO enable this
1. Add the following to `Commonly Replicated Tags`:
    * `State.Vaulting`
    * `State.VaultingRemoval`

# Collision Setup

`VaultIt!` requires the following profile to be created:

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/ProjectSetup_CollisionProfile.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/ProjectSetup_CollisionProfile.png)
# Add VaultIt to your project

The plugin utilizes the tags above, by having them exist before the plugin is added, they should be automatically assigned for you. If you added/enabled VaultIt prior to the tags, you might need to assign them to the VIPawnVaultComponent on the character

It is best to add the plugin specifically to the project instead of using it from the engine because then you can update on a case-by-case and as needed basis (which is great when your projects on hold)

If you leave a copy in both the engine and project, it will always use the one in your project but the launcher will still tell you when there is an update

# Asset Manager

If you are not using any other GAS based plugin, you will need to assign `VIAssetManager`:
1. Open (Toolbar) Edit -> Project Settings -> Engine/General Settings
1. Click the dropdown arrow under `Default classes` Category
1. Assign `VIAssetManager` to `Asset Manager Class`