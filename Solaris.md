SOP Import
- You can change the Import Path Prefix from /$OS to anything you want if you want more control over the scene hierarchy.

USD Primitive: Any element in your USD scene. Each primitive can perform a different function.
Primitive Type: The type of primitive defined by its function in the scene, Camera, Lights, meshes, materials.
Xform: A parent primitive which can be moved around. Any primitive which is a child of an an xform will inherit the transformation from the xform.
Scope: A parent primitive which cannot be moved around. Useful for organizing your scene and nesting primitives within other primitives.
Sublayer: Imports from USD files or other LOP node chains. Most basic way to add USD files to the scene.
Primitive kinds: A tagging function of USD for defining the use of a primitive within the scene.
> Component: a single asset which is not made up of other assets. Eg: a door, a leaf, a window.
> Assembly: An important compiled asset made up of various other assets. Eg: A house made up of windows, doors, walls  ect.
> Groups: Arbitrary groupings of other primitives. This can be a parent to any set of familial or similar components/assemblies.

Packed Primitives
- By default Solaris will create instances of the primitives, this can be changed via the Packed Primitives option under the Primitive Definition.
- For heavy amounts of packed primitives, under the Primitive Definition you can change Packed Primitives to Create Point Instancer. This generates a point cloud to copy the instances to.
Blue text in LOPs and Solaris context means that they are instances of an object (often referenced from the Prototype primitive). This reuses memory but can have individual transforms.

Variants: Variation of an asset saved within the asset. Variations can be geometry and/or material based.

Component builder: 4 Different nodes that
1) Brings in geo
2) Brings in materials
3) Assigns materials to components
4) Outputs to disk as USD.
Under the advanced settings, there is the "Geo Variant Name", it will by default set to $OS,can be useful to name the node to assetName_variant.

Reference node: Reference the contents of an external USD file/or layers created by other LOP nodes into a branch of the existing scene graph tree. Can also remove or replace existing references. 

Component Geometry Variant node: Add all of the component geometries into a single variant set.
Explore Variants node: Vizualise, set or extract variants on a primitive.

## Redshift

# Activating Motion Blur
To activate motion blur with Solaris for Redshift there are a few steps you have to go through.
1) Ensure there are velocity attributes on points
2) Under the ****rendergeometrysettings**** node, enable velocity blur.
3) Make sure that under the ****rendersettings**** transformations and shutter are activated (although they don't have to be it is useful for control)
4) Main shutter speed is controlled on the camera level under the ****sampling**** tab with the ****shutter open**** and ****shutter close**** parameters.
TIP: You can also adjust the length of the blur by changing the ****Frame Duration**** (which will leave the "shutter" open for longer if higher, causing more blur or less if the reverse) and the ****Deform/Particle steps**** tab, these will produce more accurate interpolation, which may not always be wanted. These can be found under the ****rendergeometrysettings****.