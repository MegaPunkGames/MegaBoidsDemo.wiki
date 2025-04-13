First developed by Craig Reynolds in 1986, boids<sup>[1](#Ref1)</sup> (short for bird-oids) are a common algorithm in video game NPC AI. They are typically used to simulate groups of animals, oftentimes school of fish or flock of birds. However, the core principles of the boids algorithm work well for most type of cohesive group movement when tuned right.

The basic elements of boid movement is composed of three parts: alignment, cohesion and separation. In our implementation, the three elements add up and result in a vector force that takes care of steering (left-right & up-down) based on the boid configuration. To give purpose to the boid entities, we also compute a driving force which handles "forward" movement as well as an avoidance force to navigate around environment obstacles. Steering, avoidance and driving forces are then aggregated in a cohesive manner within a movement model that updates the location, orientation and velocity of the entity.

We will go into more details on how to configure a boid in the next section, [Anatomy of a boid](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid). For implementation details and to learn how to extend the plugin for your own needs, head to the [Technical details](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-details).

<code>
************************
*
* Screen shot of a group with forces debug rendering
*
************************
</code>

# Contents
- [Anatomy of a boid](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid)
- [Groups and spawners](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Groups-and-spawners)


***

# References
<a name="Ref1">1.</a> Wikipedia, Boids, April 13th, 2025, https://en.wikipedia.org/wiki/Boids