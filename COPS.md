Core Coperncius (COPS) Concepts
- COPS nodes can be created in any context, although COPnet inside of GEO has its own unique look.
- Viewing COPs output in the scene view generates a volume where the number of voxels is equal to each pixel. So that 1024x1024 pixels will generate 1024x1024 voxels. Changing the resolution will change the voxel count.
- This means that you can treat COPnets as volumes to fetch data & volume sample.
- COPs works in a left to right workflow, exact voxel being treated as a pixel, each pixel having a value.
- If you want to reference something inside of a COPnet without connecitng it to an output you can ctrl+C & ctrl+v the outputnode from inside the COPnet into another parameter and add "op:" in front of it, for example, "op:/obj/geo1/copnet1/null"
- Each node has various output types designated by the color of the output dot on the right side of the node. Blue for mono (single channel), orange for "UV", (dual channel), green for RGB (trichannel), yellow for RGBA (quadchannel). There are conversion nodes to help work between different channel types as some inputs expect certain channels.
