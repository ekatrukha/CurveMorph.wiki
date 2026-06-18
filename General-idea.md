The plugin can build a kymograph along the bending/undulating   
curves/lines/filaments (think microtubules, cilia, neurites, etc).   

Here is "one movie illustration" of plugin features on the growing neurites timelapse,    
courtesy of [@cleterrier](https://github.com/cleterrier) lab:   

https://github.com/user-attachments/assets/df8bae30-172e-4b88-8d1d-c8e620035293


   

For a more detailed step-by-step example, here is a timelapse recording of 
a growing and [bending microtubule](https://pubmed.ncbi.nlm.nih.gov/24462000/)   
with kinesins running along it.   

<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example.gif">
	<img alt="example movie" src="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example_white.gif">
</picture>     
 
You can provide a reference ROIs at different time points of the movie,   
shown here (6 ROIs for 100 frames).   
Usually, making reference/keyframe ROIs is an iterative process.    
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example_result_ROIsinput_extended.gif">
	<img alt="example movie with reference ROIs" src="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example_result_ROIsinput_extended_white.gif">
</picture> 
  
The plugin will morph (or interpolate) ROI shapes at all intermediate frames:   
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example_result_ROIsinterp.gif">
	<img alt="example movie with interpolated ROIs" src="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/example_result_ROIsinterp_white.gif">
</picture>    
  
And create a kymograph along them:   
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/kymo.png">
	<img alt="kymograph" src="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/kymo_white.png">
</picture>    
  
Optionally, it will output a straightened "kymograph stack":   
<picture>
	<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/KymoStack_example.gif">
	<img alt="kymograph stack output" src="https://raw.githubusercontent.com/ekatrukha/CurveMorph/main/logo/example/KymoStack_example_white.gif">
</picture>    