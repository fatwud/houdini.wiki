TOPS stands for tasks operators, and allows you to create tasks to run.

The Wedge node is useful for creating variants of simulations or anything based on a changing attribute.
You create a wedge attribute and feed it upstream outside of the TOPNET to the parameter you need to change.
With each iteration it will update that value.
If you are caching to disk, it is important to drop down a ROP configure node, grab the render ROP from inside the cache (need to dive inside).
For simulations under frames and batching make sure that All Frames in One Batch is good to go.
If you stack wedges, they multiply. So if you have 3 variants in the first wedge, then an attribute for the second wedge that also creates 3 variants, the total number would be 9. Ex, W1= 1,2,3 W2= A,B,C, Variants= 1A, 2A, 3A, 1B, 2B, 3B, 1C, 2C, 3C.

Use the wedge index to save out variations when you cache.
Include in the string for the file name `@wedgeindex` (using backticks)
Something like this
$HIP/Wedges/geo/wedge_`@wedgeindex`/$HIPNAME.$OS.$F.bgeo.sc

If you need to render a flipbook you use an OpenGL ROPNET inside the TOPNET.
Inside the ROPNET, dropdown an opengl node (don't forget to change the color correction in the output settings to OpenColorIO, ACEScg).