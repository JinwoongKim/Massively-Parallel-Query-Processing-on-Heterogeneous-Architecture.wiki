###Introduction#
####Big data
...

### Background and Motivation
#### GPU has a limited memory size
#### Fully utilize both CPU and the GPU

### Hybrid Indexing
#### Overview
Traverse internal nodes on CPU. Scanning leaf nodes on the GPU in parallel.

#### Chunk size
chunk size is multiple of # of degrees (threads) 
Chunk size should be calibrated during the execution by measuring the time of  
Also- chunk size should be larger than kernel launching overhead + thread spawn overhead + blah blah


### Evaluations
In evaluations, write down the copy and host-device calling overhead


