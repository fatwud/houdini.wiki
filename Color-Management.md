Any camera creates an interpretation of the light and color that it sees, as the color space for each camera will be different and not the same as the eye.
Furthermore, saved assets such as a JPG(sRGB) will have a different, and potentially smaller color space.

The corner of the color space triangle can be thought of as the R,G,B primaries.
Color has to always be interpreted and expressed. A camera takes a photo (interpret) and then shows it on screen (express).

The input color space is something that interprets color.
The output color space is something that express color.

Linear space means that colors can be added and multiplied correctly.
Non-linear means that any math operation may not result in what you think it would be. Ex, 0.53 + 0.53 = .73.

The way that something expresses color (the output color space) is often going to be on the file.
For a camera, when it takes a photo, it has the RAW output, which then goes through an output color transform, which changes the color space.
This can be done for look and file size.

ACES was created to deal with the multitude of various color spaces.
All inputs can be transformed into ACES, then ACES can be transformed into any color space needed.
It is just a way to transform color spaces.

For CG, if you use ACES at the beginning instead of sRGB, you have a wider color gamut which means that it has more information (more colors and tonality).

Basic Steps
1) Houdini (Set to ACES)
2) Send lineally to compositing program (no need to make it nice for viewing on monitor).
3) Save out in needed color space.

If you are rendering and the output looks weird, it is probably because the view space is linear and it doesn't have a color transform on it for you to view it on your monitor (usually looks weird). 

The color space you choose will affect the lights, textures and settings of the render engine.

Scene referred vs Display referred 
Scene referred: The data (color information), un-altered in anyway. No color transformation or codex applied.
This could be through of as the ingredients you feed the engine.

Display referred: Any manipulation after the raw information.
We want to work on scene referred pixels as much as possible, apply any transformation to the original, truest form before applying color correction.
In CG, you want to feed the engine the purest information possible. Where this goes wrong a lot of the time is the saving of input assets into the wrong color space. Ex; If you save a texture from Substance Painter to a JPG (sRGB) and feed it to a render engine, often the output of the engine may have a color space on it, effectively applying the transformation twice. This can create muddy highlights or clipped grays.

Linear workflow refers to calculating things on scene referred data.
Linear workflow and ACES are not the same thing, linear means working on un-color corrected data, it is NOT a color space.
Linear and RAW mean the same thing.

sRGB stands for "Standard Red Green and Blue"
Made in 1996 by HP and Microsoft to have the same color profile across devices.
1) It is a color space/gamut/color profile which defines color primaries relative to the CIE diagram.
- Contains only about 36% of the colors we can see.
2) It is a transform function, transforming scene referred colors into something our monitors are designed to display toward our eyes using gamma.

CRT monitors due to the voltage input would affect the scene referred data by struggling brightening the dark areas.
To fix this issue, they applied a gamma correction of 2.2 (inversing the curve) to bring it back to center.
The inverse of a 2.2 correction 0.454.

![Gamma correction](https://learnopengl.com/img/advanced-lighting/gamma_correction_gamma_curves.png)

Even though we don't use CRT monitors anymore, if you use sRGB it will still require the gamma correction to show you things properly.

Gamma affects the midtones heavily.

ICC profiles are the color profiles of the display.
Depending on the implementation and type of RGB may affect only the transform, only the primaries or both.
Main sRGB of note
- sRGB IEC61966-2.1 (Linear) (Most applications)
- Adobe RGB (Linear) (Printing)

Depending on the bit depth, the transform may not get attached to the file, in the case of 32bit, the application is responsible for the transform instead. Not all image formats support embedded ICC profiles. Linear EXR 32 bit file will not have the same effect as 8 or 16 bit.

LUTs (look up tables) are a way of tone mapping images. They also give us the ability to change from one color space to another.
They are a set of instructions for remapping pixel values.
There are 2 kinds, 1D and 3D LUTs.

1D: Converts an input luminance value to an output luminance value.
Contains 3 separate tables, one for each of the RGB channels to be checked against.
The software will look at a pixel, identify the luminance value, reference against the table, then change the value to the new one.
This is done on a Per Channel, Per Pixel basis. For simple adjustments like contrast.

3D: More complex adjustments. Represented as a color cube, which represents the color space of the image. Every variation a pixel could be exists within the 3D space. moves one spot to another spot in the cube. This is a transformation. Specifically each color is a unique combination of hue, saturation and luminance values. It would be too much data to represent every point in the cube, instead it is broken down into "nodes" and any points that fall in between nodes are interpolated. Often when you download a 3dlut it can come in different grid sizes, representing different resolutions. Low grid sizes can result in banding artifacts. 