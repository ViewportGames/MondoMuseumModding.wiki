### Common Materials

> ℹ️ The common materials in the Unity Modding Project use the Standard shader, but if you use these on your meshes then in the actual game they will switch to a fancier (not open source) MatCap shader.

If you want your mesh to use a material/shader from the game, whether for visual consistency or as a gift to the draw call performance god, then simply use one of the textures in the Common Assets folder when UV unwrapping. If you then apply that Common Assets material to the mesh in Unity, the game will magically (actually Asset Bundle trickery) know to use one of Mondo Museum's materials with the fancy MatCap shader at runtime.

### Custom Materials

Get the **Free MatCap Shaders** plugin on the Unity Asset Store: [https://assetstore.unity.com/packages/slug/8221](https://assetstore.unity.com/packages/slug/8221)