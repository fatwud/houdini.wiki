## Redshift

# Activating Motion Blur
To activate motion blur with Solaris for Redshift there are a few steps you have to go through.
1) Ensure there are velocity attributes on points
2) Under the ****rendergeometrysettings**** node, enable velocity blur.
3) Make sure that under the ****rendersettings**** transformations and shutter are activated (although they don't have to be it is useful for control)
4) Main shutter speed is controlled on the camera level under the ****sampling**** tab with the ****shutter open**** and ****shutter close**** parameters.
TIP: You can also adjust the length of the blur by changing the ****Frame Duration**** (which will leave the "shutter" open for longer if higher, causing more blur or less if the reverse) and the ****Deform/Particle steps**** tab, these will produce more accurate interpolation, which may not always be wanted. These can be found under the ****rendergeometrysettings****.