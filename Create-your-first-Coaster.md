# Track Building

We start by creating a new empty game object and attach the `CoasterTrack` Script to it. Next, we add a `Default Track Description` and `Default Track Material` to the script.

![image](https://user-images.githubusercontent.com/33422437/213483589-933a1fc6-268b-4e03-b43c-c3560098c0a1.png)

After this is done, an initial track segment is created.

![image](https://user-images.githubusercontent.com/33422437/213484118-19989281-b28a-448f-8f61-5387b2fd6e27.png)

By clicking onto the segment gizmo or selecting it in the hierarchy as a child of the Coaster Track, we can change the spline.

![image](https://user-images.githubusercontent.com/33422437/213484529-cbeb2087-ee2e-4dc0-946d-5dc07305fe87.png)

Every new `Track Segment` is initialized with two position and roll nodes. Position nodes can be manipulated by the moving the position handle similar to normal transform movements. Roll nodes only consisty of two degrees of freedom and are displayed in white. The circle handle can be used to define the roll angle of the node whilst the white arrow is used to position the node. **Pressing Ctrl enabled snap mode.**

**IMPORTANT: Nodes need to be in order. That means you should not move one node in front of the previous or behind the next as this will break the spline system!!! Should be fixed i the future**

To add or remove a position node, we can press `+ Node` or `- Node` respectively. The same applies for roll nodes.

For this example, we make a 10m section.

![image](https://user-images.githubusercontent.com/33422437/213487334-825a27b0-d434-48b8-bd41-e1be646ad339.png)

## Lifthill
Next, we want to create a lifthill. As this requires a new segment, we add one by selecting the `Coaster Track` and clicking `+ Section`.
As an example lifthill, we create a 180 degrees helix to the right. We do this by creating a segment with 3 nodes like so:

![image](https://user-images.githubusercontent.com/33422437/213656326-db1d5082-eab0-45b2-87f8-3b1602b4a8d7.png)

The current spline system fits the track to every node, which means we need to define an `End Slope` for the track segment. After widening the curve by adding another node, we get a reasonable lifthill.

![image](https://user-images.githubusercontent.com/33422437/213657119-de3e2b55-0053-4bdb-88c4-7944e5ad0842.png)

## Coaster track
After the lifthill, normally the actual coaster track begin. We add another `Track Section` and shape the track as desired. For this example, we add slope, followed by a banked curve.

![image](https://user-images.githubusercontent.com/33422437/213657811-97e53b51-4d13-4adc-83d5-ddc19097bba2.png)

The banked curve is done by adding a few Roll nodes and changing the angle of them as desired.

## Brake run
We now add another section resembling the brake run.

![image](https://user-images.githubusercontent.com/33422437/213658283-7bfe2ef3-e553-43cb-954b-9043cefa9ef2.png)

After that we can press `Close Track` when selecting the `Coaster Track` and shape the final segment. As you might notice, the `End Slope` is quite large when connection the last piece to the first one. This is due to the spline processing. To improve the final curve, we can manually set the start slope of the first `Track Section` to something more reasonable, like `(0, 0, 4)`. The result might look like this.

![image](https://user-images.githubusercontent.com/33422437/213659518-f6d33b27-e392-457d-9818-d906261f6c00.png)

## Track types
After the track is finished, we can change the different segment types to define where the station, brakes, ie. are. To do this, we select the corresponding `Track Section` and change the `Track Desc` object. The library provides some that can be used ("SimpleTrackLift, ..."). Correctly doing this will result int he track being colorcoded the following way.

![image](https://user-images.githubusercontent.com/33422437/213660130-f1dbeb61-4e4f-4bcf-acd0-5690f3792271.png)

Yellow is the station, purple the lifthill, green the main track and orange the brake run. After the brake run, we use a lifthill segment to transport the train back to the station.

Now we can click `Generate Track Mesh` to get a 3D model of the track.

![image](https://user-images.githubusercontent.com/33422437/213660474-a8145959-e2ad-40ef-8486-84500dec42ed.png)

## Track behaviour
Currently, every `Track Section` can be configure to affect a train by accelerating, braking and stopping it. For the station we can set the values like so:

![image](https://user-images.githubusercontent.com/33422437/213665953-e3004c9a-1914-4b98-9bd1-1d5e8e768606.png)

For both lifthill sections:

![image](https://user-images.githubusercontent.com/33422437/213666132-74b547b6-122f-439f-be52-41d031878939.png)

and the final breakrun:

![image](https://user-images.githubusercontent.com/33422437/213666305-8bc028d3-9b98-4487-8cf6-76778813680a.png)

**Note: The acceleration and breaking numbers are in [m/s^2] and need to be larger than the acceleration of the train due to gravity.**

# Track Controller
To control our coaster, we use the `Simple Track Controller` component and add it to the same game object as the `Coaster Track`.
It it our task to define the `Block Sections` and `Sensor Events` of the coaster. Setup the `Block Sections` the following way, so the trains will come to a complete stop at the brake run when the station is occupied.

![image](https://user-images.githubusercontent.com/33422437/213661932-f4ab5bc2-2fe4-4e27-b29d-5573d4dbecef.png)

Alternatively, you can also set `TrackSection_4` as its own block at the end, stopping trains there.

## Sensor Events
Currently, the coaster would not operate. Sensor events are needed to tell the `Track Controller` if a train has passed a certain point. For every `Block Section`, we need to add two sensors, one where the train enters (`TRAIN_ENTER`) and one where the train can be stopped if needed (`BLOCK_CHECK`). By adding a ensor event using the "+" button in the inspector, we get a yellow sphere in the 3D view with an arrow to move it along the track.

For the station, we configure the sensors the following way.

![image](https://user-images.githubusercontent.com/33422437/213663188-3e4e76fb-127d-4c94-a921-33ad4c57f1db.png)

![image](https://user-images.githubusercontent.com/33422437/213663215-79657e02-9d3a-4bf4-96dd-7e8a5e89d9ae.png)

The first one triggeres entering the section and the second one stopping when the next block section is occupied. We repeat this for every block section to complete the track controller. We should have six sensor events in total when done.

![image](https://user-images.githubusercontent.com/33422437/213663728-18c765a6-3deb-4a21-9365-f09e9a326ea5.png)

There is also an `Auto place sensor events` button, which does the work for you ;)
You only have to ensure your nodes are placed correctly. (Dev branch)

# Coaster Train
A `Coaster Train` resembles a single train running multiple cars on the track. An example train is provided. Important values to set are the following: 
- `Enable Physics`: Defines if the train is affected by physics and the track.
- `Roll Coefficient`: Defines the rolling resistance of the train.
- `Axis Definitions`: Define where the wheel axis are positioned on the track relative to the previous axis.

After placing down all trains, the controller needs to be updated. It is simply done by enabling and disabling the component to refresh the `OnValidate` method. As an example, we are able to place two trains onto the track, which should be placed at the end of each Block section.

![image](https://user-images.githubusercontent.com/33422437/213665412-3b5e80da-a207-465d-a663-f6df82c4470e.png)

# Running the coaster
Just press play and the coaster should work.