***
### Prerequisites
- Unity 2019.2.6 **[[Unity download archive](https://unity3d.com/get-unity/download/archive)]**
- KarlsonLevelTools.unitypackage Unitypackage **[[Releases](https://github.com/Jor02/KarlsonLevelImporter/releases/)]**

***

### Making your level
1. After creating a new Unity project, Import the KarlsonLevelTools package by right clicking in the project tab and going to `Import Package->Custom Package...`

   ![](https://i.imgur.com/Zp5ZJN9.png)

2. Now we'll create a new Level Object by right clicking and clicking on `Create->Custom Level`

   ![](https://i.imgur.com/FI5L4gl.png)

3. In the inspector tab fill in the all level properties:
   - **Level Name**: The name that will show up in the mod.
   - **Author**: Currently unimplemented.
   - **Thumbnail**: The image that will show up in the level selector, This should be 16:9 (like 1920x1080) and will be scaled to 960x540.
   - **Level Scene**: The Unity scene that will be build into the level
   ***
   ![](https://i.imgur.com/SFZqGe4.png)
![](https://i.imgur.com/3FnLFX1.png)

4. In the scene hierarchy remove the `Main Camera`

   ![](https://i.imgur.com/ZiwtzEg.png)

5. Go to `GameObject->3D Object->Cube` and in the inspector tab set the cube's position to `0, 0, 0` scale to `20, 5, 20`

   ![](https://i.imgur.com/NLV0uEA.png)
   ![](https://i.imgur.com/0MN8deZ.png)

6. With the cube selected click on the layers menu in the inspector tab and click on `Add Layer...`

   ![](https://i.imgur.com/HAEVY18.png)

7. Set layer 9 to `Ground`

   ![](https://i.imgur.com/Lvseat2.png)

8. Click select the cube and set the layer to `9: Ground`. This will make sure the player can collide with the object.

9. In the project tab go to `Karlson Level Tools/Prefabs/` and drag and drop `PlayerStart` and `Milk` to the scene and on top of the cube.

   ![](https://i.imgur.com/q6dQYOi.png)

10. In the project tab right click and press on `Build to Level Asset Bundle` this will build your level to a file the mod will be able to read.
11. In the project tab right click, click on `Show in Explorer`, to `Bundles/`. You can copy/move `[your level name].klf` to your `.../Karlson/levels/` directory to play it!