## 1.1.0.0
* These are BREAKING changes, do not update existing projects if you don't want to redo some work
* VIMotionWarpingComponent removed, engine MotionWarpingComponent is used instead
  * This was needed originally to support 4.26 and 4.27, but becomes more cumbersome with each engine update
  * Do not update if you don't want to replace your motion warping notifies (they will be lost)
  * Make sure to check your settings as they're no longer defaulted to the correct values (compare it to the montages that come with VaultIt)
  * Make sure to update your GetMotionWarpingComponent Interface override if you are using Blueprint - this will be returning nullptr
* UE5.2 and 5.3 Support Added
* Make engine agnostic (remove bEnforceIWYU, preprocessor macros for engine versions)
* Clean up code-base
* Switched to EnhancedInput

## 1.0.1.2
* UE5.1 Support Added

## 1.0.1.1
* Fixed replication bit not incrementing

## 1.0.1.0
* UE5 Support Added
* Minor optimizations and cleanup of code-base

## 1.0.0.2
* Fixed potential name clashes in `VIAbilitySystemComponent` and `VIGameplayAbility` (structs now prefixed VI)
* Tidied up message logging when error occurs (was mentioning wrong class)

## 1.0.0.1
* Bug fix for UE5 where `FMotionDeltaTrack` and `FMotionDeltaTrackContainer` caused a conflict

## 1.0.0.0
* Initial release