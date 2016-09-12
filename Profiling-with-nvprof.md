To get more details, you may need to know how to use _**nvprof**_. [Nvprof](http://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-overview) is the command-line profiling tool which is developed by [Nvidia](www.nvidia.com).

Options
'--profile-from-start off' option enables you to profile your program from the line that has "cudaProfilerStart();" to the line that has "cudaProfilerStop();"


Cautions!
Please disabled 'DumpToFile/DumpFromFile' function to profile this project

