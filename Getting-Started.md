In order to create a rollercoaster, we need to look into how the API system works.
Generally the coaster is composed of a `CoasterTrack` and `ATrackController`.

The `CoasterTrack` is used to define the shape and track of the coaster.

The `ATrackController` controls the behaviour of the coaster. It can react to events being triggered by trains moving over the track.
In order to move multiple trains on the same track, we need block sections.

## Block Section
A block section is an area of the track that can only be occupied by one train at a time. This way it is impossible for a collision to occur.

## Coaster Track
A coaster track is defined by an ordered list of track sections, like station, lifthill, brakes, and so on. 

## Track Section
A `TrackSection` resembles a part of the whole coaster track.

![image](https://user-images.githubusercontent.com/33422437/213477247-dd31d461-b094-47c2-a9d7-f8b8657b009a.png)

The appearence is defined by `Track Desc` and `Track Material` followed by physical properties. These are important so the coaster can accelerate and brake on some sections. 

### Splines
The Track system uses a cubic spline which needs the following properties:
- `Start Slope`: The derivative of the spline at the first node (Automatically set for track sections that connect to previous ones).
- `End Slope`: The derivative of the spline at the last node.
- Position nodes: Nodes that shape the spline in 3D space.
- Roll nodes: Nodes that define the roll of the track at a specific position (Roll is interpolated using cubic splines too).

The `CoasterTrack` and `TrackSection` come with a graphical 3D GUI, so you don't need to press anything in the inspector window.

## Track Description
To define the track mesh, heartline and secondary objects, like brakes, wheels, ..., we use a `TrackDescription`.

The `Track Width` is used for drawing the track gizmo in the editor and no where else.

The `Track Mesh` is the mesh that drives the spline mesh generation. It is an arbitrary length model (+z-direction) and has no constraints on other axis.

The `Track Length` parameter is used to tell the generator the length of the `Track Mesh`. (Dev branch)

For secondary objects, we use a `Track Object`, which consists of a normal Unity prefab that is placed at `Distance` meters apart with an initial `Offset` in meters relative to the start of the `TrackSegment`.

What heartline means and why we need it:

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Herzlinie.svg/1280px-Herzlinie.svg.png" alt="Heartline principal" width="400"/>

Why? Makes a better ride experience.
