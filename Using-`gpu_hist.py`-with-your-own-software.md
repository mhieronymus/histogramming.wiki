The interface is very similar to [`numpy.histogramdd`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.histogramdd.html). If you are using `histogramdd` already you shouldn't have a lot of work to include `gpu_hist.py`.
You need to instantiate `gpu_hist` once by using:

`histogrammer = gpu_hist.GPUHist()`

`gpu_hist` uses `np.float64` by default but you can change the precision of your events by using

`histogrammer = gpu_hist.GPUHist(np.float32)`

After that you can get your histogram with (please note that I used the description of [`numpy.histogramdd`](https://docs.scipy.org/doc/numpy/reference/generated/numpy.histogramdd.html) for some parameters):

**gpu_hist.get_hist(** *sample*, *shared=True*, *bins=10*, *normed=False*,
*weights=None*, *dimensions=1*, *number_of_events=0* **)**    
### Parameters:   
**sample**: *array or cuda.DeviceAllocation or list of cuda.DeviceAllocation*  
The events to be histogrammed. It must be an (N,D) array with N elements and D dimensions or a device array with N x D entries in the desired precision (double or float). A (D) list of (N) device arrays where each array holds one dimension works for 3 or less dimensions. The latter should be faster than the other inputs.

**shared**: *bool, optional*  
If False, global memory will be used for computing the histogram. This should be done for debug purpose or if you want to compare the speed between the global and shared memory approach.

**bins**: *array or list of arrays or list or int, optional*  
 * An array of arrays describing the bin edges along each dimension
 * A list of arrays describing the bin edges along each dimension
 * A list describing the number of bins for each dimension
 * The number of bins for all dimensions

**normed**: *bool, optional*  
If False, returns the number of samples in each bin. If True, return the bin density `bin_count / sample_count / bin_volume`.
This is not implemented yet!

**weights**: *(N,) array, optional*  
An array of values *w_i* for each sample *(x_i, y_i, z_i, ...)*. Weights are normalized to 1 if normed is True (not implemented yet). If normed is False, the values of the returned histogram are equal to the sum of the weights belonging to the samples falling into each bin.   

**dims**: *int, required if events are cuda.DeviceAllocation*  
Give the number of dimensions for your events.

**number_of_events**: *int, required if events are cuda.DeviceAllocation or list of cuda.DeviceAllocation*  
Give the number of events for your device_array.

####Returns:
**hist**: *ndarray*  
The multidimensional histogram of the events. Click [here](https://github.com/PolygonAndPixel/histogramming/wiki/Using-%60main.py%60-and-creating-benchmarks) to see an example.

**edges**: *list*    
A list of D arrays describing the bin edges for each dimension.

