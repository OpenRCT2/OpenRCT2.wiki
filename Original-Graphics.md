The original graphics for Rollercoaster Tycoon 1 and 2 were made by Simon Foster (Drippy Cat). This page is dedicated to explaining how the graphics for Rollercoaster Tycoon 2 were made using details provided by Simon Foster and general knowledge on graphics and its technicalities.

# Software

This is a list of the software originally used. Most of these can, however, be replaced with modern software.
* Modeling: Lightwave
* Animation and rendering RCT1: Raydream Studio (now called Carrara)
* Rendering RCT2: 3ds Max
* Dithering RCT1: DeBabelizer Pro
* Dithering RCT2: Paintshop Pro or Photoshop
* Image Editing: Pro Motion

# Setup and Process

## Steps

1. Model
2. Render
3. Remove background
4. Dithering
5. Cropping

## Camera

The camera is placed at a 45-degree angle on the Z-axis and looking down by 30 degrees. The projection method is set to orthographic, this will make the view isometric. For the orthographic scale, a cube the size of a single tile should be exactly 64 pixels in width when rendered.

## Lighting

It is suggested to use the same lighting rig for all of your work. Set up a set of lights for your main light direction but also use filler lights to catch details in the shadows.

## Rendering

The animation timeline was used to render all the required angles in a single export. Ride vehicles, for example, would have to have 16 angles at the very least,

## Anti-Alias

Anti-alias is used for a large portion of the objects in RCT2. The anti-aliasing algorithm used was cubic* with the size set to 1.4 pixels. In order to keep a crisp edge to an object, the anti-aliasing can either be disabled entirely or only for the background. The second option wasn't available in Lightwave during the development of RCT1.

*Not 100% certain.

## Background

The background color is set to rgb(57, 59, 57). Other colors would make the anti-aliasing with the background stand out too much. The color isn't a perfect grey (rgb(57, 57, 57)) in order to prevent lifting pure grey values when using the magic wand tool to take the background away.

## Dithering

The RCT2 palette consists of 256 colors. Models are rendered in full color and dithered to this palette afterward.
In order to achieve the dithering, Simon Foster originally used DeBabelizer Pro for RCT1, but both Paintshop Pro or Photoshop for RCT2.

## Cropping

The last step to finishing the graphics is the cropping process. Simon Foster made a two-part tutorial on this process:

* [Part 1](https://www.youtube.com/watch?v=5UKKaTGwIqc)
* [Part 2](https://www.youtube.com/watch?v=p6Fci7NWYUo)

Afterward, all excess unused space is cropped away from every sprite. This, however, requires that the center of the image is defined. This was likely an automated process that was performed on Chris Sawyer's end.

## Post Editing

When needed additional adjustments were made to the 256 color sprites using Pro Motion.

# Trees

Trees were rendered in Lightwave using a technique by Dave Gerrard:

http://www.animationartist.com/2000/Tutorials/LWTrees/lwtrees.html

The different scale trees were achieved by simply adjusting the scale of the tree and the foliage density.

# Sources

* https://www.youtube.com/watch?v=5UKKaTGwIqc
* https://www.youtube.com/watch?v=p6Fci7NWYUo
* Email (Private)