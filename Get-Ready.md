##Need to Know(Skill requirements)
Understanding _**C/C++**_ and _**CUDA**_ languages are required to read this project. Although I tried to leave comments as much as possible for readers who have interested in this project, knowledge about those languages leads you to better understanding.


##Compile Flags

###GPU Scheme Compile Option

  Option        | Support
--------------- | ---------------------------------------------
          sm_20 | Basic features + Fermi support
sm_30 and sm_32 | + Kepler support + Unified memory programming
sm_35	        | + Dynamic parallelism support
sm_50, sm_52, and sm_53	| + Maxwell support

Read more in [Nvidia](http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#ixzz3vBhCLQwJ)


##Threading Building Blocks (TBB) Library
TBB library is need for parallel CPU Sorting
download(https://www.threadingbuildingblocks.org)

##NVVP
Sometimes, you need to use NVVP to profile this project, for that, please disable DumpingFunction(DumpToFile, DumpFromFile) since it clashes with NVVP for some reasons.
