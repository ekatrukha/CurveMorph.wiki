This page contains a bit of "in-depth" explanation/illustration   
of algorithms in CurveMorph and ends mapping.   
Let's start with a bit more straightforward 

## XY interpolation

For two ROIs, it re-samples them with the same number of equidistant   
points along the normalized length line. The segment number is equal   
to the length of the longer ROI in pixels.   
Then it linearly interpolates XY coordinates of each resampled point.   
The only thing the algorithms needs to know is ends to ends mapping    
or corresponence.       
Let's see an example, where "first" and "last" ends of ROIs are "aligned".  
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/f8d688a2-6cd0-4733-9ed4-5c8b88669618">
	<img width="380"  alt="compare algos max proj" src="https://github.com/user-attachments/assets/801e4e37-0e7b-4dfa-9655-0d897e6a337e">
</picture> 

This would be the output for any ends mapping settings:   
"Closest" or "Always first/last".     
But if the ends of one ROI are switched, then for "Always first/last"    
the result will look like:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/bafba977-9228-4787-ac72-34c84644b313">
	<img width="380"  alt="compare algos max proj" src="https://github.com/user-attachments/assets/33c8539b-9bb0-4b4d-b0e7-1d36339bf947">
</picture> 

While for the "Closest" it would be the same as in the first picture,   
since "first" end of left ROI is the closest to the "last" end of the ROI on the right.     

## Shape morphing    
   