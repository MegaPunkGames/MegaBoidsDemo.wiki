# Driving subprocessors
Driving subprocessors are aptly named since they are meant to provide conscious driving forces. Steering forces by themselves leave you with a pack of useless, floating entities since nothing is driving them forward. In nature, birds flap their wings and fish wag their tail to move forward; they have some mechanism to produce a propulsion force. The driving subprocessors are meant to provide both steering and propulsion.

Steering and propulsion forces are different because there is no restriction on the direction of propulsion forces whereas steering forces are limited to the YZ plane. Propulsion is not limited to the forward direction because living being can also strafe or jump sideways. Therefore, we do not want to limit these forces to a single direction and it will be the movement model's responsibility to handle this properly. We also do not want to restrict where you define these forces because some are part of the basic movement of the boid but oftentimes it's environment or use-case specific. Therefore, you can determine driving subprocessors on both the data asset and on the [spawner](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups).

## "Idle" Driving Forces
On the boid [config data asset](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Anatomy-of-a-boid#boid-configuration), you will find a list of driving subprocessors. These define the idle, or default, forces to apply to your boid. You will want to avoid subprocessors that require environment data, like a spline to follow, or those that involve coordination between different boid configurations. Those would be [specialized driving forces](#Specialized-Driving-Forces), but most entities in a group have some form of basic movement. Butterflies flap their wings aimlessly, bunnies jump at irregular intervals, etc. As a general rule, you do not want to have too much movement in your idle forces because it makes specialization harder. You should also aim to have some level of noise or randomness to make it feel more natural. Be creative, you have the tools within MegaBoids to create complex movement!

![image](https://github.com/user-attachments/assets/0a14558d-d177-4ad2-83fd-5b9fd8936292)

## Specialized Driving Forces
Once you have defined an acceptable basic movement for your entities, you might also need to give them environmental context. Doing so requires references to actors or components in your level. Therefore, it needs to be setup in the level too and the proper location turns out to be the MegaBoids [spawner actor](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Spawners-and-groups).

![image](https://github.com/user-attachments/assets/98db3689-ec45-45ab-87c5-8178cbf4bd61)

Specialized driving forces can be applied to all your spawner configurations or only to some of them. To configure which boids get which subprocessors, you can use the configuration selector that is attached to every specialized driving subprocessor within the spawner.

Note that we take no precautionary measure to ensure you only use specialized subprocessors in the spawner and vice versa. The reason is that you might want some basic driving forces to only apply in a specific level, but also because we trust you to be intelligent and not add a subprocessor requiring a reference you cannot set inside your data asset. We might change that in the future for clarity.

# Available Subprocessors
MegaBoids provides a number of driving subprocessors out of the box, see the list below. To create your own, see the [technical reference](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference)

> [!Important]
> More driving subprocessors will be developed as we move towards Beta and final release. Feel free to [contact us](mailto:contact@megapunkgames.com) with your requests. This valuable feedback will drive our efforts and is one of the reasons we are releasing in Alpha.

| Subprocessor | Details |        |
| :----------- | :------ | :----- |
| Constant | <p>Constant, uniform force<p>**<ins>Properties</ins>**<br>_Forces_: List of force vectors in local space. | ![image](https://github.com/user-attachments/assets/b2d7c4e9-402f-4a8a-8db4-01e9f275a8a6) |
| Impulse | <p>Provides a single frame of randomized force when the selected trigger is activated.<p>**<ins>Properties (for each element in list)</ins>**<br>_Direction_: Direction of the impulse in local space.<br>_Variance (degrees)_: Angle of a cone  in _local direction_ within which the local force will be randomized.<br>_Min/Max impulse strength_: Strength of the impulse.<br>_Trigger_: The trigger that will activate the impulse. | ![image](https://github.com/user-attachments/assets/b4aa8e5b-0ef0-4f5f-bc51-e632b7b924d3) |
| Burst | <p>Static force applied every frame after the trigger is activated, for a random duration.<p>**<ins>Properties (for each element in list)</ins>**<br>_Force_: Force to apply, in boid local space.<br>_Min/Max Duration_: Range for random duration.<br>_Trigger_: The trigger that will activate the burst. | ![image](https://github.com/user-attachments/assets/19ef2903-9cd8-4e0b-88d4-751eef6ea247) |
| Random Forward | <p>Random force applied in the boid's forward vector direction.<p>**<ins>Properties</ins>**<br>_Min/Max Force Strength_: Random range of the force to apply. | ![image](https://github.com/user-attachments/assets/b25854dd-ca0c-42d7-8433-4e639f225019) |
| Follow path | <p>(Specialized) Reach a point moving on a spline.<p>**<ins>Properties</ins>**<br>_Spline Path_: The spline on which our target location will move<br>_Path Traversal Speed_: Speed at which the point moves on the path.<br>_Boids Force Strength_: Strength of the force to reach the target location. | ![image](https://github.com/user-attachments/assets/ab8b1cd5-8a36-4db5-aff0-7d80923a3962) |
| Leader | <p>Marks the boid as a leader, to be followed by boids using the 'Follow the Leader' subprocessor. |  |
| Follow The Leader | <p>Followers will look for neighbors that are tagged as leaders and will follow them. Requires at least 2 boid configurations on the spawner.<p>**<ins>Properties</ins>**<br>_Behaviour_: Boid following behavior (chase or intercept).<br>&nbsp;&nbsp;&nbsp;&nbsp;Chase: Aim for the leader boid location;<br>&nbsp;&nbsp;&nbsp;&nbsp;Intercept: Aim for the predicted boid location based on our current velocity.<br>_Leader Search Distance Factor_: Multiplier on boid size at which boids will search their surroundings for a leader. Boid 'view angle' is not considered.<br>_Max Follow Force Strength_: Max strength of the force. Final force is scaled based on distance to target. | ![image](https://github.com/user-attachments/assets/351e1827-1951-4850-b710-d0366ce635e3) |
| Sequence | <p>Linear/Sequential state machine. Goes from state to state applying the provided subprocessors. The boid will switch to the next state when the trigger gets activated. Loops back to first state after completing the last.<p>**<ins>Properties</ins>**<br>_Start At First_: Start at the first state? Or randomly?<br>_States_: List of states, ordered.<p>For each state:<br>&nbsp;&nbsp;&nbsp;&nbsp;_Driving subprocessors_: Driving forces to apply while in this state.<br>&nbsp;&nbsp;&nbsp;&nbsp;_Trigger_: Trigger that will move the state machine to the next state on activation. | ![image](https://github.com/user-attachments/assets/1e17a1df-250e-44af-9f66-55eded408350) |

## Triggers
In the above driving subprocessors, many use a trigger to determine applicability or to activate an action. Triggers are a general purpose mechanism which evaluate some state and return an activation boolean (true/false). They can be used for various situations to trigger behaviors in your boids, like changing the state of a driving subprocessor. MegaBoids provides multiple triggers out-of-the-box. To create your own, see the [technical reference](https://github.com/MegaPunkGames/MegaBoidsDemo/wiki/Technical-reference).

| Trigger   | Details     |        |
| :-------- | :---------- | :----- | 
| Delay | <p>Waits for a random amount of time to pass.<p>**<ins>Properties</ins>**<br>_Min/Max Delay_: Range of time to randomly wait before triggering once. | ![image](https://github.com/user-attachments/assets/6b58dc8e-f75d-4067-800c-af06a5d24ecf) |

> [!Important]
> More triggers will be developed as we move towards Beta and final release. Feel free to [contact us](mailto:contact@megapunkgames.com) with your requests. This valuable feedback will drive our efforts and is one of the reasons we are releasing in Alpha.
