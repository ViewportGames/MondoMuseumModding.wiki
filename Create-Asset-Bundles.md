Mondo Museum Mods are distributed as Unity Asset Bundles. You can think of them as a .zip file of your mod folder, but in a format Mondo Museum can read and load very easily.

**AssetBundle Browser** (_Window > AssetBundle Browser_)

**Configure**

![](https://i.ibb.co/1b7rBF4/assetbundles-configure.png)

- **Create a new asset bundle**
  - Right-click inside the panel that contains `common` and select _Add new bundle_ from the context menu. Rename it from "newbundle" to whatever you'd like.
  - Right-click the bundle you've just created and select _Convert to variant_. Name this new child item "museum".

  - > ℹ️ The variant name is effectively a file extension, so the asset bundle will appear as `modname.museum` on your computer. This .museum extension is needed so the game will know this is a mod and to load it into the game.

- **Add assets to the bundle**
  - Simply drag the Scriptable Object(s) that make up your mod from the Project panel on to the `museum` child item of your bundle (If you dragged it on to the parent item by mistake, delete the "newbundle" variant it created). All of your mod's other assets (textures, meshes, etc) should be automatically added to the asset list. You can also drag Scriptable Objects directly into the asset list instead of onto the `museum` item as long as you have it selected.
  - > ℹ️ In the example image, the Bundle column tag for the BabyYoda_ScriptableObject asset is "babyyoda.museum" because it was manually added. Every asset that this Scriptable Object references was also be pulled in with "auto" in the Bundle column. You can also manually add every asset, but the "auto" method makes sure only the required assets are included without you having to think about it too much.

**Build**

![](https://i.ibb.co/PYbtG8S/assetbundles-build.png)

- **Build Target:** Since Mondo Museum has players on both MacOS and Windows, you will need to build your mod's asset bundle once for each platform. The two build targets that are used are **Standalone Windows** and **Standalone OSX Universal**.

- **Output Path**: Your mod folder contains the folder `BundledDataContent` with two empty folders inside it named `OSX Universal` and `Windows`. Right-click that `OSX Universal` or `Windows` folder according to the Build Target you're doing, select _Copy Path_ from the context menu, then paste it in Output Path.

- **Other Settings**: No changes need to be made to the default settings. All of the checkboxes should be off, with Standard Compression (LZMA) selected.

- **Build Button**: This shouldn't take too long, but Unity may appear to hang for a couple of seconds during the build process. And don't forget to do it for both Windows and OSX Universal!!!

**Final Steps**

![](https://i.ibb.co/F8dpff8/assetbundles-cleanup.png)

The build process will have created some "junk" asset bundles along with the important ones that contain your mod.

In the above image you can see the OSX Universal folder contains only two items: `babyyoda` and `babyyoda.museum`. These are the only files actually needed. `common`, `common.data`, `Windows`, and `OSX Universal` should be deleted. You can do this manually or right-click the folder and select _Mondo Museum Helpers > Cleanup Bundles_ from the context menu.

> ℹ️ The reason we have a `common` asset bundle that is built and then immediately deleted is so that assets in the base game can be used without being duplicated and added to your mod's asset bundle, adding unnecessary texture memory overhead. If you look at the `common` bundle on the AssetBundle Browser Configure tab, you'll see it contains assets I've indicated are already in the base game. And since they're already present in this bundle, when creating your mod's bundle the AssetBundle Browser will know that those assets can be skipped.

You’re now ready to upload your mod to the Steam Workshop!
