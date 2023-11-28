# Referencing/Reading Data

Typically if you want to read data in vex you will use some for of the following function
attribType(geometry, name, number)   ***note this is just shorthand, NOT the actual attrib function ***
Where attribType = attribute type(point, prim, detail), geometry = data location (geohandle (0,1,2,3), relative path, absolute), name = data name, number = the corresponding prim, point, veretx number.
Detail attributes do not have a prim number and instead can be set to 0.

Interestingly, there are few ways to choose the data location for the geometry in vex. 
* Using 0,1,2,3 as the geohandle for directly connected nodes
* Using "op:../node_location" as the string attribute to reference a separate node.
* Creating a spare input parameter, choosing the desired node to reference and using -1 to indicate its direction.
* For a parameter you can right click, go to reference, choose scene data, select the desired node then select the desired attribute.

[Use Date from a node instead of a file (op:)](https://www.sidefx.com/docs/houdini/io/op_syntax.html)

# Attribute Wrangle
The attribute wrangle node is the first step in using VEX. It is responsible for allowing Vex to iterate over 