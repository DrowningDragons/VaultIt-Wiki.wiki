# This doesn't exist yet
## These are just my notes

_**Tutorial Level: `Beginner / Intermediate / Advanced`**_

_**Note:** Difficulty depends on you and your goals/project_

_For most people this should be simple, it only gets difficult when you work with or design convoluted systems_

***

# There can only be one
Vaulting is driven by root motion. Games that have first person generally have third person in the form of other players/characters.

_Only one animation can drive the root motion, the other must only be cosmetic._

# Should I use first or third person for root motion?
If you're doing a single player game, none of this really matters, you just play the animation for the view you're in and prevent changing view during the animation, and you're done.

You must decide if your vaulting is driven by the first person or the third person animation.

If it is driven by the first person animation and other players see this, they are going to see some odd results.

If it is driven by the third person animation and you're in first person, you need to ensure that your animations line up with the third person! This is the way to go in most cases.

# Making vault play another montage on another mesh

Use FP anim instance to TMap the corresponding animation and if it just started vaulting then play it and stop if it stops vaulting

TODO: Montage Link Map

Optionally use blend settings from TP anim

# Playing multiple synced animations when vaulting

Added to GA_Vault