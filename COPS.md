Core Coperncius (COPS) Concepts
- COPS nodes can be created in any context, although COPnet inside of GEO has its own unique look.
- Viewing COPs output in the scene view generates a volume where the number of voxels is equal to each pixel. So that 1024x1024 pixels will generate 1024x1024 voxels. Changing the resolution will change the voxel count.
- This means that you can treat COPnets as volumes to fetch data & volume sample.
- COPs works in a left to right workflow, exact voxel being treated as a pixel, each pixel having a value.
- If you want to reference something inside of a COPnet without connecitng it to an output you can ctrl+C & ctrl+v the outputnode from inside the COPnet into another parameter and add "op:" in front of it, for example, "op:/obj/geo1/copnet1/null"
- Each node has various output types designated by the color of the output dot on the right side of the node. Blue for mono (single channel), orange for "UV", (dual channel), green for RGB (trichannel), yellow for RGBA (quadchannel). There are conversion nodes to help work between different channel types as some inputs expect certain channels. There is a fifth, geometry designated by red that can be brought in by some nodes.
- There is also a light blue "id" channel, that is a int value per ID, for something like the tile node (each tile has a unique ID).
- Some nodes allow you to change what you are previewing, you can do this by clicking on the bottom right corner of the node if it has the option, like the tile node will have "tiles" listed.
- One way to inspect values is to go into the composite view, right-click and select inspect. This is important because even though an image may look black (0) or white (1), they can extend beyond that, so that it may look like white (1) but actually is white (5).
- The settings on the COPnet are known as layer properties. Some nodes can have their own or different layer properties INSIDE of the COPnet.
- The base size in not 0,0 to 1,1. Its -1,-1, to 1,1 with 0,0 being the center.

Size Reference
- Defines the output for a particular node. This allows us to change the resolution of a node by plugging the layer output into a source input.
- You don't need to use the size ref for every single node, if you simply plug the previous node into a size_ref input, it will adopt the size ref of the previous node.

3D Noise
- Pulse length, adjusts the length of the noise in the 3rd dimension, making it larger means that will "move" faster when animated.
- Time scale, adjusts how quickly we move through the 3rd dimension. 