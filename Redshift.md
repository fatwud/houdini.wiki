### Solaris Samples
To show samples in Solaris with Redshift you must check show samples AND have bucket rendering turned on, it will not render with progressive.

### Material Override
* For Houdini, go to the ROP Redshift settings, check override material, and replace with a clay material. Unfortunately there is no default clay preset inside of Houdini.

### Caustics
* To enable caustics, several things have to be turned on
1) In the render settings enable caustics
2) Make sure the geometery has receive & cast caustic photos enabled.
3) Ensure the light has cast caustic photons enabled.

After that you will need to play around with the blur and number.
It is also important on the LIGHT to increase the photos and intensity. This will give you more caustic hits, then the blur in the render settings will bring everything together.
Start with adjusting in this order
1) Light Photon Number
2) Light Photon Intensity
3) Render Settings Blur
4) Render Settings Number

A great way to get a nice look dev is to do all the lighting as normal. Then create a unique caustic light, turning OFF affect diffuse & specular.
You can also turn off on the material settings under optimizations "Cull Dim Internal Reflections"
Also worth noting that under the Advanced tab on a Standard Material there is a "Shadow Opacity" tab. By default this is set to 0, but adding it up can give some shadows to the refractions.

### Solaris Tidbits
****Saving EXR****
When rendering in Solaris, using the USD Render Rop, if you DONT override the output image and instead drive it from the render settings node, you need to make sure that under File Output in the Redshift tab, "Enable Native EXR File Output" is turned on.

### Lighting Tricks
For dome light, reduce the contribution in the diffuse channel to 0 provide a fill in light without affecting the colour and shadows too much.