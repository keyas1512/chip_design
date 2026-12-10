<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

The design displays a bitmap image using a bitmap ROM. The ROM stores pixel data for the image, and the pixel at a given coordinate is selected using the input `x` and `y` coordinates. The pixel output indicates whether the corresponding pixel is on or off.

The bitmap is converted into ROM initialization data from a 128 × 128 image. The design uses 7-bit `x` and `y` coordinates to address the pixels.


## How to test

1. Run the TinyTapeout simulation or testbench for the design.
2. Apply different `x` and `y` coordinate values to the bitmap ROM.
3. Check that the pixel output matches the expected image data for each coordinate.
4. Verify that the bitmap displays correctly in the complete design.


Explain how to use your project

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
