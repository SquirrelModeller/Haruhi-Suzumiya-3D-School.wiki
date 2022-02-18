# Custom Array Modifier

The custom array modifier [(geometry node) ](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html) provided in the project is a similar modifier to the vanilla modifier provided in blender.

Nodes:
1. The inputs from the modifier settings are pulled from here into each respective node

1. The geometry node works by creating a new mesh "line", of vertices

1. Putting a new instance of a collection on each vert

1. Combines a second mesh line with a -1 transform acting as a "mirror", if true

1. The vertices are instanced for a second array. Used for a arraying in a grid

1. Material replacement. Used in scene to replace surfaces for an inside and outside material on certain instances

1. Flips the instances of vertices by setting the transform to -1

![2022-02-18_17-19](https://user-images.githubusercontent.com/87671560/154721325-0697e4c5-10d7-4060-8bd9-c08ca5d25b9e.png)


