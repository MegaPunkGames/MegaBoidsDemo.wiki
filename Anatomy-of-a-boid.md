# Boid configuration
In MegaBoids, the core configuration of your entities takes place in a [Data Asset](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-assets-in-unreal-engine), the 'Boid configuration data asset' (See C++ class $\color{red}{[UMegaBoidsBoidConfigDataAsset]}$). As expected, the data asset is meant to define the shared parameters of a type of boid. We mentioned [earlier](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Basic-concepts) that boids movement start with alignment, cohesion and separation and the data asset is where we can configure these properties' relative importance. You will spend a fair amount of time tweaking the strength of these forces but the boid config data asset also holds other important properties: 

************************
*
* $\color{red}{Screenshot}$ of the boid data asset
*
************************

| Parameter | Description |
| :-------- | :---------- |
| Boid size | Radius of the boid sphere. |
| View angle | Angle of the area the boid can see in front of him, in degrees. Along with 'View distance', this will determine which neighboring boids are used to compute steering forces. <br> I.E. 180 degrees means the boids will see everything in front of him. 90 means a 90 degree angle cone, etc. |
| View distance | Maximum distance to which a boid can see his neighbors. Along with 'View angle', this will determine which neighboring boids are used to compute steering forces. |
| Representation infos | If you are rendering your boids as static meshes, this is where you would configure them. More details [below](#Representation). |
| Alignment force | Strength of the alignment component of steering. The higher this value, the more the boid will steer to align its velocity with its neighbors. |
| Cohesion force | Strength of the cohesion component of steering. The higher this value, the more the boid will steer towards the average location of its neighbors. |
| Separation force | Strength of the separation component of steering. The stronger this value, the more the boid will steer away from its neighbors. |
| Avoidance force | Strength of the avoidance component of steering. The stronger this value, the more the boid will steer away from environmental obstacles, defined in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Groups-and-spawners). |
| Separation distance factor | Distance factor at which a boid will see his neighbors in order to separate from them. This value can be larger than 'View distance', in which case only separation would be computed. |
| Avoidance distance factor | Distance factor at which a boid will see the obstacles around him and start avoiding them. If this value is larger than 'View distance', the latter will be used. |
| Movement config | Movement model to use for the boid. More details [below](#MovementModel). |
| Driving subrocessors | Basic driving subprocessors. These subprocessors define the "rest" movement of the boid, independent of its neighbors and the environment. |
| Extra traits | Extra traits to assign to the boids when spawning it. These are regular [Mass Entity Traits](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine), typically used in a Mass Spawner. You can use these to inject other custom behaviors in the regular Mass Entity way. More details in the [Technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) |

## Moving boids

### Environment Specific Forces

<a name="MovementModel"></a> ### The Movement Model

<a name="Representation"></a> ## Representation

### Animation
