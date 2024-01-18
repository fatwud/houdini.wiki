# Theory
* Smoke and flame are made up of fields of voxels that store various values.
* The pyrosolver will give the needed fields required for rendering (heat, density, vel, temp ect).
* The smoke object contains volumes that the pyro solver can work with.
* The volume source node creates volumes from sops with all the required values and fields.
* The sop "source" usually starts with particles that control the initial motion and add attributes which correlates to the fields needed.
These points get rasterized, turning them into fields that the pyrosolver can understand.

* Try to work within a 1 meter scale (as most of the settings are set up for it).
* Source volume node pulls in all the data from the sop level and sends it over to the smoke object.

Pyro source node assign attributes to points.
- Has a few options for distribution: keep input, surface, volume.
- If you are generating points before hand use keep input.

Smoke needs density and temperature to work.
Setting attribute noise after pyrosource can be used to break up the density and temperature attributes to give more difference.
You should remap the noise to make sure there isn't a temperature value of 0, something like 0.2 to 1.0 (if its appropriate).
This remap can be done by raising the floor in the post process section of the attribute noise as opposed to doing it in the remap area.

