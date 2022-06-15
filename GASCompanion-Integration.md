_**Tutorial Level: `Intermediate`**_

_**Note:** Only available for UE4.27_

_As GASCompanion undergoes updates this may cease to function correctly and updates will depend on the changes and request for support_

***

_All integration plugins are designed to do the heavy lifting and not offer a complete solution. The animation instance at the very least isn't usable as-is because it's hard-coded to VICharacterBase to query "Is Vaulting"_

***

WARNING: There is no guarantee that these plugins will be updated with future releases to the bridged plugin itself or Unreal Engine. Do not buy VaultIt if this is a dealbreaker for you.

***

_**Requires GASCompanion version 3.1.0 or higher**_

***

[This free plugin `VIGASCompanionBridge` is available](https://github.com/DrowningDragons/VIGASCompanionBridge) that bridges GASCompanion with VaultIt.

However, it cannot do everything for you. After adding `VIGASCompanionBridge` and `GASCompanion` and `VaultIt` to your project you must follow these steps (and do them anytime you update `VaultIt!`):
1. Add `GASCompanion` to `VaultIt.uplugin` under `"Plugins"`
1. Add `"ModularGASCompanion"` to `VaultIt.Build.cs` `PublicDependencyModuleNames`
1. Parent `VIAbilitySystemComponent` to `UMGCAbilitySystemComponent` instead of `UAbilitySystemComponent` and include `#include "Abilities/MGCAbilitySystemComponent.h"` instead of `#include "AbilitySystemComponent.h"`

_Warning: You probably need to [use `VIAssetManager`](https://github.com/DrowningDragons/VaultIt-Wiki/wiki/Project-Setup#asset-manager) to init GAS instead of relying on the initializer that GASCompanion uses_

# Blueprint Setup

Reparent your `VICharacter` BP to `VIModularCharacter` or `VIModularPlayerStateCharacter` after adding the plugin to your project.

If using `ModularPlayerState`, then use `VIModularPlayerState` instead

# Screenshots

## VaultIt.uplugin

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/GASCompanionIntegration_uplugin.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/GASCompanionIntegration_uplugin.png)

## VaultIt.Build.cs

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/GASCompanionIntegration_Buildcs.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/GASCompanionIntegration_Buildcs.png)

## VIAbilitySystemComponent.h

[Full Image](https://raw.githubusercontent.com/DrowningDragons/VaultIt-Wiki/main/GASCompanionIntegration_ParentASC.png)

![ProjectSetup_GameplayTags](https://github.com/DrowningDragons/VaultIt-Wiki/blob/main/GASCompanionIntegration_ParentASC.png)