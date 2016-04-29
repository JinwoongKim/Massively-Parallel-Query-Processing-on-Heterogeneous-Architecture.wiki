##Apr 28th, 2016
### Configurations

* Number of data : 100m _(NOTE : Multi-thread streams used)_

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

* Number of queries : 1000

* selection ratio : 0.01% _(NOTE : Total Hit count is 9,999,431)_

* QuerySet : ` /home/jwkim/dataFiles/query/synthetic/synthetic_dim_query.3.bin.0.01s` _(NOTE : uniform distribution .)_


* Number of (CUDA) Blocks : 128 

* Number of (CUDA) threads : 128

* Number of Degrees : 128
 
### Performance Results
#### Execution Time(ms) by various chunk Size and CPU/GPU threads
*CPU Thread/CUDA Blocks 

ChunkSize | 1/128*   |  2/64    | 4/32     | 8/16     | 16/8
----------|----------| ---------|----------|----------|--------
    1     | 2037.7   |  2126.8  | 2230.1   | 2359.9   | 2654.6 
    2     | 1203.1   |  1112.3  | 1338.2   | 1346.8   | 1691.2   
    4     | 694.0    |	672.7   |  652.4   |  676.8   |  878.4   
    8     | 437.0    |  390.8   |  404.9   |  356.6   |  604.1
   16     | 355.1    |  268.6   |  219.8   |  250.8   |  400.8
   32     | 236.9    |  219.5   |  176.7   |  144.0   |  276.6
   64     | 178.8    |  152.5   |  103.3   |  129.7   |  188.6
  128     | 158.6    |  114.9   |   76.3   |   91.6   |  137.4
  256     | 155.4    |   94.5   |   76.0   |   65.9   |  108.3
  512     | 140.9    |   93.4   |   79.4   |   71.9   |   98.5
  768     | 134.1    |  102.3   |   81.3   |   68.9   |  132.0
 1024     | 141.7    |  110.6   |   84.3   |   84.5   |  148.5

#### Execution Time(ms) by various chunk Size and CPU/GPU threads without GPU kernel
*CPU Thread/CUDA Blocks 

ChunkSize | 1/128*   |  2/64    | 4/32    | 8/16   | 16/8
----------|----------| ---------|---------|--------|--------
    1     | 547.7    |  308.9   | 170.7   | 84.9   | 82.2
    2     | 416.1    |  199.5   | 102.4   | 62.2   | 46.9
    4     | 216.6    |  154.3   |  72.0   | 46.5   | 44.3
    8     | 205.7    |  124.2   |  43.9   | 33.8   | 32.6
   16     |  93.6    |   94.0   |  36.5   | 29.1   | 30.0
   32     | 146.2    |   80.1   |  36.0   | 30.5   | 25.7
   64     | 129.0    |   71.1   |  27.7   | 24.8   | 27.2
  128     | 112.4    |   63.0   |  24.5   | 26.0   | 25.6
  256     | 104.7    |   65.0   |  22.3   | 21.6   | 27.4
  512     |  98.7    |   54.5   |  21.6   | 25.9   | 27.3
  768     | 112.8    |   59.3   |  24.5   | 24.0   | 26.0
 1024     |  96.4    |   54.3   |  41.4   | 26.1   | 25.2


#### Jump count by chunk size
ChunkSize |    1   |   2   |    4   |   8    | 16     |  32   | 64   | 128  | 256  | 512 | 768  | 1024
----------|--------|-------|--------|--------|--------|-------|------|------|------|-----|------|-----
          | 184.43 | 97.85 | 52.94  |  29.73 |  18.80 | 12.14 | 8.01 | 5.82 | 4.16 |3.26 | 2.90 | 2.65


#### Number of visited Nodes
ChunkSize |   1   |   2   |   4   |   8   | 16   |  32  | 64   | 128  | 256  | 512  | 768  | 1024
----------|-------|-------|-------|-------|------|------|------|------|------|------|------|-----
CPU       |751,775|405,282|225,176|131,730|86,594|57,986|39,406|28,881|21,564|17,467|15,937|14,815 
GPU   |184,428|195,702|211,776|237,872|300,800|388,416|512,320|745,088|1,063,936|1,669,632|2,227,200|2,717,696 
CPU+GPU |936,203|600,984|436,952|369,602|387,394|446,402|551,726|773,969|1,085,500|1,687,099|2,243,137|2,732,511 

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
*(#), # is Chunk size

Async  | MPHR   |  Hybrid(128)* | Hybrid(16) | Hybrid(8)| Hybrid(4)| Hybrid(2)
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