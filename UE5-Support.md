_**Tutorial Level: `Intermediate`**_

_**Note:** Requires C++_

_We cannot support UE5 on marketplace until it fully releases, so you need to do the changes yourself_

***

There is a major difference between UE4 and UE5 in the event delegates used that need to be accounted for in `VIMotionWarpingComponent`, to fix this change the following in both the header and class:

```
FTransform ProcessRootMotionPreConvertToWorld(const FTransform& InVIRootMotion, class UCharacterMovementComponent* CharacterMovementComponent);
	
FTransform ProcessRootMotionPostConvertToWorld(const FTransform& InVIRootMotion, class UCharacterMovementComponent* CharacterMovementComponent);
```
To:
```
FTransform ProcessRootMotionPreConvertToWorld(const FTransform& InVIRootMotion, class UCharacterMovementComponent* CharacterMovementComponent, float DeltaTime);
	
FTransform ProcessRootMotionPostConvertToWorld(const FTransform& InVIRootMotion, class UCharacterMovementComponent* CharacterMovementComponent, float DeltaTime);
```
Note the addition of `float DeltaTime`

Now remove `"EngineVersion"` from VaultIt.uplugin so it doesn't bug you every time you open the project.