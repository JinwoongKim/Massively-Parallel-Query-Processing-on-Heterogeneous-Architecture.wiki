#Compile Flags

###GPU Scheme Compile Option

  Option        | Support
--------------- | ---------------------------------------------
          sm_20 | Basic features + Fermi support
sm_30 and sm_32 | + Kepler support + Unified memory programming
sm_35	        | + Dynamic parallelism support
sm_50, sm_52, and sm_53	| + Maxwell support

Read more in [Nvidia](http://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#ixzz3vBhCLQwJ) 

#Naming
###Transformed data structures (Structure of Arrays)
In order to improve the performance in terms of global memory access, node structures should be transformed in SOA(Structure of Arrays) manner.

In this project, we call that transformed nodes as *"Node_SOA"*

#Child Pointers in *"Node"* structure
###Use offset instead of pointers
Parent nodes don't have pointers to access their children. Instead of pointers, they have child offset to access their child.

Main reason for using offset is node moving overhead between *Host* and *Device*. Whenever we move the node btw *Host* and *Device*, we must reset the child pointer with target memory address. Of course, it can be performed in parallel on the GPU, but it's meaningless.