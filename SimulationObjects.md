# Simulation Objects

In PDSim you can customise PDDL types to create your own GameObject that represent an `object`. This is done by personalising the `PdSimSimulationObject` component that is automatically generated for each 'leaf' type in the type hierarchy. If no PDDL user type is defined, the `PdSimSimulationObject` component is generated for the `object` type.
For example the image below show the customization of the types for a simplified warehouse domain.
<p align="center">
  <img src="./img/types-example.png" alt="Create Simulation Window"/>
</p>

## Customising a Simulation Object

To customise a simulation object, navigate in the project folder under `_Simulations > *Simulation Name* > Objects`.
For example, the image below show where to find the `van` object.

<p align="center">
  <img src="./img/hierarchy-objects-highlight.png" alt="Create Simulation Window"/>
</p>

1. Expand the current simulation folder named after what you have specified as simulation name when creating a new scene ([Getting Started](GettingStarted)).
2. Double click on the object you want to customise. This will open a `prefab editor` in the scene view.

### Prefab Editor

<p align="center">
  <img src="./img/prefab-editor.png" alt="Prefab Editor"/>
</p>

1. The main scene view.
2. The root of the prefab, in this case the `truck` object. This is the object that will be instantiated in the scene when the simulation is run. Click on the `truck` object to select it, the inspector will show the `PdSimSimulationObject` components (3,4,5).
3. The `PdSimSimulationObject` component.
4. The `RigidBody` component. This is automatically added to the object and set as `Kinematic` to allow the object to be moved by the simulation.
5. The `Box Collider` component. This is automatically added to the object to allow the object to interact with other objects in the scene.
6. The variables of the simulation object. These are the variables that can be used in the animation graph to animate the object. These are automatically populated to hold references of the points and models of the object.
7. The Script Machine component. You can use this to create a custom logic that runs when you presse the play button.


### Add Components to Object Variables

The user can add components to the object variables to customise the object. For example, in the image the `truvk` object has several `Mesh Renderer` components to represent the wheels, the body and the door (point 2). The image below shows the components of the `body` of the van model. To add the Mesh Renderer component to the object variables, click on the `Add To Variables` button in the inspector as highlighted in the image.

<p align="center">
  <img src="./img/add-to-variables.png" alt="Add To Variables"/>
</p>

This will add the Mesh Renderer component selected to the object variables as shown in the image below. You can then use this in the animation graph to animate the object.

<p align="center">
  <img src="./img/variables-added.png" alt="Variables Added"/>
</p>

<!-- #### Points

To add a new point, right click on the `Points` object and select `Create Empty`. Then rename the new object to the name of the point. For example, in the image above a new point named `Cargo` has been created. If you click on the new point you can move it aorund the scene using the 3D axis gizmo.

#### Models

To add a new model, you can simply drag and drop a new model from the project folder into the `Models` object. For example, in the image above the body and wheels of the van have been added as models by dragging and dropping them from the project folder using the free model pack provided with PDSim (Assets > Models > ...).

**Note**: For PDSim automatical assign the reference of a model in the variable componet, the object directly under the `Models` object must have a `Renderer` component. -->

#### PdSimSimulationObject

<p align="center">
  <img src="./img/pdsim-simulation-object.png" alt="Simulation Object"/>
</p>

The `PdSimSimulationObject` component is automatically added for each object in the simulation. This shows the PDDL type attached to the object.

You can check `Use Nav Mesh Agent` to tell PDSim to execute every movement (with the provided nodes) using Unity's pathfinding system. This is useful if you want to use the `Translate To Object` or `Translate To Point` nodes to move the object around the scene (see: [Animations](Animations)).

You can provide a movement setting file to the `Movement Settings` field. You can create a new movement setting file by right clicking in the project folder and selecting `Create > PDSim Agents`. This will create a new movement setting file that you can edit in the inspector. If you click on the new create file the inspector will show the following:
<p align="center">
  <img src="./img/movement-settings.png" alt="Movement Settings"/>
</p>

- `Speed`: the speed of the agent.
- `Angular Speed`: the angular or turning speed of the agent.
- `Acceleration`: the acceleration of the agent.
- `Stopping Distance`: the minimum distance from the target at which the agent will stop.
- `Face Target`: if true the agent will face the target when it reaches it.

**Note**: If no movement setting file is provided, the agent will use the default settings.

#### Variables and Animation Graph

After the user added the components to the object variables, the user can create a custom logic that runs when the simulation starts, or when a predicate is added in the animation queue during the simulation. This is done by creating a custom logic in the `Script Machine` component.

<u>***Example***:</u> *Change random color of the van body on start.*

Click on the `Edit Graph` button to open the animation graph editor. The new window will show the following:
<p align="center">
  <img src="./img/animationgraph-start-example.png" alt="Variables"/>
</p>

This Script machine differs from the animation as is not populated with PDSim events (see: [Animations](Animations)). This is because the script machine is bound to the simulation object itself and not to a predicate. 
The event `On Start` is triggered when the simulation starts. The example use the change random color node provided by PDSim to change the color of the van body on start. The van body mesh is accessed using the node `Get Variable` that is automatically created if you drag and drop the variable in the graph editor.