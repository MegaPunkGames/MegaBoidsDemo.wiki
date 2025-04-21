# Spawners
In the previous pages, we explained the different elements that come together to create movement in a boid. Multiple times, we mentionned thae fact that some boid properties does not belong in the [boid configuration data asset](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid). Most of the time it is because he boid needs some reference to a level actor or we want them to have environment specific behavior. To do so, we can specialize our boid configuration from inside the level, through it's spawner.

MegaBoids spawners are an actor class that you will instanciate in your level in order to spawn a [group of boids](#Groups). When we spawn a batch of boids, we are actually spawning a group. Boid groups share a set of properties for the duration of their lifetime. It includes their bounding box, an optional space partition and specialized driving subprocessors among others. The whole set of properties is listed below:

************************
*
* $\color{red}{Screenshot}$ of the spawner properties
*
************************

| Parameter | Description |
| :-------- | :---------- |
| Spawn on BeginPlay | Should it automatically spawn the group on BeginPlay? |
| Spawn configs | List of boid configurations to spawn within the group. |
| Initializer subprocessors | List of [initializers](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid#Initialization) used to setup the boids in the spawned groups. |
| Driving subprocessors | List of [driving subprocessors](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Driving-subprocessors) to specialize the boids in the spawned groups. |
| Obstacles | List of environment obstacles used for [avoidance](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid#Avoidance). |
| Use space partitioning | Should the spawned boid groups use a space partition? More details [below](#Space-partition) |
| Grid cell size factor | If using a space partition, multiplier on the size of the boid to use for the space partition grid cell sizes. |
| Max boids per grid cell | If using a space partition, the maximum number of boids tracked in a cell. |

# Space partition

# Groups