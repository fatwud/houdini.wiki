Joints
-	Need local transform (4x4)
-	Need name attribute
-	Need world transform attribute (3x3)
-	The skeleton SOP will generate all of these for us
-	You can also create all of these with a wrangle or a rig doctor, both of which can create the initial names and initial transforms.
Rig Pose
-	Very important node for rigging
-	Allows us to select joints manually, use Hscript, or expressions to pose 
-	Our skeleton is just geometry at the end of the day, and can be manipulated as such.
-	The rig pose allows us to animate the joints.

Skeleton SOP
-	View based, freehand, surface based (placed on surface)
-	To edit a skeleton MMB to end placement, to change position enable tweak mode. Turning on child compensate will allow us to edit only that joint and not the rest of the children
-	P button brings up the viewer state dialog for more information on specific points
-	Rig tree (new pane tab under animation) is useful to see the hierarchy for points.
Houdini creates skin weights with its biharmonic system, for hard surface, capture packed geometry is useful.
Bone capture biharmonic
-	Very good at doing organic structure
-	Needs skin geometry and capture geometry
-	Capture geometry is created by Tetembed node (which needs the mesh and points&lines created by bone capture lines node)
-	Skin geometry is the skinned mesh.
-	Using the capture geometry, it spreads a capture attribute out from the bone points to the skin mesh to determine the distance from the points to weight our skeleton. 
Bone deform node
-	Use Bone capture biharmonic & skeleton.

Tetembed node
-	Creates a simple tetrahedral mesh that covers the input mesh.
-	Designed to be used only with meshes that consist of a single connected component.
