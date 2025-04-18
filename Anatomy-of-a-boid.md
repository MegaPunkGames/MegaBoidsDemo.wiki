# Boid configuration
In MegaBoids, the core configuration of your entities takes place in a [Data Asset](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-assets-in-unreal-engine), the 'Boid configuration data asset' (See C++ class $\color{red}{[UMegaBoidsBoidConfigDataAsset]}$). As expected, the data asset is meant to define the shared parameters of a type of boid. We mentioned [earlier](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Basic-concepts) that boids movement start with alignment, cohesion and separation and the data asset is where we can configure these properties' relative importance. You will spend a fair amount of time tweaking the strength of these forces but the boid config data asset also holds other important properties: 

<a name="ConfigDataAsset"></a>
************************
*
* $\color{red}{Screenshot}$ of the boid data asset
*
************************

| Parameter | Description |
| :-------- | :---------- |
| Boid size | Radius of the boid sphere. |
| View angle | Angle of the area the boid can see in front of him, in degrees. Along with 'View distance', this will determine which neighboring boids are used to compute steering forces. <br> I.E. 180 degrees means the boids will see everything in front of him. 90 means a 90 degree angle cone, etc. |
| View distance factor | Maximum distance to which a boid can see his neighbors. Along with 'View angle', this will determine which neighboring boids are used to compute steering forces. This factor is a multiplier on the size of the boid so the distance the boid will see is Size * factor. |
| Representation infos | If you are rendering your boids as static meshes, this is where you would configure them. More details [below](#Representation). |
| Alignment force | Strength of the alignment component of steering. The higher this value, the more the boid will steer to align its velocity with its neighbors. |
| Cohesion force | Strength of the cohesion component of steering. The higher this value, the more the boid will steer towards the average location of its neighbors. |
| Separation force | Strength of the separation component of steering. The stronger this value, the more the boid will steer away from its neighbors. |
| Avoidance force | Strength of the avoidance component of steering. The stronger this value, the more the boid will steer away from environmental obstacles, defined in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Groups-and-spawners). |
| Separation distance factor | Distance factor at which a boid will see his neighbors in order to separate from them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor. This value is independent from the 'View distance factor' so separation can apply at a different distance. However, the 'View angle' applies for separation. |
| Avoidance distance factor | Distance factor at which a boid will see the obstacles around him and start avoiding them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor.  This value is independent from the 'View distance factor'  meaning you can see the environment independently from seeing your neighbor boids. |
| Movement config | Movement model to use for the boid. More details [below](#the-movement-model). 'View angle' is not used when dealing with environment avoidance. |
| Driving subrocessors | Basic driving subprocessors. These subprocessors define the "rest" movement of the boid, independent of its neighbors and the environment. |
| Extra traits | Extra traits to assign to the boids when spawning it. These are regular [Mass Entity Traits](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine), typically used in a Mass Spawner. You can use these to inject other custom behaviors in the regular Mass Entity way. More details in the [Technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) |

## Moving boids
Moving boids is all about summing up forces and then using those forces in a coherent way for your use-case. MegaBoids splits up the forces into three categories: steering, driving and avoidance forces. From the data asset properties [above](#Boid-configuration), you probably figured out that the steering and avoidance forces are taken care of automatically. They are the core of the boids algorithm after all, and you can get many different behaviors by tweaking the properties for cohesion, alignment and separation. For instance, having a short and narrow view angle along with strong cohesion and alignment makes for boids which tend to follow an orderly line. On the other hand, a far, 270 degree view with limited cohesion but strong alignment works better for larger, looser flocks.


### The Movement Model

## Representation

### Animation
