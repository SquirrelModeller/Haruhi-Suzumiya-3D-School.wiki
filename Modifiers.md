# Custom Array Modifier

The custom array modifier [(geometry node) ](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/index.html) provided in the project is a similar modifier to the vanilla modifier provided in blender.



## Usage
**Mirror** : Mirrors the collection

**Start Location** : Displaces the coordinate of the mirrored part

**Count** : Sets the amount of times the collection is instanced

**Collection** : Choose the collection to instance


**Old (Optional)** : Choose the material to replace

**New (Optional)** : Choose the material that will replace it

**Separate Children** : Each child of the collection are instanced separately 

**Reset Children** : Resets the transform of the original instance, only true if Separate Children is true. Note: Separate children of the same collection need the same origin coordinate to correctly get overwritten together

![2022-02-18_17-30](https://user-images.githubusercontent.com/87671560/154723435-02986cfa-54fc-45b5-b14d-802f407c1bbf.png)



## Node Setup:
1. The inputs from the modifier settings are pulled from here into each respective node

1. The geometry node works by creating a new mesh "line", of vertices

1. Putting a new instance of a collection on each vert

1. Combines a second mesh line with a -1 transform acting as a "mirror", if true

1. The vertices are instanced for a second array. Used for a arraying in a grid

1. Material replacement. Used in scene to replace surfaces for an inside and outside material on certain instances

1. Flips the instances of vertices by setting the transform to -1

![2022-02-18_17-19](https://user-images.githubusercontent.com/87671560/154721325-0697e4c5-10d7-4060-8bd9-c08ca5d25b9e.png)