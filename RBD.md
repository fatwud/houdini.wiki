Rigid Body Dynamics
We can break this down into 3 main steps
1) Fracturing
2) Constraints
3) Simulation 

Fracturing
* Usually takes place before the simulation, but dynamic fracturing can occur.
* Many types of fracturing (voronoi vs boolean)

Constraints
* Holds the pieces together
* Polyline primitive that stores the constraint information
* Points identify pieces by the name attribute
* Many different types of constraints

Simulation
* Bullet_RBD_Solver
* RBD Solver
* Static Solver
* Rigid_Body_Solver
* Almost always use the Rigid_Body_Solver