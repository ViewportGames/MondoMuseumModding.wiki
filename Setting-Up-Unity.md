**1. Install Unity & Create Project**
* Download and install the Unity Hub: [https://unity3d.com/get-unity/download](https://unity3d.com/get-unity/download)
* Install **Unity 2019.4 (LTS)** from Unity Hub, with the modules **Mac Build Support (IL2CPP)** and **Windows Build Support (Mono)**. Both platform modules are required for publishing mods, regardless of your own operating system.
* Once Unity has installed, create a new project from the **Projects** panel, with your preferred Project Name and Location.

**2. Add Required Packages**

* In the Unity Package Manager (menu item _Window > Package Manager_), install the following packages: `Asset Bundle Browser`, `Editor Coroutines`, `Post Processing`, and `Unity Recorder`. You will have to select _Advanced > Show preview packages_ on the Package Manager in order to show `Unity Recorder`.

**3. Import the Mondo Museum Modding Unity Package**

* Download the latest release of `Mondo-Museum-Modding.unitypackage`: [https://github.com/ViewportGames/MondoMuseumModding/releases](https://github.com/ViewportGames/MondoMuseumModding/releases)
* Select menu item _Assets > Import Package > Custom Package..._ and choose the downloaded .unitypackage. Once it has unpacked in Unity, select "Import".