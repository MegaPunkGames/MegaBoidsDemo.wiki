# Boid configuration
In MegaBoids, the core configuration of your entities takes place in a [Data Asset](https://dev.epicgames.com/documentation/en-us/unreal-engine/data-assets-in-unreal-engine), the 'Boid configuration data asset' (See C++ class $\color{red}{[UMegaBoidsBoidConfigDataAsset]}$). As expected, the data asset is meant to define the shared parameters of a type of boid. We mentioned [earlier](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Basic-concepts) that boids movement start with alignment, cohesion and separation and the data asset is where we can configure these properties' relative importance. You will spend a fair amount of time tweaking the strength of these forces but the boid config data asset also holds other important properties: 

| Parameter | Description |
| :-------- | :---------- |
| Boid size | Radius of the boid sphere |
| View angle | Angle of the area the boid can see in front of him, in degrees. Along with 'View distance', this will determine which neighboring boids are used to compute steering forces. <br> I.E. 180 degrees means the boids will see everything in front of him. 90 means a 90 degree angle cone, etc. |
| View distance | Maximum distance to which a boid can see his neighbors. Along with 'View angle', this will determine which neighboring boids are used to compute steering forces. |
| Representation infos | If you are rendering your boids as static meshes, this is where you would configure them. More details [below](#Representation). |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |
| Boid size | Radius of the boid sphere |

## Moving boids

### Environment Specific Forces

### The Movement Model

<a name="Representation"></a> ## Representation

### Animation
