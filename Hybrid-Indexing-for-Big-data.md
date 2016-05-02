###Motivation
Sensors and other devices generate truly large amount of data every day. It used for ... For example. It commonly made from multi-dimensional array.

GPU has emerged as a new performance accelerator, it shows good perforamnce on Indexing too.

However, GPU has a limited memory space. It is hard to ....

So we proposed .... 

since overlapped data are commonly smaller than memory space. which means we don't need to access whole data on the GPU.
We prune out the on CPU and scan some small part..
 
Imagine you have unlimited GPU memory space. 

Internal nodes 탐색은 CPU가 적합 because of back tracking, dead space problem, cache hit, and bottom-up construction may result result in large overlap in root node.

GPU는 brute force scanning에 "매우" 적합

각 자 자신에게 어울리는 job을 주자 take fully advantage of both CPU and the GPU...


### Challenges..
CUDA kernel launching overhead
-launch kernel multiple times... but is's hided by aysn.

GPU의 3대 난제
thread work imbalance
irregular memory access
limited memory size

CPU Thread Launching Overhead
About 1ms...

###Hybrid Indexing
The main idea is that ...

####Construction
1. Top-down construction
We no long need to build an index bottom-up...

####Optimization
There potentially exist many optimization techniques which can improve our hybrid indexing scheme.

#####Flexible Chunk Size
Chunk size should be flexible(changed frequently) depending on both host and device system properties

#####Use a part of GPU memory as a cache
We might have to prevent some data from evicting to get more cache hit ratio.(Hash function)

#####How many levels will be being scanned on the GPU?(Moved from issue#8 by Jinwoong)
Actually, it depends on the performance gap between CPU and the GPU.

<img width="648" alt="screen shot 2015-12-21 at 10 36 55" src="https://cloud.githubusercontent.com/assets/12505517/11938298/cd0a7d48-a7ce-11e5-9781-db3371210042.png">

Option 1 is scanning last level only. However, If CPU shows poor performance, GPU can scan the last two level.

###Evaluation
To test memcpy overhead, query가 무조건 gpu에 있는 데이터를 엑세스하게 하면 baseline
Skewed dist이 uniform이랑 시간이 비슷하면 오버헤드 가 적다
