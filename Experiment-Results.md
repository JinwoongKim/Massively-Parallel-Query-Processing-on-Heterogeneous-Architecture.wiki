##Apr 26th, 2016
### Configurations

* Number of data : 100m _(NOTE : No stream used)_

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

* Number of queries : 1000

* selection ratio : 0.000089% _(NOTE : Total Hit count is 89091)_

* QuerySet : ` /home/jwkim/dataFiles/query/real/real_dim_query.3.bin.0.01s.40m` _(NOTE : the query set for synthetic dataset has not been generated yet, the query set for NOAA has been used for this evaluation.)_


* Number of (CUDA) Blocks : 1 _(NOTE : No concurrent query processing has been occured)_ 

* Number of (CUDA) threads : 128

* Number of Degrees : 128
 
### Performance Results
#### Execution Time by Chunk Size
* (#), # is Chunk size

Async  | MPHR   |  Hybrid(128) | Hybrid(16) | Hybrid(8)| Hybrid(4)| Hybrid(2)
-------|------- | -------------|------------|----------|----------|-------------
 X     | 246.6ms|   520.0ms    |  178.6ms   | 153.9ms  | 160.7ms  | 190.2ms
 O     |        |   484.3ms    |  128.3ms   | 95.0ms   | 85.6ms   | 92.7ms 
Speedup|        |   1.07x      |     1.3x   |   1.6x   |   1.8x   | 2.0x

#### Execution Time (CPU/GPU)

Device | Hybrid(128) | Hybrid(16)| Hybrid(8)| Hybrid(4)| Hybrid(2)
-------| ------------|-----------|----------|----------|----------
CPU    | 16.9ms      | 23.3ms    | 30.1ms   | 27.4ms   | 30.3ms 
GPU    | 503.1ms     | 155.3ms   | 123.8ms  | 133.3ms  | 159.9ms
CPU(%) | 4%          | 14%       | 20%      |  18%     | 16%
GPU(%) | 96%         | 86%       | 80%      |  82%     | 84%

*NOTE : Since we use a single cuda thread blocks, GPU became the performance bottleneck in this evaluation. 

#### Number of visited Nodes

Device|   MPHR  |  Hybrid(128)  | Hybrid(16)  | Hybrid(8) | Hybrid(4) | Hybrid(2)
-----|--------- | --------------|------------|-----------|-----------|--------------
CPU  | 0        |   18,641      |  35,814    | 45,850    | 73,930    |   153,713
GPU  |  29,174  |  195,328      |  37,792    | 22,944    | 16,496    |    13,350
CPU+GPU  |  29,174  |  213,969  |  73,606    | 68,794    | 90,426    |   167,063


#### Findings
* Async로 인한 성능 향상이 거의 2배까지 된다. 
그런데 chunk size가 128일때보다 chunk size가 16일때 성능 향상이 더 많은데 그 이유는, chunk size가 128일때는 CPU 방문 노드와, GPU 방문 노드 수 차이가 많이나서 상대적으로 한명이 놀기 때문.
질문) .. 방문 노드가 비슷하다는게, 서로 실행 시간이 비슷하다는걸 뜻하지는 않을껄? 

* MPHR이 29,174개의 노드를 방문할때에 Hybrid(16)은 37,792의 노드를 방문함에도 수행속도가 155.3ms로 MPHR의 수행속도(246.6ms)보다 빨랐다 이는 계속해서 연속된 메모리만을 읽었기 때문인 것 같다.


##Apr 20th, 2016

### Performance Analysis of The Prototype of Hybrid Indexing
* Number of data : 16m

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

   CPU  |  CPU + GPU | CPU + GPU + Memcpy
------- | -----------|-------------------
  13ms  |   19ms     |  65m

With the same dataset configuration, MPHR shows 2~3ms execution time.

In a manner of a speaking, the performance will be improved since the memcpy overhead can be eliminated easily.

But still, more optimizations are needed.

After optimizing memcpy(142nd commit), it shows 21ms


##Mar 2nd, 2016

###MPHR Trees

* Number of data : 32m

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/real/NOAA0.bin`

Sorting |Bottom-up Construction
------- | -------------
  2.2s  |   0.07s

##Mar 18th, 2016

###Sorting Time on CPU

* Number of data : 200m

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

Sorting |Bottom-up Construction
------- | -------------
  246.8s  |   ?

##Dec 22nd, 2015

###MPHR Trees

* Number of data : 32m

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/real/NOAA0.bin`

Sorting |Bottom-up Construction
------- | -------------
  2.5s  |   0.07s