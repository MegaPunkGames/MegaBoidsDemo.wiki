# Boid configuration
In MegaBoids, the core configuration of your entities takes place in a [Data Asset](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-assets-in-unreal-engine), the 'Boid configuration data asset'. As expected, the data asset is meant to define the shared parameters of a type of boid. We mentioned [earlier](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Basic-concepts) that boids movement start with alignment, cohesion and separation and the data asset is where we can configure these properties' relative importance. You will spend a fair amount of time tweaking the strength of these forces but the boid config data asset also holds other important properties: 

<a name="ConfigDataAsset"></a>
![image](https://github.com/user-attachments/assets/611bc09c-4d25-4208-8c82-cf3a628c123d)

## Behaviour data
| Parameter | Description |
| :-------- | :---------- |
| Boid size | Radius of the boid sphere. |
| View angle | Angle of the area the boid can see in front of him, in degrees. Along with 'View distance', this will determine which neighboring boids are used to compute steering forces. <br> I.E. 180 degrees means the boids will see everything in front of him. 90 means a 90 degree angle cone, etc. |
| View distance factor | Maximum distance to which a boid can see his neighbors. Along with 'View angle', this will determine which neighboring boids are used to compute steering forces. This factor is a multiplier on the size of the boid so the distance the boid will see is Size * factor. |
| Representation infos | If you are rendering your boids as static meshes, this is where you would configure them. More details [below](#Representation). |
| Alignment force | Strength of the alignment component of steering. The higher this value, the more the boid will steer to align its velocity with its neighbors. |
| Cohesion force | Strength of the cohesion component of steering. The higher this value, the more the boid will steer towards the average location of its neighbors. |
| Separation force | Strength of the separation component of steering. The stronger this value, the more the boid will steer away from its neighbors. |
| Avoidance force | Strength of the avoidance component of steering. The stronger this value, the more the boid will steer away from environmental obstacles, defined in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups). |
| Separation distance factor | Distance factor at which a boid will see his neighbors in order to separate from them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor. This value is independent from the 'View distance factor' so separation can apply at a different distance. However, the 'View angle' applies for separation. |
| Avoidance distance factor | Distance factor at which a boid will see the obstacles around him and start avoiding them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor.  This value is independent from the 'View distance factor' meaning you can see the environment independently from seeing your neighbors for steering. 'View angle' is not used for obstacle avoidance, only distance is considered. |
| Movement config | Movement model to use for the boid. More details [below](#the-movement-model). |
| Driving subrocessors | Basic driving subprocessors. These subprocessors define the "rest" or idle movement of the boid, independently from the environment in which it lives. |
| Extra traits | Extra traits to assign to the boids when spawning it. These are regular [Mass Entity Traits](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine), typically used in a Mass Spawner. You can use these to inject other custom behaviors the regular Mass Entity way. More details in the [Technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) |

| Parameter | Description |
| :-------- | :---------- |
| Boid size | Radius of the boid sphere. |
| View angle | Angle of the area the boid can see in front of him, in degrees. Along with 'View distance', this will determine which neighboring boids are used to compute steering forces. <br> I.E. 180 degrees means the boids will see everything in front of him. 90 means a 90 degree angle cone, etc. |
| View distance factor | Maximum distance to which a boid can see his neighbors. Along with 'View angle', this will determine which neighboring boids are used to compute steering forces. This factor is a multiplier on the size of the boid so the distance the boid will see is Size * factor. |
| Cohesion force | Strength of the cohesion component of steering. The higher this value, the more the boid will steer towards the average location of its neighbors. |
| Alignment force | Strength of the alignment component of steering. The higher this value, the more the boid will steer to align its velocity with its neighbors. |
| Separation force | Strength of the separation component of steering. The stronger this value, the more the boid will steer away from its neighbors. |
| Separation distance factor | Distance factor at which a boid will see his neighbors in order to separate from them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor. This value is independent from the 'View distance factor' so separation can apply at a different distance. However, the 'View angle' applies for separation. |
| Avoidance force | Strength of the avoidance component of steering. The stronger this value, the more the boid will steer away from environmental obstacles, defined in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups). |
| Avoidance distance factor | Distance factor at which a boid will see the obstacles around him and start avoiding them. This factor is a multiplier on the size of the boid so the distance the boid will separate is Size * factor.  This value is independent from the 'View distance factor' meaning you can see the environment independently from seeing your neighbors for steering. 'View angle' is not used for obstacle avoidance, only distance is considered. |
| Movement config | Movement model to use for the boid. More details [below](#the-movement-model). |
| Driving subrocessors | Basic driving subprocessors. These subprocessors define the "rest" or idle movement of the boid, independently from the environment in which it lives. |
| Representation infos | If you are rendering your boids as static meshes, this is where you would configure them. More details [below](#Representation). |
| Extra traits | Extra traits to assign to the boids when spawning it. These are regular [Mass Entity Traits](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine), typically used in a Mass Spawner. You can use these to inject other custom behaviors the regular Mass Entity way. More details in the [Technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) |

# Initialization
Initializing your boids is an important step to ensure they are in an adequate state when spawned. Most of the time, this would be environment dependent so best done in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups). However, you might have some default initialization to do, for instance, for the [per-instance custom data](#per-instance-custom-data). You can add these initializers to your boid configuration.

> [!IMPORTANT]
> [Requires C++](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Blueprint-support)
>
> Most initializers are very specific and rely on C++ data types. Therefore, it is very likely you will need custom initializers for your project. These are written in C++ because of limited Blueprint support in Mass Entity. We encourage you to head to the [technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) for more information.

# Movement
Moving boids is all about summing up forces and then interpreting those forces in a coherent way in the [movement model](#Movement-model). MegaBoids splits up the forces into three categories: steering, avoidance and driving forces.

## Steering
From the data asset properties [above](#Boid-configuration), you probably figured out that the steering and avoidance forces are taken care of automatically. They are the core of the boids algorithm after all, and you can get many different behaviors by tweaking the properties for cohesion, alignment and separation. For instance, having a short and narrow view angle along with strong cohesion and alignment makes for boids which tend to follow an orderly line. On the other hand, a far, 270 degree view with limited cohesion but strong alignment works better for larger, looser flocks.

## Avoidance
Boids generally need to be aware of their environment to avoid penetrating it. This is handled by the avoidance properties of the boid configuration. By modifying the 'Avoidance Distance Factor' and 'Avoidance Strength' you can alter how your boid reacts to $\color{red}{obstacles}$. A short view distance and strong avoidance strength will result in entities that turn suddenly near obstacles. Alternatively, a further view distance will smooth out avoidance forces over distance. Obstacles are defined in the [spawners](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups) because they live in the level and therefore need to reside in an actor. There is also avoidance with the spawner bounds so the boids try to remain within the specified region. Note that since we work only with forces within all the calculations, avoidance, just like penetration, is a soft constraint. There is no guarantee there will be no penetration, this is a not a physics collision to keep things performant.

## Driving
Finally, since the steering forces will only point in a direction to steer the boid, without moving it forward, we have a second component to handle that. Driving forces are not constrained to the YZ plane (left/right/up/down). You can therefore use driving subprocessors to add forces in any direction and their interpretation is left to the [movement model](#Movement-model).

Because driving forces come from different sources, you can define them in two different places: in the data asset and in the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups). Those in the data asset are considered the "idle" or default movement and are independent of environment. Those in the spawner are meant to give environment or scenario specific forces, they are considered as specialized movement forces.

Often, they are part steering and part forward motion. For instance, if you want to move towards a specific location, you also need to $\color{red}{steer}$ on top of adding a forward motion. At other times, you are simply pushed like in the case of a water current, or gravity, pushing you.

We go in greater detail on how the provided driving subprocessors work in the [next page](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Driving-subprocessors) as well as how to code your own in the [technical reference](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference).

## The Movement Model
Once we gathered all the forces that apply to a boid, we need to use those forces to update our transform and our velocity. Because different boids will move in different ways, the steering, avoidance and driving forces apply differently for various configurations. For instance a gliding bird moves very differently from a walking soldier. The movement model takes care of this. It's role is to translate the three types of forces into movement.

MegaBoids provides a large set of different movement models but also allows you to code your own. See the [movement models page](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Movement-Models) for details, as well as the [technical reference](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference) to extend the plugin for your project specific needs.

# Representation
Games wouldn't be much without graphics and the same applies to your finely tuned boids. You spent hours creating these amazing AIs but what good is it if they are not rendered? There are multiple [different ways](#Alternative-representations) to go about presenting your entities on screen. MegaBoids provides a default implementation based on HISM ([hierarchical instanced static meshes](https://dev.epicgames.com/documentation/en-us/unreal-engine/instanced-static-mesh-component-in-unreal-engine#hierarchicalinstancedstaticmesh)). HISMs provide instanced rendering of static meshes with LOD support, giving you low GPU usage so you can have as all the entities you require on screen. 

To configure your boid representation, use the 'Representation infos' field in the config asset. The MegaBoids system supports having different representations for a single boid configuration. Each representation has an associated proportion, or weight, to control the relative proportion of each one spawning. On top of that, each representation can have up to 4 meshes to do a simple composition. Although it is available and sometimes useful, it is much better to use a single merged mesh to improve performance. You also need to keep in mind that the boids keep the same estimated boid size so their representation meshes should respect it. Nevertheless, each representation mesh has the following properties:

************************
*
* $\color{red}{Screenshot}$ of the representation config
*
************************

| Parameter | Description |
| :-------- | :---------- |
| Mesh | Static mesh used to render your boid. |
| Material overrides | Override for the materials of 'Mesh'. Same as the override in the Static Mesh Component. Order is important if 'Mesh' uses multiple materials. |
| Material custom data type | Struct type of your per-instance custom data. See [below](#per-instance-custom-data) for details. |
| Constant material update | Does your per-instance custom data need to be updated at every frame? This is mostly used for [animation](#animation). |
| Cast shadows | Does the boid cast shadows? |
| Use transform offset | Do you want to offset the 'Mesh' from it's pivot? This exposes a transform that will be applied to your boid representation. Note that this implies extra computations and it is therefore recommended that you move your mesh pivot instead. |
| Transform offset | If 'Use transform offset' is enabled, apply this transform to your boids representation. |

Since all boids share the same static mesh within a representation, it could look artificial and repetitive. You can change the look of each instance and add variety however, using [per-instance custom data](#per-instance-custom-data) in your shader. MegaBoids also offers mix-and-matching different boid configurations within the spawner. You can learn more on this feature in the [Spawners and Groups](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups) page.

## Per-instance custom data
Within a representation mesh settings, one particular property in your boid configuration is very useful for some extra features and adding natural variation to entities. As mentioned in the previous section, you can specify what struct to hold your per-instance custom data. This [feature of instanced static meshes](https://dev.epicgames.com/documentation/en-us/unreal-engine/instanced-static-mesh-component-in-unreal-engine#customdata) is used to add variety to your instances. Common use-cases include adding variations like changing color or size but more advanced scenarios can also be achieved, like vertex or shader animation.

Per-instance custom data takes the form of an array of 32-bit floats that is passed to the shader. We will not go into details on how to use custom data but MegaBoids will attach the provided struct to each entity. This data will get sent to the GPU on your behalf but, because it requires work to push the updated custom data to the GPU, it is not updated automatically. If you require updating it every frame (typically for [animation](#Animation)), you can use the 'Constant material update' flag and MegaBoids will do the heavy lifting for you. Otherwise, you need to flag your entity for update using a [Mass Entity command](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine). More details in the [technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference).

Initializing your custom data should be done in an [initializer](#Initialization).

### Animation
As mentioned previously, you can use per-instance custom data to animate your boids on the GPU, at the shader level. It is way beyond the scope of MegaBoids to offer a full fledged shader-based animation system. We would definitely like to offer such a solution in the future but haven't got to it yet. However, we demonstrate how it can be achieved in the demo to help get you started. You can see the bouncy balls and the fish (in the benchmarks) being animated with a simple shader as well as the butterflies implementing texture based vertex animation.

> [!IMPORTANT]
> [Requires C++](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Blueprint-support)
> 
> Because accessing data in Mass Entity requires writing C++, we consider this a more advanced and technical operation. Suffice to say that you can access your per-instance custom data to update it from within a driving or movement subprocessors, or any other [Mass Entity processor](https://dev.epicgames.com/documentation/en-us/unreal-engine/overview-of-mass-entity-in-unreal-engine). More details available in the [technical documentation](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference).

## Alternative representations
### Actors
Mass Entity is a framework that aims to move away from the actor-component model in order to achieve better performance. With that in mind, MegaBoids offers a representation solution based on instanced static meshes. We built this plugin with ambient AI in mind where static meshes are often prefereable while ensuring it is not limited to this particular use-case. Because Mass Entity offers a solution to attach actors to entities, we made sure to support this feature as well. To do so, you will have to use the 'Extra traits' field in your boid configuration. It is a bit more involved than setting up the static mesh so we [dedicated a page](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Actor-representation) to how to achieve this.

### Ghost boids
Most of the time you will want your boids rendered of course. However, it is absolutely valid to have "ghost" boids in some situations. Ghost boids are simply boids without a visual representation. Leave the representation infos empty or without a mesh and the boids will be simulated but not rendered. You can use such boids to drive [boids of another configuration](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups#group-composition). For instance, you could use the 'Follow the leader' driving subprocessor with ghost leaders and your "real" boids as followers, producing a coherent complex group behaviour that would be harder to achieve otherwise.
