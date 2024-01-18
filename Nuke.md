Core Fundamentals
1) Tracking:

2) Levels: Composited elements must match or fit the overall color tone and contrast level of the shot.
### 3 Main Components

* Luminance: 
White points: match within scene & reference (highlights)
Black points: match within scene & reference (shadows)
Midtones: Make sure contrast is right withing mids
Useful to gain up the viewer to see differences in black & white points


* Color Tone:
Making sure overall color matches as it will affect highlights, midtones and shadows.

* Saturation:
Making sure objects are not over or under saturated.

3) Grain: Composited elements much match the grain in the shot.
* Composited elements need to have grain that matches our original footage.
* Grain may need to be removed from elements to a) allow matched grain to be applied b) work with more precision, especially with keying.
* As much as possible work with degrained plates when doing keys.
Main characteristics to matching grain
1. Intensity
2. Luminance Curve: Digital cameras have heavy grain in blacks (especially in blue channel) and very light grain in the highlights (will vary in each color channel by luminance)
3. Size
4. Sharpness & Softness
5. Irregularity & Shape 

4) Edge Detail: Composited elements must maintain proper edge detail as layering occurs within the shot.
* Sharp footage should have a sharp key, soft footage a soft footage.
* Steps for keying or roto (Matte extraction)
1. Extract the edges so they match the original footage in detail and shape.
2. Modify the edge color to fit with the new background.
3. Modify the edge position and softness to fit within the new background (if necessary).

5) Focus: Composited elements must match the lens blur inherent in the shot.
* Focus amount: Properly matching the defocus amount in a given area of your shot based on the footage.
* Bokeh shape: Matching the shape/texture of your defocused elements to closely match the plate. Different lens will have different bokeh, you can extract the bokeh you need and match.
* DOF: Determines how defocused a given object should be based on the distance to the lens and the camera's aperture.

6) Lens FX: Composited elements must match the imperfections created in footage by the practical lens.
* Lens Flare
* Chromatic aberration: Slight shifts & imperfections in the lens over bright spots, halation, color fringe.
* Vignette
* Lens Distortion
* Glow & Light Wrap: Easy to overglow, match reference is the most important. Glowden Rule: Dial in your glow to the amount to where you think it looks correct, now cut it in half.

### Grade node
https://www.chrisbturner.com/blog/nukes-grade-node-demystified
* Used for creative grading purposes (adjusting contrast or brightness) and technical value adjustment (fitting depth pass values into the visible normal range, alpha modification, keying, ect).
* 7 parameters within the tool for adjusting an image.

1 & 2 Blackpoint & Whitepoint: Remaps incoming blacks/whites of an image to true black & white, 0 and 1. Use color picker to select deepest black and brightest white. Remaps black & white points.
3, 4, & 5 Lift, Gain & Multiply : Lift pushes the toe of the images up, pivoting from 1, as you increase it, any bright values above 1 will be reduced. 
6 Offset: Simple addition, used for raising or lowering all values in the range by the same amount.
7 Gamma: Affects the linearity of the image, darkening or bighting it without touching the black and white values. Can create smoother results, more practical for contrast adjustments. 