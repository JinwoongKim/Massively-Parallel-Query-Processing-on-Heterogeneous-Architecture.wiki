##Naming
###Use transformed data structures "SOA" (Structure of Arrays)
In order to improve the performance in terms of global memory access, node structures should be transformed in SOA(Structure of Arrays) manner.

In this project, we call that transformed nodes as *"Node_SOA"*

##Child Pointers in *"Node"* structure
###Use offset instead of pointers
Parent nodes don't have pointers to access their children. Instead of pointers, they have child offset to access their child.

Main reason for using offset is node moving overhead between *Host* and *Device*. Whenever we move the node btw *Host* and *Device*, we must reset the child pointer with target memory address. Of course, it can be performed in parallel on the GPU, but it's meaningless.

Another issue regarding a child pointer is that leaf node's child offset stores it's parent node in MPHR-tree so that we can easily access to their parent nodes in MPRS algorithm.