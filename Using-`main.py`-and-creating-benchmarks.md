In this section I am going to explain how you can run tests, plot the results and how you can plot histograms using different approaches for the GPU and the using the CPU. If you would like to use `gpu_hist.py` with your own software then please follow this [link]().

### Running a benchmark test
In order to run a benchmark test you may use

`python main.py --tests --outdir dir`

or

`python main.py --tests --outdir dir --device_data`

`dir` refers to the folder you want the benchmark results to be saved. Several plots will be created, e.g.
`elements_0_Speedup_test_device_data.png`. The first part refers to the x-axis of the plots which can be the number of bins or the number of elements. In this example the x-axis is the number of elements and each plot has a fixed number of bins. There are four plots in each image with single precision on the left side and double precision on the right side. `device_data` indicates that allocated data on the GPU has been used.
![Example with an i5 2400k and a GTX 960](https://github.com/PolygonAndPixel/histogramming/blob/master/runtime/1_Speedup_test_device_data_i5_2400k_GTX960.png?raw=true)
Example with an i5 2400k and a GTX 960.

### Plotting histograms with several approaches
You have the following options:
 * `--full`: Full test with comparison of numpy's histogramdd and GPU code
 with single and double precision and the GPU code with shared and global memory.
 * `--GPU_shared`: Use GPU code with shared memory. If --GPU_both is set, then
  --GPU_shared will be ignored.
 * `--GPU_global`: Use GPU code with global memory. If --GPU_both is set, then
  --GPU_global will be ignored.
 * `--GPU_both`: Use GPU code with shared memory and global memory and compare both.        
 * `--CPU`: Use numpy's histogramdd.        
 * `--all_precisions`: Run all specified tests with double and single precision.
 * `-s`, `--single_precision`: Use single precision. If it is not set, use double precision.
 If --all_precisions is used, then -s will be ignored.
 * `-d`, `--data`: Define the number of elements in each dimension for the input data.  
 * `--device_data`: Use device arrays as input data.
 * `--dimension`: Define the number of dimensions for the input data and the histogram.
 * `-b`, `--bins`: Choose the number of bins for each dimension    
 * `-w`, `--weights`: (Randomized) weights will be used on the histogram.  
 * `--use_given_edges`: Use calculated edges instead of calculating edges during histogramming.
 * `--use_irregular_edges`: The number of edges varies with number of bins/2 for each dimension. The mean should be at least 6 bins for each dimension.
 * `--outdir`: Store all output plots to this directory. If they don't exist,
 the script will make them, including all subdirectories.
 If none is supplied no plots will be saved.
 * `--test`: Make a test with all versions and create plots in the directory given with `--outdir`

For example you may use

`python main.py -d 100000 -b 5 --dimension 3 --use_irregular_edges --outdir plots --GPU_shared`

This command is going to create something like the following histogram:
![Example histogram](https://github.com/PolygonAndPixel/histogramming/blob/master/plots/GPU%20shared%20memory,%20double.png?raw=true)
This histogram should have 5 bins in each dimension but by using `--use_irregular_edges` we get a randomized number of bins with 5 bins as mean (e.g. in z-dimension we have 7 bins and in x- and y-dimension there are 4 bins). In total there are 4 x 4 x 7 = 112 bins. We used 1e5 events where each event has 3 dimensions (therefore 3 x 1e5 doubles are sent to the GPU).