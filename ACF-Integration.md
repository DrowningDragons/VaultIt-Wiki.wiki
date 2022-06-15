_**Tutorial Level: `Intermediate / Advanced`**_

_**Note:** Difficulty depends on what you're trying to achieve_

***

_All integration plugins are designed to do the heavy lifting and not offer a complete solution. The animation instance at the very least isn't usable as-is because it's hard-coded to VICharacterBase to query "Is Vaulting"_

***

WARNING: There is no guarantee that these plugins will be updated with future releases to the bridged plugin itself or Unreal Engine. Do not buy VaultIt if this is a dealbreaker for you.

***

[This free plugin `VIACFBridge` is available](https://github.com/DrowningDragons/VIACFBridge) that bridges ACF with VaultIt.

1. Add all plugins to your project (VaultIt, ACF, VIACFBridge)
1. Complete [Project Setup](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/Project-Setup)
1. Reparent character to `VIACFCharacter`
    * Make sure vault input is added if you're using ACF blueprint
1. Reparent animation blueprint to either `VIACFAnimInstance` or `VIACFRiderAnimInstance`
1. Follow `Core Setup` on this Wiki to get everything ready for VaultIt

***

If you need to use a custom ASC, have an extra C++ character, or do something differently, then use it as an example of how to achieve it and be sure to read up on the [C++ Character Integration](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/CPP-Character-Integration) tutorial. That's when this tutorial level stops being beginner :)