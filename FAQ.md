## Can I use animations without Root Motion
You can, but the root motion is what finishes pulling the character onto the ledge after motion warping takes place, in some circumstances it might not make it fully onto the ledge but there are ways around that

If you purchased vaulting animations they should always have root motion, it makes no sense for them not to

## Can I Vault without a mesh playing an animation
Definitely not supported, `VaultIt!` is entirely built around root motion and motion warping (which applies root motion)

## I don't know C++ or GAS can I still use VaultIt?
Yes, definitely, it only becomes difficult when integrating with another C++ Character and/or AbilitySystemComponent

However, if you are integrating with MoveIt or NinjaCharacter, bridge plugins that do this for you are provided if you look at the sidebar for them

## Do I need to use your custom classes?
* `UCharacterMovementComponent`: No, does not use custom CMC
* `UAbilitySystemComponent`: Yes, you must use or extend VaultIt's
* `ACharacter`: Yes, or copy the logic into your own ([see C++ integration tutorial](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/CPP-Character-Integration))

## Does this work with Pawns?
Not unless you're particularly skilled or I eventually add support. VaultIt! is modular, but that doesn't mean Pawns can play root motion which is the required criteria Unreal Engine doesn't meet

### Why not?
Pawns do not support root motion, but a specific Pawn that can support root motion may be added in the future for AI purposes, however this is not guaranteed

[Read here for more information](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/Pawn-Setup)

## My character has trouble vaulting
This is an indication that your collision meshes are poor, test it in a simple environment such as the included map, if that works fine then fix the collisions in your level - most third party content is not made with vaulting in mind

## I'm getting unresolved external symbols when extending VaultIt in C++
At minimum your `.Build.cs` must add the following to `PublicDependencyModuleNames`: `"VaultIt"`, `"GameplayAbilities"`, `"VIMotionWarping"`

## When copying the setup from an animation blueprint my booleans are greyed out
This is a UE4 bug, you need to delete the copied booleans, and then put them back manually