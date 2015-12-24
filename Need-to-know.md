#Compile
###Dependency of header files
Whenever you edit header files like `config.h`, `macro.h`, `logger.h` which don't have any cpp files, you must recompile the entire project.

*Anyway, I'm working on it* - for now, I hard coded header dependency in Makefile, 

for example, in `src/node/Makefile`
~~~makefile
  1 OBJECTS=branch.o \
  2         node.o \
  3         g_node.o
  4
  5 INC=-I. -I../.
  6
  7 all: $(OBJECTS)
  8
  9 %.o: %.cpp %.h ../common/config.h
 10   $(NVCC) -x cu $(NVCCFLAGS) $(INC) -dc $< -o $@
 11
 12 clean:
 13   rm -f *.o
~~~
 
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