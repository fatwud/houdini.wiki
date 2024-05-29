Solve order generally occurs as below.
1. Apply forces to objects, left to right, top to bottom (in network)
2. Look for collisions
3. If anything collided, feed the collision forces back into the object (not in the case of static objects)
4. Repeat until no collisions or Max feedback loops is reached.

### Slowing Down Particles
The v@targetv attribute can be use to determine the local wind/goal velocity. It must however also be combined with the f@airresist attribute in order to have any effect. You can randomize each of the attributes either in the direction (v@targetv) or the overall strength (f@airresist) in order to create some variance.