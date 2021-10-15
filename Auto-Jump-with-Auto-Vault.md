# This doesn't exist yet

The Auto-Vault feature doesn't factor in jumping.

Override ComputeShouldAutoVault

If parent function is false, test if jump height + vault height could result in a vault

If parent function is true, if you want you can test if he will make the jump and do that instead by looking at `case EVIJumpKeyPriority::JKP_SelectHighestPoint:` in `UVIPawnVaultComponent::Jump` to choose whether to vault or jump

ComputeShouldAutoVault has intentionally been left as callable/not const so that jump can be called if false