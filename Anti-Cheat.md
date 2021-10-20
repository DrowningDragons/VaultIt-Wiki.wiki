# This doesn't exist yet
## These are just my notes

Prevent hackers from vaulting to impossible places. Different levels of protection with differing overhead/expense/computation.

***

_**Tutorial Level: `Beginner / Intermediate`**_

_**Note:** Difficulty depends on you and your goals/project_

_Default settings and presets should work for most people, you are on your own if designing custom anti-cheat but this tutorial will tell you how to get started_

_You may have issues with the cheap anti-cheat if you lower the tolerances too much, it is not meant to be accurate, it's meant to cost very little to use_

_If you want expensive anti-cheat with a large player count it may not be wise or particularly feasible, it depends on your project and you will need to do testing_

***

# CanVault()
_Aborts ability entirely, probably wont result in desync_

Always called by both local client and server

# Cheap Anti-Cheat
_Results in desync if aborted_

# Expensive Anti-Cheat
_Results in desync if aborted_

## Custom server trace settings
_Server can use larger tolerances to make up for client error to prevent edge cases of desync/abort or in situations with packet loss_

# Custom Anti-Cheat
_Results in desync if aborted_