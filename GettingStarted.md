# Getting Started

This guide will show you how to setup your first plan visualisation. This guide assumes you have already setup PDSim and its backend server (see [Installation](Installation.md)).

## Setup a new Scene

Navigate to the top bar and select `PDSim > Create Simulation`. This will show a popup window that will allow you to set the simulation name and provide the domaind and problem files paths.
This will also check if the PDSim server is running and if not will prompt a warning message.
If the server is running you will see a window like this:

<p align="center">
  <img src="./img/newsim_window.png" alt="Create Simulation Window"/>
</p>

### Unity Simulation Components
When you click `Create` a new scene will be created automatically with the simulation and the planning problem parsed components saved under the `Assets/_Simulations` folder.
For example:

<p align="center">
  <img src="./img/simdata.png" alt="Simulation Components"/>
</p>

The example simulation `Blocks Demo` contains the following components:
<ul>
<li> Data: contains the parsed domain and problem pddl elements</li>
<ul>
  <li>Actions</li>
  
  <li>Custom Types</li>
  <li>Fluents</li>
  <li>Plan</li>
  <li>Problem</li>
</ul>
<li> Objects: the PDDL typed the user can customise</li>
<li> Unity's Simulation Scene </li>
</ul>

