_**Tutorial Level: `Beginner`**_

***

# What is MoveIt?

[You can learn about MoveIt here](https://www.unrealengine.com/marketplace/moveit-locomotion-system)

In short, it is a high quality multiplayer locomotion system that pairs very well with VaultIt.

`VaultIt!` and `MoveIt!` are both standalone plugins, however they are also designed to optionally be used together and the plugin provided here at no cost will do the integration for you so that it will compile when you next open your project (I can't include precompiled binaries)

# Notes

You must be on `MoveIt!` version 2.328 or higher.

This works for both C++ projects and BP only projects

It is recommended (but not required) that all plugins go in your project folder - However, MIVIBridge _must_ go in your project plugins folder

# Tutorial

1. [Download the plugin here](https://github.com/DrowningDragons/MIVIBridge) - You must clone the repo instead of downloading, because of an issue with Git LFS (otherwise the animation blueprint asset wont be available)
1. Add `MIVIBridge`, `VaultIt!`, and `MoveIt!` to your project and they will enable on next load.
    * `MIVIBridge` can not provide `VaultIt!` or `MoveIt!` for you, without these it cannot be compiled
      * If you are using a C++ project then open the .sln and build
      * If you are using a BP only project then it should build MIVIBridge for you when you open it next

* If you aren't doing the tutorial [C++ Character Integration (Optional)](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/CPP-Character-Integration) then you should already have a character working with `MoveIt!` before proceeding
* If you are doing the above tutorial, then you should have a character working with your custom class where `MoveIt!` is concerned after completing the above tutorial

To get `MoveIt!` setup [check out the MoveIt! wiki](https://github.com/DrowningDragons/MoveIt-Wiki/wiki)

# Blueprints

1. For the character blueprint, you can just duplicate one from the base `VaultIt Content` folder then reparent it from `VICharacter` to `MIVICharacter`
    * Make sure to change `Add Movement Input` to `Add Forward Movement Input` and `Add Right Movement Input`
1. For Animation Blueprint, you should inherit from `MIVIAnimInstance` or for the first person mesh if using one, from `MIVIAnimInstanceFP`
    * In the `MIVIBridge Content` folder you can find an example animation blueprint to see where MoveIt wants you to put the VaultIt specific logic
        * Don't attempt to use this animation blueprint, it will become outdated and is missing a lot

## Using MISpringArmComponent

By default the camera wont move when vaulting with the setting `Character Move During Jump` disabled.

`Event On Stop Vault Ability` connects to the spring arm's `On Character Landed` (along with `On Landed`) to cause it to interpolate after vaulting.