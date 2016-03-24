###Motivation
Sensors and other devices generate truly large amount of data every day. It used for ... For example. It commonly made from multi-dimensional array.

GPU has emerged as a new performance accelerator, it shows good perforamnce on Indexing too.

However, GPU has a limited memory space. It is hard to ....

So we proposed .... 

since overlapped data are commonly smaller than memory space. which means we don't need to access whole data on the GPU.
We prune out the on CPU and scan some small part..
 
Imagine you have unlimited GPU memory space. 


###Hybrid Indexing
The main idea is that ...

####Construction
1. Top-down construction
We no long need to build an index bottom-up...

####Optimization
Chunk size should be flexible(changed frequently) depending on both host and device system properties

Evict policy ??
자주 엑세스 되는 애들은 쥐피유에 머무르게?(hash function)

###Evaluation
To test memcpy overhead, query가 무조건 gpu에 있는 데이터를 엑세스하게 하면 baseline
Skewed dist이 uniform이랑 시간이 비슷하면 오버헤드 가 적다

