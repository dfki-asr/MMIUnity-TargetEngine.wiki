# MOSIM Integration to a Unity Target Engine

This repository contains the integration of different tools and functionalities to support Unity as a target engine. The MOSIM Framework operates by simulating agent behavior and motion outside of the actual project, which hosts the rest of the simulation (e.g. the scene, other dynamic objects, etc.) and provides the central tick. Thus, please first start a [deployed version of the MOSIM Framework](https://github.com/dfki-asr/MOSIM/wiki/Deployment-and-Integration) on your machine.

# Prerequisites
* Unity Editor 2019.4.x or 2020.3.x or 2021.3.x
* Visual Studio
* A running version of the [MOSIM Framework](https://github.com/dfki-asr/MOSIM/wiki/Deployment-and-Integration)

An example of the MOSIM integration can be found at the [MOSIM-Unity Repository](https://github.com/dfki-asr/MOSIM-Unity). 

To install the MOSIM framework to your Unity project, please add the following packages with the package manager. We recommend cloning and installing by a file path, as this allows for better debugging and development. It is, however, possible to directly install the packages from github. To install, open the package manager and click on the plus sign on the top left: 

<img src="https://user-images.githubusercontent.com/3863942/203271694-9f8af198-78eb-40e8-9d39-a4ea3190c35c.png" alt="image" width="50%">
<!-- ![image](https://user-images.githubusercontent.com/3863942/203271694-9f8af198-78eb-40e8-9d39-a4ea3190c35c.png) -->

* MMIUnity-CSharp: git@github.com:dfki-asr/MMIUnity-Core.git
* MMIUnity-TargetEngine: git@github.com:dfki-asr/MMIUnity-TargetEngine.git

# Initial Scene Setup
We assume, that there is a root game object. All of the children of the root game object can be tracked and connected to the MOSIM framework. This allows for additional game objects, which should not be considered by MOSIM (e.g. background objects). The root game object should contain the following components: 

* MMI Settings
* Simulation Controller
* Unity Scene Access
* Main Thread Dispatcher

It is possible to automatically setting up the root object, by selecting it in the hierarchy with the right mouse button and selecting MMI/MakeSceneRoot

<img src="https://user-images.githubusercontent.com/3863942/203382364-6b40a48f-006d-40c5-bbd7-de97c71f0d2f.png" alt="image" width="50%">
<!-- ![image](https://user-images.githubusercontent.com/3863942/203382364-6b40a48f-006d-40c5-bbd7-de97c71f0d2f.png) -->

## Setting up the Avatar
Each avatar in the scene needs to be connected using the "MMI Avatar" component. With this component, each avatar will register itself with the MOSIM framework and will be individually simulated as an agent by the behavior and motion simulation. The MOSIM framework will take over the simulation of this agent, including the full-body movements. 

Please connect the Root Transform to the character's root (most likely the transform of the game object) and the pelvis transform to the transform of the pelvis joint. The MOSIM Framework utilizes a transfer skeleton to communicate movements between different components. To configure the retargeting solutions, please create a retargeting configuration file for your avatar using the [Retargeting Configurator](https://github.com/dfki-asr/MOSIM-Unity/wiki#retargeting-configurator), copy it to your project and link it in the "Configuration File Path". 

<img src="https://user-images.githubusercontent.com/3863942/203383693-0f438710-1420-44b2-812e-b3ae6b4c9996.png" alt="image" width="50%">
<!-- ![image](https://user-images.githubusercontent.com/3863942/203383693-0f438710-1420-44b2-812e-b3ae6b4c9996.png) -->





