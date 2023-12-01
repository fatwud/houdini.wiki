Rigid Body Dynamics
We can break this down into 3 main steps
1) Fracturing
2) Constraints
3) Simulation 

Fracturing
* Usually takes place before the simulation, but dynamic fracturing can occur.
* Many types of fracturing (voronoi vs boolean)
* When using voronoi fracturing, it can be useful first to create a vdb from polygons (set to fog), then feed that into the scatter node as this will generate points inside of the mesh instead of just on the surface.
* Best practice to mix different fracturing methods together to create interesting looks and increase the variation.


### Constraints
* Holds the pieces together
* 2 point Polyline primitive that stores the constraint information
* Points identify pieces by the name attribute
* Each polyline has a constraint_type prim attribute that specifies the constraint type. Ex, constraint_glue, constraint_soft
* Addition prim attributes can be stored to adjust the constraints, such as strength for glue, or stiffness & dampening for soft.
* A good starting point for constraint strength is to identify the mass of the object that is going to hit it and write that into the strength (if needed). Once you raise or lower the strength until it just starts to break you can start to affect the other attributes.
* Half life: When a constraint gets hit, it will transfer the force to other constraints. This will decrease over time. The half-life is a measure of the duration of this transfer. A value of 0.1 will imply that it takes 1/10 of a second to reach 1/2 of what is happening on the constraint. Increasing the half life will increase the amount of force that is transferred, decreasing the half life will decrease the amount of force that is transferred.
* Changing the half life can help adjust non direct movement (ex, if something breaks through a wall, it can help with bricks falling off that weren't directly hit).


Constraints can be made outside of DOPs, or they can be made inside of DOPs with the Anchor Nodes.

### Concave & Convex
* Concave: Pieces cave inwards, costly to sim
* Convex: Creates convex hull surrounding each piece. Faster to sim, but may not lay flat properly due to hull issues.

### Name Attribute
* Identifies each piece of the simulation, typically a string.
* Each point needs a unique name with the packed RBD object

### Simulation
* Bullet_RBD_Solver, RBD Solver, Static Solver, Rigid_Body_Solver
* Almost always use the Rigid_Body_Solver with the Bullet Solver engine
* You need an Object to describe what the geo will be doing (RBD_Fractured_Object, RBD_Packed_Object, RBD_Object, Static_Object, RBD_Point_Object)

### Caching
* When caching, instead of caching out the whole simulation you can use the ****Dop Import*** node, with the dopnet referenced and the import style set to ****Create Points to Represent Objects**** to save out only the points, this makes the file size very small. You can then pair this with a ****Transform Pieces**** node to feed in the template point and the original pieces, matching by the name attribute to copy them back over. 

### Objects
RBD_Object
* Creates an object for RBD simulations. This does not require packed primitives. This will create a single object from input geo.

RBD_Fractured_Object
* Creates multiple RBD Objects for RBD simulations. Allows for the object to break into individual pieces.

RBD_Packed_Object
* Works off of points, this is faster and allows us to use point affecting nodes, such as pops.

Static_Object
* Not affected by gravity or anything in the scene.

### Nodes
* Pack: Creates a single packed geo representing all pieces.
* Assemble: Can create packed geo for each individual piece, looks at connectivity.
* Connect Adjacent Pieces: Uses the centroid of each packed primitive to connect pieces. The find boundary connections options gives you the ability to connect constraints via clusters, which can be driven by attributes (this operates on a point level). If you have different constraints you will need to give them their own name (via s@constraint_name = "sampleName" to be read later on in DOPS.
* Constraint Network: Defines pairs of RBD objects that should be constrained together.
* Glue Constraint: Glues pieces together by their constraints, data name looks for the constraint name, ex: if the s@constraint_glue = "Glue", the Data name needs to be "Glue".
* Boolean fracture: Fractures mesh by input geo. Input geo(cutting plane) will transfer geo to the sliced face, so you may need more geo. Takes both 2D and 3D input geo. Can be buggy.
* Measure: Measures area, you can do this on a per piece basis to cull large/small geo.

### Random Tips
* Depending on the size of the mesh, you may need to adjust the collision padding as it can have a greater affect at smaller scales.
* When running the clean node to delete attributes, ****packed primitives**** will always need the ****path**** and ****name**** attributes, useful to keep the ****N**** attribute as well. Likewise, constraints will need the ****constraint_name**** and the ****name**** attributes. 

* Attribute string editor can let you change the string of the name node after the fact, ex from piece to stone. You may need to check ****Use regular expressions****. This can also be done inside of the assemble node.
* For more stable motion blur you can triangulate your mesh to make sure there are no n-gons with the divide node.
* When you go to reassemble you need to make sure you transfer back the original path. 
* Another thing you can do to help motion blur is to make sure it is calculated on a curved basis instead of linear, this can be done under the instancing tab in the Redshift Geo setting with the Compute Sub-frame Geometry (Deformation)
* By default, if on the creation frame you have objects that are intersecting they will not be treated as such until the leave each other convex hull. You can force this with a wrangle, with the attribute i@found_overlap = 1;


### RBD States
* Active: The forces and relationships within DOPS are allowed to affect this object. Objects that are active are also allowed to affect other object.
* Static: The forces and relationships within DOPS are not to affect this object. Other objects are allowed to collide with static objects.
* Deforming: The deforming attribute tells the solver that it needs to update the object at every step. It will not take object level transforms. The collision mesh gets re-built at every step of the simulation.
* Animated: The animated only updates the position of the object and does not re-build the collision of the mesh at each step. Animated is faster than deforming because it does not need to re-build the collision mesh at each step, but it is limited to only work on static objects. Objects which have animated=1 will not pick up object level transformations unless the "Use object transform" option has been turned on.
This will not work with active objects. If the mesh itself does not deform, but instead just transforms use this instead as it will be faster.

If deforming is explicitly set in vex before the sim it will override the initial object type on the RBD packed object node to force it to be deforming.
However, unlike using the option in the node, if we set the i@deforming = 1, we can change this later on since it is rebuilding it every step. You will need to check the ****overwrite attributes**** in the RBD Packed Object node.

If the initial object type is set to Creative Active Objects, it will become an active object (and have forces), however if it is set to Create Static Objects, at the end of any transformation that occurs it will just stay in the same place.

i@animated=1 will only work for static objects, where as i@deforming will work for both active and static objects.

Workflow
1) Does the object need to be active or static?
and
2) Does the object need to be animated or deforming?

### Density & Mass
By default the bullet solver will look at the overall volume of the mesh, then multiply it by the density, this is how the mass attribute is calculated. You can uncheck compute mass to set it directly either on the RBD Packed object, or earlier outside of the DOPNET in a wrangle.

### Bounce
The elasticity of the object. This controls the transfer of energy. Values closer to 1 will be more bouncy, values closer to 0 will be less bouncy.

### Friction
How quickly an object will slow down when sliding on a surface.

# Retiming
If you are having issues with retiming, you can try to remove the ID attribute and leave just the name.

# Materials
* It is very useful to create a rest node that lives on the unpacked geo for triplanar and other projections.