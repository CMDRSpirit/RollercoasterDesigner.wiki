## Initial Setup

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

## Curve

### TODO
- Track completion
- Track controller
- Trains
