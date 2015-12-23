#Compile
###Re-Compile
Whenever you edit header files like `config.h`, `macro.h`, `logger.h` which don't have .cpp files, you must recompile the entire project.

*Anyway, I'm working on it*
 
###GPU Scheme Compile Option

  Options       | Supports
--------------- | ---------------------------------------------
          sm_20 | Basic features + Fermi support
sm_30 and sm_32 | + Kepler support + Unified memory programming
sm_35	        | + Dynamic parallelism support
sm_50, sm_52, and sm_53	| + Maxwell support

Read more in [Nvidia](http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#ixzz3vBhCLQwJ) 

#Naming
###Transformed data structures (Structure of Arrays)
In order to improve the performance in terms of global memory access, node structures should be transformed in SOA(Structure of Arrays) fashion.

In this project, we call that transformed nodes as *"Transformed_Node"* or *"T_Node"* or *"G_Node(GPU_Node)"*