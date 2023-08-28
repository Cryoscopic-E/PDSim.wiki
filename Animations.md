# Animations

This section of the documentation describes how to create animations using Unity's visual scripting tool.

## Creating Animations

To create an animation a predicate start by navigate in the hierarchy under `Animations` like in the image below:
<p align="center">
  <img src="./img/hierarchy-anim-highlight.png" alt="Create Simulation Window"/>
</p>

Click on the `Animations` object, the inspector will show the following:
<p align="center">
  <img src="./img/animationslist.png" alt="Create Simulation Window"/>
</p>

#### Fluent Animations

The image above shows the `Fluent Animation` that is a component that allows the user to create animations for a specific fluent. In the example we are using `Sokoban` as the planning problem.
Each Fluent Animation has:
1. The compenent itself, one for each fluent
2. The fluent description as PDDL
3. The attached animation graph

#### Creating an Animation Graph

To create an animation graph, click on the `+` button on the `Fluent Animation` component for the predicate you want to create the animation for. This will prompt a modal window to help you create the animation graph.
<p align="center">
  <img src="./img/create-animation.png" alt="Create Simulation Window"/>
</p>

1. The name and parameters of the predicate animated
2. If the animation is of a negative fluent (e.g. `(not (at ?t ?l))`)
3. Select the type of each parameter to filter the objects in the scene (e.g. `?t` is of type `thing` therefore the animation will work for both `player` and `stone` and `?l` is of type `location`)

Click `Create` and the animation graph will be created and attached to the `Fluent Animation` component and a new object will be created under the `Animations` object in the hierarchy.

## Editing an Animation Graph

To edit an animation graph, click on the the new object created under the `Animations` object in the hierarchy:
<p align="center">
  <img src="./img/hierarchy-fluent-hightlight.png" alt="Create Simulation Window"/>
</p>

The inspector will show the following:
<p align="center">
  <img src="./img/animation-inspector.png" alt="Create Simulation Window"/>
</p>

1. Create custom variables to be used in the animation graph
2. The animation graph itself as `Script Machine` component
3. The description of the animation grapth and the details of the predicate animated
4. Click on the `Edit Graph` button to open the animation graph editor

#### Animation Graph Editor

The animation graph editor is a visual scripting tool that allows the user to create animations for a specific predicate. The editor is based on [Unity's Animation Graph](https://docs.unity3d.com/Packages/com.unity.visualscripting@1.7/manual/vs-interface-overview.html).

PDSim automatically create 3 basic nodes for each animation graph:
<p align="center">
  <img src="./img/animationgraph-0.png" alt="Create Simulation Window"/>
</p>

1. `Action Effect Event`, it's an event that is triggered whenever a predicate is added in the animation queue during the simulation (both init and action's effects)
2. Subgraph, it's a subgraph that contains the animation logic.
3. `Action Effect End Event`, it's an event that is triggered whenever the animation logic is completed.

The connections between the nodes are automatically created by PDSim. **Don't delete** them or the animation won't work, or **rember to recreate** them if you wish to add logic between the events.

#### Animation Definition

Double click on the `Subgraph` node to open the animation definition:
<p align="center">
  <img src="./img/animationgraph-1.png" alt="Create Simulation Window"/>
</p>
 
1. The data of the predicate animated (e.g. `?t - thing` and `?l - location`) passed as GameObjects.
2. Graph variables that can be used in the animation logic.
3. Connection on the animation node using the predicate paramenters (e.g. `?t` and `?l`).
4. One of PDSim's custom node.
5. Connection to the output of the animation graph. (**Don't delete** it or the animation won't work, or **rember to recreate** it if you wish to add logic between the events).

For an exhaustive list of the nodes available in the animation graph editor see [Unity's VS Nodes](https://docs.unity3d.com/Packages/com.unity.visualscripting@1.7/manual/vs-nodes.html).
Also PDSim provides some custom nodes to help the user create animations, that are described in the next section.
You can use the nodes by right clicking on the graph and selecting `Add Node > PDSim > Animations > ...` or by typing the name of the node in the search bar.

## PDSim's Animation Nodes

This section describes the custom nodes provided by PDSim to help the user create animations.
<u>**Note: You don't need to use these nodes to create animations, you can use any node provided by Unity's VS. These nodes are for helping rapidly prototype a visualisation of the planning problem if you are a beginner and don't now Unity**</u>

### Translate To Object
<p align="center">
  <img src="./img/animation-translatetoobject.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. The `GameObject` that will be translated
4. The offset of the translation for the moving object
5. The target `GameObject` that will be used as reference for the translation
6. The offset of the translation for the target object
7. Wheter the vertical component of the translation should be executed first
8. The duration of the translation in seconds
9. The end Vector3 of the translation, can be used for other nodes


### Translate to Point
<p align="center">
  <img src="./img/animation-translatetopoint.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. The `GameObject` that will be translated
4. The offset of the translation for the moving object
5. The target `Vector3` that will be used as reference for the translation
6. Wheter the vertical component of the translation should be executed first
7. The duration of the translation in seconds
8. The end Vector3 of the translation, can be used for other nodes

### Spawn Object
<p align="center">
  <img src="./img/animation-spawnobject.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. The `GameObject` that will be spawned (prefab)
4. New name of the spawned object
5. Parent of the spawned object
6. The position of the spawned object
7. The rotation of the spawned object


### Random Color
<p align="center">
  <img src="./img/animation-randomcolor.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. `Renderer` component of the object that will change color

### Play Sound Effect
<p align="center">
  <img src="./img/animation-soundeffect.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. The `AudioSource` component of the object that will play the sound
4. The sound effect to play (AudioClip from Unity's assets)
5. The volume of the sound effect
6. The pitch of the sound effect



### Play Particle
<p align="center">
  <img src="./img/animation-playparticle.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. `ParticleSystem` component of the object that will play the particle
4. Position of the particle system
5. Rotation of the particle system


### Change Sprite
<p align="center">
  <img src="./img/animation-changesprite.png" alt="Create Simulation Window"/>
</p>

1. Previous node
2. Next node
3. `SpriteRenderer` component of the object that will change sprite
4. The new sprite
