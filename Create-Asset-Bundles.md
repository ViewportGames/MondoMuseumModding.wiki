Mondo Museum Mods are distributed as Asset Bundles. You can think of them as a .zip file of your mod folder, but in a format Mondo Museum can read and load very easily.

### AssetBundle Browser (_Window > AssetBundle Browser_)

Select menu item Window > Asset Bundle Manager
Configure:
There’s an existing asset bundle named “common” that contains assets already packaged with Mondo Museum. This is used to separate out game assets from your mod’s asset bundle. For example, if you use Mondo Museum’s Color Atlas texture in your mod, you don’t need to include that texture with your mod’s asset bundle because it’s already included in the game.
Your mod needs its own asset bundle. You can name this anything you want. Right-click and create a variant and name it “museum”. This is the file extension the game recognizes as a mod (the filename will be modname.museum).
When you are ready to publish your mod, you simply drag and drop the scriptable object files you’ve created from your project directory window into this asset bundle. You should see all the assets linked to that scriptable object added to the bundle with the indicator “auto”.
Build:
You will need to build asset bundles for both Windows and MacOS.
Select Windows. Right-click the Windows folder of your mod and select Copy Path. Paste this into the build path.
Do the same with OSX Universal and the OSX Universal folder path.
This will have created some “junk” asset bundles along with the important ones that contain your mod. You can manually delete the “common” and “Windows/OSX Universal” files, or Right click your ModBundleAsset folder and select Mondo Museum > Clean Asset Bundles to do it automatically.
You’re now ready to upload it to the Steam Workshop.