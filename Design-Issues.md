##Naming
###Use transformed data structure "SOA" (Structure of Arrays)
In our previous study, we found that accessing global memory is one of the main bottlenecks in CUDA program. 
In order to resolve this problem, we transform node structures as SOA(Structure of Arrays) manner. When we scan leaf nodes in parallel, SOA structure shows up to 14x better performance compared to AOS (Array of Structure).

In this project, we call that transformed nodes as *"Node_SOA"*

##Child Pointers in *"Node"* and *"Node_SOA*"
###Use offset instead of pointers
Parent nodes don't have pointers to access their children. Instead of pointers, they have child offset to access their child.

Main reason to use offset is node moving overhead between *Host* and *Device*. Whenever we move the node btw *Host* and *Device*, we must reset the child pointer with target memory address. Of course, it can be performed in parallel on the GPU, but it's meaningless.

Another issue regarding a child pointer is that leaf node's child offset stores it's parent node in MPHR-tree so that we can easily access to their parent nodes in MPRS algorithm.

###Leaf Node Count and Node SOA Count

When we build an index in a top-down fashion, leaf nodes are not in contiguous memory but across the memory. In order to maximize the scanning performance on the GPU, we don't copy the leaf nodes of the tree built on CPU but copy branches to the GPU. In this case, the number of leaf nodes and the number of node in GPU are different. To distinguish these two counts, the hybrid indexing scheme uses `node_soa_count` adjunctively. 