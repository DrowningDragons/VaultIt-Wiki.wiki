# This doesn't exist yet
## These are just my notes

_**Tutorial Level: `Beginner`**_

_**Note:** You must complete this, watch the video the first time or you may struggle because the text version doesn't explain how to do anything other than what to actually do_

***

Anim interface and implementation

Control Rig and FBIK and LODs

# Anim Blueprint Setup
_**Animation Blueprint Virtual Machine is extremely slow, you should always do any Event Graph logic in C++ if at all possible**_

_**You should always click `Class Settings` and enable `Warn About Blueprint Usage` and fix any warnings - any time a node you are warned about is running, the animation is not multi-threaded**_

You can just retarget the `ThirdPerson_AnimBP` found in `VaultIt Content/Anims` if you don't already have an Anim BP.

However, you should move the event graph logic to a C++ class and reparent your Anim BP if you're at all capable of doing this.

The provided Anim BP is from the Third Person Template with the following changes:
* Multi-threaded animation (fixed fast path issues)
* Proper caching of character (instead of casting each update)
* Handling of Vaulting
    * `VIAnimation Interface` added to `Class Settings`
        * Provides `Event Set Bone FBIK` event
    * Most logic is FBIK handling
* When Vaulting, better blending is obtained by setting `Speed` to 0 and `Is in Air?` to false

_**Continuing this tutorial is only necessary if you are adding to pre-existing Anim BP or want to create it from scratch to familiarize yourself**_

Note that the `Anim Graph Setup` instructions below apply even if using `MIVIBridge` because both bridged plugins could change and keeping them updated would be a large amount of work for such a simple task, however there is a C++ version of the `Event Graph Setup` available called `MIVIAnimInstanceTP` (for third person) and `MIVIAnimInstanceFP` (for first person) so if you reparent your Anim BP to use the corresponding AnimInstance then you can skip that step. These inherit from `MIAnimInstance`.

## Event Graph Setup
_Please do this in C++ if at all possible for reasons described above, but this example is done in blueprint for ease of access_

1. `Event Blueprint Initialize Animation` needs to cache your base character (see `ThirdPerson_AnimBP` for example)
1. `Event Blueprint Update Animation` should simply copy/paste from `ThirdPerson_AnimBP` to your custom Anim BP
    * Then right click on grey variables and `Create Variable '<name>'`
    * All variables should be left with default values (as they are when initially created; bools false, floats 0, etc)
1. Fill FBIK array with the bones used (you can copy/paste the array from `ThirdPerson_AnimBP` if the bone names are the same (not case sensitive FYI)

## Anim Graph Setup

1. Add `Slot "Vault"` just before `Output Pose` and cache it as `Vault Cache`
1. Open the `ThirdPerson_AnimBP` from `VaultIt Content/Anims`
1. Select & copy the entire setup connected to Output Pose
1. Paste this setup into your own anim graph
    1. If you can only use one limb for FBIK, you can remove the `BothHandIK` node and properties as well as either the left or right hand
    1. If you use additional limbs, you will have to follow the pattern and it will become very convoluted very fast, decide for yourself if it's worth the pain
