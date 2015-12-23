###Compile
Whenever you edit header files like `config.h`, `macro.h` which don't have .cpp files, you might recompile the entire project.
 
###Transformed data structures (Structure of Arrays)
In order to improve the performance in terms of global memory access, node structures should be transformed in SOA(Structure of Arrays) fashion.

In this project, we call that transformed nodes as *"Transformed_Node"* or *"T_Node"* or *"G_Node(GPU_Node)"*