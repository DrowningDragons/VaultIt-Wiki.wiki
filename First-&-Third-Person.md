_**Tutorial Level: `Beginner / Intermediate / Advanced`**_

_**Note:** Difficulty depends on you and your goals/project_

_For most people this should be simple, it only gets difficult when you work with or design convoluted systems_

***

# There can only be one
Vaulting is driven by root motion. Games that have first person generally have third person in the form of other players/characters.

_Only one animation can drive the root motion, the other must only be cosmetic._

# Should I use first or third person for root motion?
If you're doing a single player game, none of this really matters, you just play the animation for the view you're in and prevent changing view during the animation, and you're done. If you want to be able to change the view or are not doing a single player game, read on.

You must decide if your vaulting is driven by the first person or the third person animation.

If it is driven by the first person animation and other players see this, they are going to see some odd results.

If it is driven by the third person animation and you're in first person, you need to ensure that your animations line up with the third person! This is the way to go in most cases and the example provided achieves exactly this.

## You should always use third person animation to drive the first person animation
Unless it is a single player game and you're setting up the local player

# Making vault play another montage on another mesh

Whether you are using the first person or third person (usually the case) to play the actual driving animation, you will need to make the other mesh play a corresponding animation.

There is no video tutorial for this. To learn how to accomplish it, have a look at `VaultIt Content\Anims\FirstPerson_AnimBP` - there is also a C++ version of this prepared for you, but the blueprint version shows how the logic works for those who don't use C++.

This tutorial is simply here to inform you on how to find the information you need to accomplish it as all games have different goals with these kinds of systems.