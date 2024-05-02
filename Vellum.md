### Oversized Vellum Wires
A common issue with thick wires is caused when you have a string that is thicker than its segment length.
By default, a thickness value of 1.0 will generate a thickness equal to the length between points.
To combat this, you can use the **collisionignore** and **collisongroup** attributes to disable collisions with the next and previous points.

(Attribute wrangle off of the Vellum Geometry output of the Vellum constraint node)
s@collisiongroup = "pt" + itoa(@ptnum);
s@collisionignore = "pt" + itoa(@ptnum-1) + "pt" + itoa(@ptnum + 1);

This won't help with points beyond the previous and next points on the start frame, so it is best to keep multiple wires further separated.

### Weld Constraint vs Stitch Constraint
Welds are represented by geo point attributes where as stitches are treated as constraints.
This is useful as the solver will treat 2 welded points as they are the same point. Meaning they won't interact with each other and their positions are updated to always match. Because this is stored on the GEO instead of the CON, if you want to break this manually, you can keep the data bindings for a Geometry Wrangle to Geometry instead of Constraint Geometry.
If you want to have it treated as one piece of geo (sometimes lines will show up) use the vellum post process (it has an option for apply welds).
If you want to manually remove the weld, in a Geo Wrangle inside of DOPS you can set the i@weld = -1; operating on the geo. 
