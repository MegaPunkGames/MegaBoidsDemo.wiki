# Driving subprocessors
Nevertheless, since we made the decision of having steering forces only control moving left/right and up/down (all steering forces are on the plane with the entity's forward vector as it's normal), steering forces by themselves leave you with a pack of useless, floating entities since nothing is driving them forward. In nature, birds flap their wings and fish wag their tail to move forward; they have some mechanism to produce a driving force. Our software equivalent are driving subprocessors.

Driving subprocessors are aptly named since they are meant to provide driving forces. Contrary to steering forces, there is no restriction on the direction of driving forces. Sometimes, it is current that pushes the fish sideways, other times it's a front wind slowing down a butterfly so we do not want to limit these forces. We also do not want to restrict where you define these forces because some are part of the basic movement of the boid but oftentimes it's environment or use-case specific. Therefore, you can determine driving subprocessors on both the data asset and on the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Groups-and-spawners).

## "Idle" Driving Forces
On the boid [config data asset](#ConfigDataAsset), you will find a list of driving subprocessors. These define the idle, or default, forces to apply to your boid. You will want to avoid subprocessors that require environment data, like a spline to follow or a constant force in a trigger box. Those would belong [in the spawner](#environment-specific-forces). But most entities in a group have some form of basic movement. Butterflies flap their wings, bunnies jump at irregular intervals, etc. As a general rule, you do not want to have too much movement in your idle forces because it makes specialization harder. You should also aim to have some level of noise or randomness to make it feel more natural. Be creative, you have the tools within MegaBoids to create complex movement!

## Specialized Driving Forces
Once you have defined an acceptable basic movement for your entities, you might also need to give them environmental context. Doing so requires references to actors or components in your level. Therefore, it needs to be setup in the level too and the proper location turns out to be the MegaBoids spawner actor.

************************
*
* $\color{red}{Screenshot}$ of the spawner details
*
************************

Note that we take no precautionary measure to ensure you only use environment-bound in the spawner and vice versa. The reason is that you might want some basic driving forces to only apply in a specific scenario, but also because we trust you to be intelligent and not add a subprocessor requiring a reference you cannot set inside your data asset. We might change that in the future for clarity.
