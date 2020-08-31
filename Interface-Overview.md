> ℹ️ If you've never used Unity before, you may want to check out this [Using the Unity Interface](https://learn.unity.com/tutorial/using-the-unity-interface) tutorial before continuing.

### Project Pane Folders
**📁 Common Assets**: Several textures, materials, and shaders used in the base game are included here. By using these assets on your mod's meshes they will look consistent with the other items in the game. If you want to modify anything in here you must duplicate it first and put it in your mod folder. These assets represent what exists in the base game, so changing them won't have any effect on your mod and might break things.

**📁 Examples**: The Mesh, Prefab, and Data assets for different item types can be found here. You can refer to them to see how they're set up when creating your own.

**📁 Mods** (see [Create An Exhibit Item Mod](https://github.com/ViewportGames/MondoMuseumModding/wiki/Create-An-Exhibit-Item-Mod)): This is where your mods and their associated assets go. 

**📁 Scripts**: These scripts are for the modding Unity project, and Mondo Museum's item data structures. Unfortunately modding new code into Mondo Museum is not supported, so changing anything in these scripts will break the game and the modding project.

**📁 Steamworks 2.3.2**: The API for the Steam Workshop Utility that lets you publish mods. You don't need to touch this.

**📁 Packages** (see [Setting Up Unity](https://github.com/ViewportGames/MondoMuseumModding/wiki/Setting-Up-Unity)): The Unity Packages required by the Mondo Museum Modding Project. It should contain **Asset Bundle Browser** and **Editor Coroutines**, and can be ignored.


Links to pages for creating a mod using existing assets

Creating Meshes

Exporting a Mesh
Modelling Best Practices
Modelling Software Tutorials

Creating Textures

Exporting a Texture
Texture Best Practices
Image Editing Software Tutorials

Building a Mod with Unity Asset Bundles

Setting up the asset bundle
Building the asset bundle

Publishing to Steam Workshop