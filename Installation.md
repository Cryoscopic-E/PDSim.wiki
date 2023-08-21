# How To Install PDSim

This guide will help you install PDSim and the backend server on your computer.  The backend server is required to run PDSim in the Unity editor.  The backend server is a Python program that runs in the background and communicates with the Unity editor. The backend server is not required to run PDSim in a standalone build.

## Prerequisites

PDSim requires Python 3.8 or higher.  You can download Python from [python.org](https://www.python.org/downloads/).  PDSim also requires the following Python packages:

* unified-planning
* pyzmq
* requests

You can install these packages using pip:

```bash
pip install unified-planning[engines] pyzmq requests
```
This will install the latest version of unified planning and all the default planners supported. The request package is used to call the planning.domains solver API if the user chooses to use that planner.

## Installing PDSim

### Backend Server

To install the backend server, clone the repository to your computer:

```bash
git clone https://github.com/Cryoscopic-E/PDSim-Backend
```

Then, navigate to the `PDSim-Backend` directory and run the following command:

**Windows:**

```bash 
py server_upf.py
```

**Linux/MacOS:**

```bash
python3 server_upf.py
```

### Unity Project

PDSim requires Unity 2022.3.4f1 or higher.  You can download Unity from [unity3d.com](https://unity3d.com/get-unity/download). Once you have Unity installed, clone the repository to your computer:

```bash
git clone https://github.com/Cryoscopic-E/PDSim
```

Then, open the project in Unity by selecting the `PDSim` folder.
