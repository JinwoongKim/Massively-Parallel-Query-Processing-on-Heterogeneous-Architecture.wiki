## Nvprof
Sometimes, you have no idea why the program shows better performance than others even though you wrote that program. Actually, it happens all the time for everyone, and that's why you need to know about _**nvprof**_. Nvprof gives you more details about the performance in terms of global memory access patterns, throughput, cache hit/miss, etc.

[Nvprof](http://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-overview) is the command-line profiling tool which is developed by [Nvidia](www.nvidia.com).

### Useful Options
`--profile-from-start off` option enables you to profile your program from the line that has `cudaProfilerStart();` to the line that has `cudaProfilerStop();`


### Cautions!
Please disabled `DumpToFile/DumpFromFile` function and comment out `-default-stream per-thread` from Makefile to collect metrics and events for this project

