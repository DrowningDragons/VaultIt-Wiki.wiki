_**Tutorial Level: `Intermediate / Advanced`**_

_**Note:** Difficulty depends on what you're trying to achieve_

**Warning:** There is a bug in NinjaCharacter itself where it teleports root motion incorrectly more based on latency and axis direction away from Z-Up.

***

_All integration plugins are designed to do the heavy lifting and not offer a complete solution. The animation instance at the very least isn't usable as-is because it's hard-coded to VICharacterBase to query "Is Vaulting"_

***

[This free plugin `VINinjaBridge` is available](https://github.com/DrowningDragons/VINinjaBridge) that bridges NinjaCharacter with VaultIt.

Simply reparent your `VICharacter` BP to `VINinjaCharacter` after adding the plugin to your project.

***

If you need to use a custom ASC, have an extra C++ character, or do something differently, then use it as an example of how to achieve it and be sure to read up on the [C++ Character Integration](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/CPP-Character-Integration) tutorial. That's when this tutorial level stops being beginner :)