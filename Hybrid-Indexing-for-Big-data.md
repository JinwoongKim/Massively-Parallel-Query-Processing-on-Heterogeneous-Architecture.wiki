### **Introduction**  
**Big data**

say something

### **Background and Motivation**
**The problem of previous approach.**  
**GPU has a limited memory size**  
**Fully utilize both CPU and the GPU**  


### **Hybrid Indexing**
**Overview**  
Traverse internal nodes on CPU. Scanning leaf nodes on the GPU in parallel.

**Chunk size**
chunk size is multiple of # of degrees (threads) 
Chunk size should be calibrated during the execution by measuring the time of  
Also- chunk size should be larger than kernel launching overhead + thread spawn overhead + blah blah

**load-balance btw CPU and GPU **  
how many levels will be scanned by GPU?

**a couple of heuristic algorithms **

** How to cluster the data ?? hilbert? k-means? **  


** How to enable hybrid indexing to execute multiple queries **


### ** Evaluations **  
In evaluations, write down the copy and host-device calling overhead
** Compare the performance with CPU version or GPU version which incurs copy overhead. **

### ** Future work **
** KNN  

 


