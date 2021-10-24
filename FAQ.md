## Can I use animations without Root Motion
You can, but the root motion is what finishes pulling the character onto the ledge after motion warping takes place, in some circumstances it might not make it fully onto the ledge but there are ways around that

If you purchased vaulting animations they should always have root motion, it makes no sense for them not to

## Can I Vault without a mesh playing an animation
Definitely not supported, `VaultIt!` is entirely built around root motion and motion warping (which applies root motion)

## Does this work with Pawns?
Not unless you're particularly skilled or I eventually add support. VaultIt! is fully modular, but that doesn't mean Pawns can play root motion which is the required criteria Unreal Engine doesn't meet

### Why not?
Pawns do not support root motion, but a specific Pawn that can support root motion may be added in the future for AI purposes, however this is not guaranteed

[Read here for more information](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/Pawn-Setup)

## My character doesn't vault fluidly around my environment
This is an indication that your collision meshes are poor, test it in a simple environment such as the included map, if that works fine then fix the collisions in your level. Most third party content is not made with vaulting in mind.

## I'm getting unresolved external symbols when extending VaultIt in C++
At minimum your `.Build.cs` must add the following to `PublicDependencyModuleNames`: `"VaultIt"`, `"GameplayAbilities"`, `"VIMotionWarping"`