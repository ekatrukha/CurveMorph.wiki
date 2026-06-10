Before you run the plugin, let's see what kind of input it expects.

## Input

As an input, the CurveMorph takes:  
* a stack opened in Fiji;
* list of ROIs in [ROI Manager](https://imagej.net/ij/docs/menus/analyze.html#manager).   

### input stack 

It uses the currently active image of Fiji, it should be a stack  
(contain more than one slice or frame or both).  
It can be multi-color composite image.  
Large images can be opened as Virtual stacks.   
It works with 8-, 16- and 32-bit images.   
RGB stacks can be made composite using _Image -> Color -> Make Composite_ Fiji command,   
processed and re-assembled to RGB.   

### list of ROIs   

The ROI Manager must contain at least two (or more) ROIs assigned   
at different slice or frame positions of the image stack.  
The ROI must be of line (Straight Line), polyline (Segmented Line),  
or freeline (Freehand Line) type, and they can have an arbitrary thickness (Line Width).    
ROIs of other types can be present, but will be ignored.   

You can check ROI's position in a stack by selecting it in ROI Manager   
and pressing the "Properties" button, in the "Position" field.    

> Depending on your image (hyperstack or "regular", simple Z or T stack),   
> FIJI/ImageJ will display position either as a (C, Z, T) format,   
> or as a single (N) digit. These two notations cannot be mixed,    
> so if they are (in very rare cases), you need to correct to one of them.  

Once these two are prepared, you can run the plugin and adjust parameters in the dialog.   

## Parameters

<img width="415" height="475" alt="parameters_dialog" src="https://github.com/user-attachments/assets/015abda8-07c5-49e2-a1ff-3d4de1affa57" />

### Algorithm 

There are two options: 
* **Shape morphing** will interpolate ROIs width, length, and angles between segments;
* **XY interpolation** will interpolate ROIs width and XY centerline coordinates (sampled equidistantly),  
without length/angle preservation.   

To illustrate the difference between the two methods, take a look 
at the (intentionally exaggerated) interpolation examples below:   

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/e2bc7d51-0170-48cf-9f58-c51612aea5ac">
	<img width="380"  alt="compare algos" src="https://github.com/user-attachments/assets/b37987e2-37d0-42ec-8403-891a7857c870">
</picture> 
 
In short, methods are fine, depending on the goal.   

### Ends mapping 

When you draw a line/curve ROI in Fiji, its ends are different:   
one can be called first (where you start drawing) and the other one last (end of the drawing).   
The transition between two ROIs requires algorithms to decide: 
1) Which end of ROI #1 will transform to which end of ROI #2 (for both algos from above);
2) For the morph algorithm, which (first or last) end would be used to move (account for translation) of ROI 1 (apart from the centroid mode, see below); 

   


