This algorithm is based on a [devblog by NVIDIA](https://devblogs.nvidia.com/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell/).   
We distinguish between an algorithm where the edges are given and an algorithm where only the number of bins for each dimension are given. In addition we need to distinguish between a shared memory approach and a global memory approach. We start with a less detailed explanation and then we show the differences between the cases we just described.

### Before calculating the histogram
Bla about blocks and grids and shared memory

### Histogram using global memory
Each block gets one histogram assigned which is in global memory (there are `gridDim.x` many histograms). Therefore each block initializes its histogram with 0. A `__syncthreads()` is needed here before we count the entries in each bin.     
Next each thread reads one event from global memory, loops over its dimensions and assigns it to a bin. This bin is incremented by an `atomicAdd` in global memory.   
If no edges are given:   
We calculate the bin width in each dimension and the current bin in this dimension is given by `(event-min)/bin_width` thus avoiding a search for the correct bin.  
If edges are given:  
We loop over the edges in the current dimension and increment the current bin as long as the event is bigger than the right edge and as long as the current bin is smaller than the total number of bins available. This could be enhanced by using a binary search instead of a linear search for the right bin in future implementations.  
The current implementation does not use overflowing or underflowing events. Those events are put to the last or first bin in the current dimension.   