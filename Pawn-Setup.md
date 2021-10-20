_**Difficulty Level: `Extremely Advanced and maybe Impossible`**_

_**Notes:** I may do this myself eventually for AI only but it is not a guarantee_

_VaultIt! is fully modular but that doesn't change the fact `APawn` does not support Root Motion_

_You can discuss this [on the Discord server](https://discord.gg/rk3VRYv) with other members of the community but there is no developer support for this_

_If you are going to attempt this, I recommend creating a new plugin that has it's own MotionWarping module and own Pawn that extends `VaultIt` rather than modifying `VaultIt` itself_

_**Developer support not available for this**_

***

# Pawn

You will need to create a Pawn that can use root motion, you can use the Character as an example

In most cases this would just be for AI, in which case you can selectively use the parts that non-players utilize

# VIMotionWarping

This is hard-coded to the character, you will need to write a module that is hard-coded for your custom pawn

# PlayMontageForMeshAndWait

I do not know if you need to make a custom version of this, it only calls `ACharacter::SetAnimRootMotionTranslationScale` so if you are not scaling the root motion then you probably don't need it. I do not believe `VaultIt!` does this by default.