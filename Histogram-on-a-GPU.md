This algorithm is based on a [devblog by NVIDIA](https://devblogs.nvidia.com/parallelforall/gpu-pro-tip-fast-histograms-using-shared-atomics-maxwell/).   
We distinguish between an algorithm where the edges are given and an algorithm where only the number of bins for each dimension are given. In addition we need to distinguish between a shared memory approach and a global memory approach.  
All approaches create a local histogram for each block which is merged in a single kernel.

### Before calculating the histogram
If no edges are given we need to calculate the bin width in each dimension using a [reduction algorithm](https://github.com/PolygonAndPixel/histogramming/wiki/The-reduction-algorithm). This algorithm needs some shared memory which is `blockDim.x * 2 * sizeOf(int)` bytes where every thread copies one element for each reduction.  
The local histograms need `n_flat_bins * sizeOf(int)` bytes each in shared memory if this approach is used. This limits the maximum number of bins for shared memory, e.g. an int is 4 B while a [GTX 1080 has 96 KB shared memory](http://international.download.nvidia.com/geforce-com/international/pdfs/GeForce_GTX_1080_Whitepaper_FINAL.pdf). Therefore a GTX 1080 can hold a histogram with max 24000 bins. Keep in mind that multiple dimensions lead to many bins, e.g. 29x29x28 = 23.548 bins in total.  
We currently use as many threads as possible in each block. The number of blocks is determined by the number of events which need to be processed, e.g. with 1024 threads in each block and 10241 events we create 11 blocks.

### Creating local histograms in global memory
Each block gets one histogram assigned which is in global memory (there are `gridDim.x` many histograms). Therefore each block initializes its histogram with 0. A `__syncthreads()` is needed here before we count the entries in each bin.     
Next each thread reads one event from global memory, loops over its dimensions and assigns it to a bin. This bin is incremented by an `atomicAdd` in global memory.   
If no edges are given:   
We calculate the bin width in each dimension and the current bin in this dimension is given by `(event-min)/bin_width` thus avoiding a search for the correct bin.  
If edges are given:  
We loop over the edges in the current dimension and increment the current bin as long as the event is bigger than the right edge and as long as the current bin is smaller than the total number of bins available. This could be enhanced by using a binary search instead of a linear search for the right bin in future implementations.  
The current implementation does not use overflowing or underflowing events. Those events are put to the last or first bin in the current dimension.   

### Creating local histograms using shared memory
This algorithm works just like the one above but the local histograms are saved in shared memory. In addition to that we need a `__syncthreads()` right after creating local histograms and before every thread copies one bin (or more if there are more bins than threads in a block) of the shared histogram to global memory.

### Merging local histograms
Independently from the used kernel before we can start `histogram_final_accum` in order to merge all histograms. We loop over all bins where each thread gets one bin and we count the number of entries for this bin in each histogram. Each thread stores its bin to one global histogram. This could be enhanced by using a sum reduction on each bin if thousands of blocks have been used and thus thousands of local histograms have been created (which is unlikely. See **Before calculating the histogram**).

### Bad practice
The events are stored in global memory with all the dimensions in subsequent memory, e.g.  
`[x_0, y_0, z_0, x_1, y_1, z_1, x_3, y_3, z_3,...]`  
If every thread takes one element and loops over it then we are not reading from global memory in an [coalesced fashion](http://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#coalesced-access-to-global-memory). We either have to copy the elements in a different pattern or we need to alter the algorithm for a coalesced memory access. This is true if we are using more than one dimensional events.