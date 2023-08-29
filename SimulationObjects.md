# Simulation Objects

In PDSim you can customise PDDL types to create your own GameObject that represent an `object`. This is done by personalising the `PdSimSimulationObject` component that is automatically generated for each 'leaf' type in the type hierarchy. If no PDDL user type is defined, the `PdSimSimulationObject` component is generated for the `object` type.
For example the image below show the customization of the types for a simplified warehouse domain.
<p align="center">
  <img src="./img/types-example.png" alt="Create Simulation Window"/>
</p>

## Customising a Simulation Object

To customise a simulation object, navigate in the project folder under `_Simulations > *Simulation Name* > Objects`.
For example, the image below show where to find the `van` object for the `robot warehouse` domain.
<p align="center">
  <img src="./img/hierarchy-objects-highlight.png" alt="Create Simulation Window"/>
</p>

1. Expand the current siumaltion folder named after what you have specified as simulation name when creating a new scene ([Getting Started](GettingStarted)).
2. Double click on the object you want to customise. This will open a `prefab editor` in the scene view.

### Prefab Editor

<p align="center">
  <img src="./img/prefab-editor.png" alt="Prefab Editor"/>
</p>

1. The main scene view.
2. The root of the prefab, in this case the `van` object. This is the object that will be instantiated in the scene when the simulation is run. Click on the `van` object to select it, the inspector will show the `PdSimSimulationObject` components (5,6,7).
3. The `Points` object is a child of the simulation object and contains the points that can be used to move the object and points that represent particular areas of the objets. For example the van had a `Cargo` point that will be used to animate the box loading and unloading. A `Base` point that is used as a offset reference to animate the van moving.
4. The `Models` object is a child of the simulation object and contains the models that will be used to represent the object in the scene. In this case the mesh of the van is divided in `body` and `wheels`. These can be used in animation to change colour, animate the wheels rotation, etc.
5. The `PdSimSimulationObject` component.
6. The variables of the simulation object. These are the variables that can be used in the animation graph to animate the object. These are automatically populated to hold references of the points and models of the object.
7. The Script Machine component. You can use this to create a custom logic that runs when you presse the play button.

#### Points

To add a new point, right click on the `Points` object and select `Create Empty`. Then rename the new object to the name of the point. For example, in the image above a new point named `Cargo` has been created. If you click on the new point you can move it aorund the scene using the 3D axis gizmo.

#### Models

To add a new model, you can simply drag and drop a new model from the project folder into the `Models` object. For example, in the image above the body and wheels of the van have been added as models by dragging and dropping them from the project folder using the free model pack provided with PDSim (Assets > Models > ...).

**Note**: For PDSim automatical assign the reference of a model in the variable componet, the object directly under the `Models` object must have a `Renderer` component.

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

<p align="center">
  <img src="./img/variables-and-graph.png" alt="Variables"/>
</p>

The variables of the simulation object are automatically populated to hold references of the points and models of the object. These can be used in the animation graph to animate the object.
These can be used in the animation graph by dragging and dropping them from the inspector into the graph editor.

<u>***Example***:</u> *Change random color of the van body on start.*

Click on the `Edit Graph` button to open the animation graph editor. The new window will show the following:
<p align="center">
  <img src="./img/animationgraph-start-example.png" alt="Variables"/>
</p>

This Script machine differs from the animation as is not populated with PDSim events (see: [Animations](Animations)). This is because the script machine is bound to the simulation object itself and not to a predicate. 
The event `On Start` is triggered when the simulation starts. The example use the change random color node provided by PDSim to change the color of the van body on start. The van body mesh is accessed using the node `Get Variable` that is automatically created if you drag and drop the variable in the graph editor.