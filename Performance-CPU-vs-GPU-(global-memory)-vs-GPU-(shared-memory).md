Here there are some timings which are done with an i5 2400k and a GTX 960 compared to `histogramdd` of `numpy`. If you would like to create some tests by yourself please visit [this page](https://github.com/PolygonAndPixel/histogramming/wiki/Using-%60main.py%60-and-creating-benchmarks).   
All images and some more can be found [here](https://github.com/PolygonAndPixel/histogramming/tree/master/runtime).

### Single precision vs Double precision   
![1D with 10 bins](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_1_n_bins_10_Speedup_test_.png)   
On the left side we have the timings using single precision and on the left side using double precision. Using double precision is not very expensive in this case. From top to bottom we can compare the difference by using edges or calculating them before histogramming with a [reduction algorithm](https://github.com/PolygonAndPixel/histogramming/wiki/The-reduction-algorithm). In this example there are only 10 bins. Therefore we can hardly see any difference between those two timings.   

### Given edges vs calculating edges   
![1D with 1000 bins](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_1_n_bins_10000_Speedup_test_.png)   
Here there are 10000 bins used and using given edges leads to a "speeddown" and calculating the edges leads to a speedup over 10. Without given edges we can exploit that the bins are evenly spaced which results in such a speedup.   

### Copy arrays vs preallocated arrays   
![1D with 1000 bins](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_1_n_bins_1000_Speedup_test_.png)   
![1D with 1000 bins and preallocated array](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_1_n_bins_1000_with-device-samples_Speedup_test_.png)   
If you compare both images above you may notice there is little difference if you use given edges. Without given edges we can exploit the evenly spaced bins again and gain a bigger speedup by using data which is already allocated on the GPU.   

### 1D vs 3D   
![1D with 10 bins and preallocated array](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_1_n_bins_10_with-device-samples_Speedup_test_.png)   
![3D with 10 bins and preallocated array](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/n_dims_3_n_bins_10_with-device-samples_Speedup_test_.png)   
Above we can see how this algorithm scales with the number of dimensions. In all cases we gain an even bigger speedup by using many dimensional data. Please note: Whenever there isn't enough shared memory the algorithm switches to global memory usage. By using 3D data we ran out of shared memory and therefore the timings for global and shared memory are the same.   

### Conclusion   
 * More elements lead to a bigger speedup starting with about 1e5 elements.
 * More bins lead to a bigger speedup only if you don't provide edges.
 * More bins may even lead to a "speeddown" with 1e4 bins if edges are given.
 * Double precision is only slightly more slowly than single precision.
 * Using already allocated data on the GPU results in a speedup.
 * Many dimensional data results in a slightly higher speedup.