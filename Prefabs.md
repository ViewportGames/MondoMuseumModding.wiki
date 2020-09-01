See the Prefabs included in the project's Examples folder for reference.

To create a Prefab you'll need a Mesh and Material for your item.

1. Drag your item's Mesh into the Scene.
2. Select it and zero out the Position on its Transform component.
3. Verify your Mesh has the correct rotation. If it doesn't, the best way to fix this is in your 3D modelling application and exporting it again. If you can't do that, see the Fixing Rotation section below.
4. Replace `Default-Material` on the Mesh Renderer with your Material.
5. Drag the item from the Hierarchy panel into your mod's Assets folder in the Project panel. On the Create Prefab prompt that appears, select the Original Prefab button.
6. Done!

***

**Fixing Rotation**

If your mesh has a wacky rotation and you want to fix it within Unity, you need to make the mesh a child of an empty GameObject before rotating it.

1. Right-click in the Hierarchy panel and select _Create Empty_.
2. Rename "GameObject" to whatever you want the Prefab to be named.
3. Select it and zero out the Transform component's Position.
4. Make your Mesh a child of this empty game object by dragging the Mesh onto it in the Hierarchy panel. Zero out the Mesh's Transform Position.
5. Select the Mesh and rotate it until it's in the correct orientation. The parent GameObject Rotation should always be 0.
6. Continue at Step 4 above, but you're creating the Prefab from the parent object this time, not the mesh.

