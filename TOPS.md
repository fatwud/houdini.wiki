TOPS stands for tasks operators, and allows you to create tasks to run.

The Wedge node is useful for creating variants of simulations or anything based on a changing attribute.
You create a wedge attribute and feed it upstream outside of the TOPNET to the parameter you need to change.
With each iteration it will update that value.
If you are caching to disk, it is important to drop down a ROP configure node, grab the render ROP from inside the cache (need to dive inside).
For simulations under frames and batching make sure that All Frames in One Batch is good to go.