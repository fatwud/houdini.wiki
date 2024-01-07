# Theory
* Smoke and flame are made up of fields of voxels that store various values.
* The pyrosolver will give the needed fields required for rendering (heat, density, vel, temp ect).
* The smoke object contains volumes that the pyro solver can work with.
* The volume source node creates volumes from sops with all the required values and fields.
* The sop "source" usually starts with particles that control the initial motion and add attributes which correlates to the fields needed.
These points get rasterized, turning them into volumes.

* Try to work within a 1 meter scale (as most of the settings are set up for it).
