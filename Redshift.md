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