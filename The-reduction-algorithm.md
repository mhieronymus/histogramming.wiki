If no bin edges are given we need to calculate the edges by ourself. We do this by calculating the maximum and minimum in each dimension.   

At first we initialize our maximum for each dimension with `CUDART_NEG_INF_F` and the minimum with `CUDART_INF_F` in global memory. This is where we want to store our results.  
Those values are defined by   
`#define CUDART_INF_F __ull_as_fType(0x7ff0000000000000ULL)`   
`#define CUDART_NEG_INF_F __ull_as_fType(0xfff0000000000000ULL)`
Since the user can change the floating type, we use the IEEE 754 standard for infinity for **unsigned long long** which can easily be casted to **float** and **double**.  

![Max reduction](https://github.com/PolygonAndPixel/histogramming/blob/master/plots/Max_reduction.png?raw=true)   
The picture above shows most of the algorithm:   
**Step 1**:   
Each thread copies one value from global memory to its shared memory.  
**Step 2**:  
Only if there are more values than threads: Every thread reads the next elements in global memory and copies it to shared memory if it is bigger (max reduction) or smaller (min reduction) than the currently stored value. Repeat step 2 until all values from global memory have been read.  
**Step 3**:  
Now we start to take half of the threads in each step to compare the values with the other half until one thread is left:   
Half of the threads in a block read the second half of the values in shared memory and compare it to the first half.  
**Step 4**:  
A quarter of the threads in a block read the second quarter of the values in shared memory and compare it to the first quarter.   
**Step 5**:
The first thread compares the second element to the first one in shared memory.  

After the reduction in shared memory is done the first thread of each block writes its value to global memory using   
`atomicMaxfType(&d_max[d], shared_max[0]);`   
`atomicMinfType(&d_min[d], shared_min[0]);`   
where `d_max` and `d_min` are in global memory, `d` is the dimension we are currently looking at and `shared_max` and `shared_min` is the shared memory from the algorithm above.   

![Block wise reduction](https://github.com/PolygonAndPixel/histogramming/blob/master/plots/Block%20reduction.png?raw=true)   

The blue arrows indicate that more events than threads are stored in global memory hence the additional copy to block 0.   

### Using atomic max and atomic min operations
CUDA does not provide an atomic max or atomic min operation for floats and doubles (see [CUDA Toolkit Documentation](https://docs.nvidia.com/cuda/cuda-c-programming-guide/#atomicmax)) but we can perform any kind of atomic operation with **compare and swap** (short: CAS):  
```C++
__device__ fType atomicMaxfType(fType *address, fType val)
{
    changeType* address_as_ull = (changeType*) address;
    changeType old = *address_as_ull, assumed;
    while(val > __change_as_fType(old))
    {
         assumed = old;
         old = atomicCAS(address_as_ull, assumed, __fType_as_change(val));
    }
    return __change_as_fType(old);
}
```
We use **fType** and **changeType** since we do not know if we are using floats or doubles. **Double** can be casted to **unsigned long long** and **float** can be casted to **int** (and the other way round. If you try to cast **unsigned long long** to **float** you get messy results). 
We use `atomicCAS` to compare the value at the destination with what we assume to be there. If another thread writes a new value in the meantime we get the new value at the destination and we try to write there again if the new value is still smaller than the value we want to write. 
