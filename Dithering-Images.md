When making realistic looking sprites or large images for use with OpenRCT2, dithering is the best solution.

**Wikipedia:** *Dither is an intentionally applied form of noise used to randomize quantization error, preventing large-scale patterns such as color banding in images.*

The first image has no palette. The second image is using the RCT2 palette with no dithering. The third image is using the RCT2 palette with dithering.

<a href="http://i.imgur.com/8tZHV3C.png"><img src="http://i.imgur.com/8tZHV3C.png"></img></a>
<a href="http://i.imgur.com/j2HTtdw.png"><img src="http://i.imgur.com/j2HTtdw.png"></img></a>
<a href="http://i.imgur.com/mwKKokM.png"><img src="http://i.imgur.com/mwKKokM.png"></img></a>

To dither images for OpenRCT2, two general approaches can be taken.

# Dithering images automatically

The sprite compiler that converts images to be used in game has options to automatically dither the images. For more information see the [sprite compiler documentation](https://github.com/OpenRCT2/OpenRCT2/wiki/Sprite-compiler).

# Dithering images with an external tool

Images processed with an external tool will not be affected by any of the sprite compiler modes. If you want more freedom over the way an image looks, you can use an external tool. 
* [Dithering Images using Photoshop](https://github.com/OpenRCT2/OpenRCT2/wiki/Dithering-Images-using-Photoshop)