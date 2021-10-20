# C++ Character Class Integration
# Does not exist yet
## These are my notes

## Important

_If you have a plugin that gives you a character in C++ already, that you want to provide VaultIt functionality to, then this tutorial is for you._

***

_If you are using MoveIt then use the `MIVIBridge` plugin and use the `MIVI` versions of the `VI` classes instead._

***

_This tutorial cannot factor in any unique edge cases for your plugin_

## Part 1

1. In your `<ProjectName>.Build.cs` add `"VaultIt"` and `"VIMotionWarping"` to your `PublicDependencyModuleNames`. You will also need to add your C++ plugin with the custom character class to this.
1. Make a new class (header and class file), it can be empty or inherit from pretty much anything because you're going to replace all the content anyway
1. Copy all of the code from `VICharacterBase` into the .h and .cpp files and rename (don't refactor, it'll get VaultIt's!) `AVICharacterBase` to your own class name
1. Build and Test.

If successful, you now have an abstract shell that can either be a blueprint base for non-performant vaulting, or better yet, a C++ base to continue implementing to get performant vaulting.

If unsuccessful, [join the Discord and ask for help](https://discord.gg/rk3VRYv).