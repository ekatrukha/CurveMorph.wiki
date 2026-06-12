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
	<img width="380"  alt="XY interpolation (first last)" src="https://github.com/user-attachments/assets/801e4e37-0e7b-4dfa-9655-0d897e6a337e">
</picture> 

This would be the output for any ends mapping settings:   
"**Closest**" or "**Always first/last**".     
But if the ends of one ROI are switched, then for "**Always first/last**"    
the result will look like:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/bafba977-9228-4787-ac72-34c84644b313">
	<img width="380"  alt="XY interpolation (closest)" src="https://github.com/user-attachments/assets/33c8539b-9bb0-4b4d-b0e7-1d36339bf947">
</picture> 

While for the "**Closest**" it would be the same as in the first picture,   
since "first" end of left ROI is the closest to the "last" end of the ROI on the right.     

## Shape morphing    

This algorithm resamples ROI in the same manner.   
But instead of XY coordinates interpolation, it interpolates angles  
between resampled segments. That produces an interpolated shape,    
but for a proper morph, one needs to account for the translation    
between ROIs. So if we choose "**Always first**", the translation    
will be applied between the coordinates of "first" and "first" ends:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/36cb5f49-82ea-49ee-8f64-45eb5a0ae579">
	<img width="380"  alt="Morphing first" src="https://github.com/user-attachments/assets/61326ad6-a04c-4975-882f-f6f5f101f037">
</picture>     
  
Notice that the interpolated position of the "first" end forms a straight line.    

Now, the result of "**Always last**" will look like this,   
where the "last" end will be translated along the line:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/072aaa2d-28bb-4d4d-97bb-e9b05b95d7b3">
	<img width="380"  alt="Morphing last" src="https://github.com/user-attachments/assets/ad534303-a289-4ea8-b598-461cc1082519">
</picture>  

And the "**Closest**" setting will use the mapping between the "first" end of ROI1    
and the "last" end of ROI2, since the distance between them is the shortest:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/e5507241-455a-45f0-ae76-2348a47fab26">
	<img width="380"  alt="Morphing closest" src="https://github.com/user-attachments/assets/d17b6b1d-a222-4c83-a860-aa3b4e2640c9">
</picture> 

Practically, in my opinion, this mode is helpful    
if you analyze something that appears to have a clamped or pinned end    
and in 90% of cases, you can safely choose "**Closest**".   

### Using centroid

But if the clamped end is not observed, and both ends seem to move   
independently, you can activate "**Use centroid**" option.   
In this case, the translation will be calculated via the center of mass.   
 
This is how it will look for the "**Closest**" option:    
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/4d6d8280-5806-48bf-9af4-f4e7e57b4db0">
	<img width="380"  alt="Morphing centroid closest" src="https://github.com/user-attachments/assets/8ec03a60-519b-4cb6-92f1-d525cb7dfea7">
</picture>   

For this mode, "Closest" restores the mapping between closest ends.   
But if using "**Always first/last**", we can force "inverse" mapping,    
but there would be no difference between "Always first/last" options,    
since in this case we do not use ends positions:    

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/da814ae9-c16c-4801-9183-eeaee75d116d">
	<img width="380"  alt="Morphing centroid first last" src="https://github.com/user-attachments/assets/0f35d765-94c6-477f-8bd0-f14a18bfb070">
</picture> 


  
 

      