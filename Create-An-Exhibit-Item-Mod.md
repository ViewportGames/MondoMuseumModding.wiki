How To Create An Exhibit Item

![](https://i.ibb.co/L5510xd/mod-projectpanel.png)

> ℹ️ The Project panel doesn't look like the above image in the default Unity interface layout, but this way you can see all of the folders and files at once.

**📁 Mods**: Contains folders for each of your mods, and the Baby Yoda Example mod. You shouldn't have separate Unity projects for each mod you make--they can all exist in here.

**📁 Mods/Baby Yoda Example**: A mod folder containing sub-folders Assets and BundledDataContent. The image in here named `BabyYoda_WorkshopThumbnail` is uploaded to the Steam Workshop when publishing your mod. You can also put any LICENSE files in here, if applicable.

**📁 Mods/Baby Yoda Example/Assets**: The assets folder contains the "content" of your mod that is loaded in the game.
- **BabyYoda_IconSprite**: The icon used in the game UI for this exhibit item.
- **BabyYoda_Prefab**: The exhibit item as it appears in the game.
- **BabyYoda_ScriptableObject**: Scriptable Objects as they're used in Mondo Museum mods are basically a game item as data structure. This is where you give it a name, description, size, etc. and tell it which IconSprite and Prefab to use. A single mod can of course have multiple exhibit items if you make multiple Scriptable Objects.
- **BabyYoda_Material/Texture**: This BabyYoda model has a unique texture instead of using one that appears in the base game.
- **BabyYoda_Mesh**: The exhibit item mesh, used in the Prefab with a material applied to it.

**📁 Mods/Baby Yoda Example/BundledDataContent**:
- The mod's asset bundles, created when you're ready to upload it to the Steam Workshop. See [How To: Create Asset Bundles](https://github.com/ViewportGames/MondoMuseumModding/wiki/Create-Asset-Bundles).