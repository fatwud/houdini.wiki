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

