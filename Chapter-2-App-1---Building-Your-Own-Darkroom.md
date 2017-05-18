### Chapter 2 App 1 - Building Your Own Darkroom.

1. **Digital images**

   * two-dimensional digital image, D(i,j) row number i and column number j, **starting from the left upper corner** as
i=j=0.

   * grayscale image : zero is black and the **maximum intensity value is white** (u_char형 2^8-1까지 0~255)

   * Hue, Saturation, and Value (HSV) color space.  
     > Hue (H): It is the **color itself**, Red, Blue, or Green.  
     > Saturation (S): It measures **how pure** the color ex) is it a dull red or dark  
     > Value (V): It is the **brightness** of the color, also known as luminance.

   * binary image -> solving of vision problems such as edge detection.

1. **Processing the images stored on your phone**
   
   * **Mat class** is storing and how many channels there are, CvType class with static int fields with the following naming convention:  

     > CV_(Data type size [“8” | “16” | “32” | “64”])([“S” | “U” | “F” , for signed, unsigned  
     > integers, or floating point numbers])(Number of channels[“C1 | C2 | C3 | C4”, for one,  
     > two, three, or four channels respectively])

1. **Calculating an image histogram**


1. **Enhancing the image contrast**
