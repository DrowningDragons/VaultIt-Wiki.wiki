# This doesn't exist yet
## These are just my notes

_**Difficulty Level: `Very Advanced`**_

_**Note:** Developer support is not available for this_

***

The Auto-Vault feature doesn't factor in jumping

There wont be a full tutorial for this as it is a system you need to design for yourself if you want it based on your own game's requirements

Override `ComputeShouldAutoVault`

If parent function is false, test if jump height + vault height could result in a vault

See:
* `VIBlueprintFunctionLibrary::GetMaxHeightFromGround`
* `VIBlueprintFunctionLibrary::GetMaxHeightFromGroundForPawn`
* `VIBlueprintFunctionLibrary::GetMaxJumpHeightForCharacter`
* `VIBlueprintFunctionLibrary::GetMaxJumpHeight`

If parent function is true, if you want you can test if he will make the jump and do that instead by looking at `case EVIJumpKeyPriority::JKP_SelectHighestPoint:` in `UVIPawnVaultComponent::Jump` to choose whether to vault or jump

Alternatively, set `JumpKeyPriority` to `JKP_SelectHighestPoint`, call `Jump`, set `JumpKeyPriority` back to previous value to have it do the work for you

`ComputeShouldAutoVault` has intentionally been left as not `const` so that jump can be called if false