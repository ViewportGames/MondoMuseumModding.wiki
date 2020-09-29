See "Animation & Particles" example provided in the Unity Modding Project.

**Looping Animations**

- **Set up your assets**
  - Create an `Animator Controller` asset (_Assets > Create > Animator Controller_), or duplicate the one in the example folder.
  - Create an `Animation` asset (_Assets > Create > Animation_), and in the inspector check `Loop Time`. This may also be referred to as an `Animation Clip`.
- **Set up the Animator Controller**
  - Open the Animator window (_Window > Animation > Animator_), and select your `Animator Controller` asset.
  - If you created a new Animator Controller asset: Right-click anywhere in the grid and select _Create State > Empty_. A transition from the Entry state will automatically be created.
  - Select the New State object that was created (or Default State if you duplicated the example), and in the inspector add your `Animation` asset to the `Motion` field.
  - You can have multiple animations if you want. Just create new animation states connected to the Entry state (_Right-click Entry > Make Transition_ and select your New State.)
- **Create The Animation**
  - See the [Animation Window Guide](https://docs.unity3d.com/Manual/AnimationEditorGuide.html) in the Unity Manual.
  - If you'd rather import an animation along with your mesh from your 3D software, you can do that too. Instead of creating a new `Animation` asset, you use the one that is imported. See [Animation From External Sources](https://docs.unity3d.com/Manual/AnimationsImport.html) in the Unity Manual.