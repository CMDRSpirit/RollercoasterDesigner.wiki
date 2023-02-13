This page guides you through the following steps to import a coaster made with NoLimits 2 to the Unity Rollercoaster Designer.
It is very simple and should only take a few minutes.

Prerequisites:
- NoLimits 2 (Demo version works too, but not for third party coasters)
- [Blender](https://www.blender.org/)
- [Blender LWO Importer](https://github.com/nangtani/blender-import-lwo)

Basic steps:
- Export from NL Editor
- Blender file format conversion
- Import to Unity
- Define track behaviour and segments

## 1. NL Editor
Open your park / coaster in the NL Editor. Go to `Advanced -> Light Pattern Creator`. There, you look at the `Scene Object` tab and set it up like this:

![image](https://user-images.githubusercontent.com/33422437/218431286-a086b49e-8428-435e-aa7f-51b38082c2c1.png)

Then you click `Generate` and select a folder.

You are now finished with the NL Editor!

## 2. Blender
Open Blender and clear the scene (Is not crucial, but makes everything look cleaner).

**!!!Make sure the LWO Importer is enabled in the preferences!!!**

Go to `File -> Import -> LightWave Object` and select your folder where the previously generated files are located.
Search for the `.lwo` file and import it (Probably called `altpac_obj.lwo`).

Select the main track, go into edit mode and delete the 4 end cap faces of the mesh, looking like this:

![image](https://user-images.githubusercontent.com/33422437/218434174-1dfa312b-3066-4630-ae36-2c3e4b5b058b.png)

Then go to `File -> Export -> Wavefront (.obj)` and store it somewhere relative to your root folder of the Unity project (This is where the `Assets` folder is located). I suggest a folder structure like `NL2/*CoasterName*/*.obj`. This way it is not in the Assets folder and it gets not loaded by Unity. We also don't need the files after importing.

Done with Blender!!!

## 3. Import to track
Create a new empty object and add the `NL2OBJ Importer` script to it. This automatically add a `Coaster Track`. Next, set up your default track and material and you should get a straight track in the editor again.

Next, set the file path to where your .obj file is located and setup the `Skip Vertices` and `Scale` parameters.

![image](https://user-images.githubusercontent.com/33422437/218436409-b02df5f6-65cd-4905-b41c-162fdefaa526.png)

`Skip Vertices`: Defines the resolution of the reconstructed spline. 25 roughly equals 1 node every 5m. Go for 10 to get a better fit, but the 3D editor will be very slow when trying to edit the track.

`Scale`: Just rescales the coaster.

Press `Load OBJ` and you should see a coaster in view.

![image](https://user-images.githubusercontent.com/33422437/218436865-77eb1420-0759-4ac4-a46f-aa317bcb9d10.png)

**Note: The last segment is always missing for some reason, but we can just click `Close Track` to fix this after step 4**

## 4. Define segments and track behaviour
We still lack the defintion of track segments and block zones. Select the main track and go into `Split Mode` by looking at the top left and disable the buttons and axis handles.

![image](https://user-images.githubusercontent.com/33422437/218437353-81a29c0f-a07f-4fc8-a474-aa7d576365b3.png)

Now you get a lot of `Split Here` buttons, which will split the track into two pieces at that node. Do this multiple times to define your station, brakes, lifthill and so on.

![image](https://user-images.githubusercontent.com/33422437/218437748-13bc3c2a-35b4-4d95-9fda-b36724b68670.png)

Now you have defined all segments. Next, you can proceed with the steps explained on the
[Your first Coaster](https://github.com/CMDRSpirit/RollercoasterDesigner/wiki/Create-your-first-Coaster#track-types)
page. After doing this, the import process is done!!!

**NOTE: I don't know if the exported lightwave object already contains a heartline. If it seems so for your track, you have to create your `Track Description` with a `Heartline` of zero. There are also some slight issues with track banking at steep angle, but they should be fixable manually after import.**