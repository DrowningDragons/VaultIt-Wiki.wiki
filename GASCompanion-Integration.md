_**Tutorial Level: `Intermediate / Advanced`**_

_**Note:** Difficulty depends on what you're trying to achieve_

_**Only available for UE4.27**_

***

[This free plugin `VIGASCompanionBridge` is available](https://github.com/DrowningDragons/comingsoon) that bridges GASCompanion with VaultIt.

However, it cannot do everything for you. After adding `VIGASCompanionBridge` and `GASCompanion` and `VaultIt` to your project you must follow these steps (and do them anytime you update `VaultIt!`):
1. Add `GASCompanion` to `VaultIt.uplugin` under `"Plugins"`
1. Add `"ModularGASCompanion"` to `VaultIt.Build.cs` `PublicDependencyModuleNames`
1. Parent `VIAbilitySystemComponent` to `UMGCAbilitySystemComponent` instead of `UAbilitySystemComponent` and include `#include "Abilities/MGCAbilitySystemComponent.h"` instead of `#include "AbilitySystemComponent.h"`

Simply reparent your `VICharacter` BP to `VIModularCharacter` or `VIModularPlayerStateCharacter` after adding the plugin to your project.