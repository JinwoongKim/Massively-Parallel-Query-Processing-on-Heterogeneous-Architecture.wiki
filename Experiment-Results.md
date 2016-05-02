##Apr 28th, 2016
### Configurations

* Number of data : 100m _(NOTE : Multi-thread streams used)_

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

* Number of queries : 1000

* selection ratio : 0.01% _(NOTE : Total Hit count is 9,999,431)_

* QuerySet : ` /home/jwkim/dataFiles/query/synthetic/synthetic_dim_query.3.bin.0.01s` _(NOTE : uniform distribution .)_

* Number of (CUDA) Blocks : 128 _(NOTE : Can be changed in the some evaluations)_

* Number of (CUDA) threads : 128

* Number of Degrees : 128
 
### Performance Results

#### Scalability

I measure the total query execution time(ms) with various CPU threads/CUDA thread blocks.

*Number of CUDA blocks for MPHR, Number of CPU threads and number of CUDA blocks for Hybrid Indexing, for example, 128 means 128 CPU threads and 128 CUDA blocks were used for that evaluation. In order to process a query, 1 CPU thread and 1 CUDA block were used.
 
              |   1*   |   2   |   4   |   8   |   16  |  32   |  64   | 128
--------------|--------|-------|-------|-------|-------|-------|-------|-----
MPHR          | 1789.5 | 967.1 | 509.0 | 263.6 | 135.9 | 70.5  | 36.2  | 19.2
Hybrid(C: 8)  | 1160.3 | 699.0 | 428.2 | 410.7 | 609.0 | 610.9 | 728.8 | 676.5


#### Visited Node

Table 1. MPHR                      Table 2. Hybrid(C: 8) 


 MPHR| NodeType| Count   | Hybrid(C: 8)  | Device | Count    
 ----|---------|---------|---------------|--------|--------
     |Root     | 11,937  |               |  CPU   | 131,730
     |Others   | 238,592 |               |  GPU   | 237,872
     |Total    | 250,529 |               | Total  | 369,602
 

#### Execution Time(ms) by various chunk Size and CPU/GPU threads
*Number of CPU Thread/CUDA Blocks 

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


### A Performance Analysis on Hybrid Indexing

#### CPU Execution Time(ms) by various chunk Size

Measured how much time was spent on the internal node traversal

*Number of CPU Threads

ChunkSize |   1*       |  2         |   4       |   8       |  16
----------|------------| -----------|-----------|-----------|--------
   1      | 547.7(27%) | 308.9(15%) | 170.7(8%) | 84.9(4%)  | 82.2(4%)
   2      | 416.1(35%) | 199.5(18%) | 102.4(8%) | 62.2(5%)  | 46.9(3%)
   4      | 216.6(32%) | 154.3(23%) | 72(12%)   | 46.5(7%)  | 44.3(6%)
   8      | 205.7(48%) | 124.2(32%) | 43.9(11%) | 33.8(10%) | 32.6(6%)
  16      | 93.6(27%)  | 94(35%)    | 36.5(17%) | 29.1(12%) | 30(8%)
  32      | 146.2(62%) | 80.1(37%)  | 36(21%)   | 30.5(22%) | 25.7(10%)
  64      | 129(73%)   | 71.1(47%)  | 27.7(27%) | 24.8(20%) | 27.2(15%)
 128      | 112.4(71%) | 63(55%)    | 24.5(33%) | 26(29%)   | 25.6(19%)
 256      | 104.7(68%) | 65(69%)    | 22.3(30%) | 21.6(33%) | 27.4(26%)
 512      | 98.7(71%)  | 54.5(59%)  | 21.6(28%) | 25.9(36%) | 27.3(28%)
 768      | 112.8(85%) | 59.3(58%)  | 24.5(31%) | 24(35%)   | 26(20%)
1024      | 96.4(69%)  | 54.3(50%)  | 41.4(50%) | 26.1(31%) | 25.2(17%)

#### Execution Time(ms) without Async
*CPU Thread/CUDA Blocks

*(#), # is slow down

ChunkSize | 1/128*   |  2/64    | 4/32     | 8/16     | 16/8
----------|----------| ---------|----------|----------|--------
1 |  4424.4(2.17) | 3636.2(1.71) | 3050.1(1.37) | 3073.7(1.3) | 3274(1.23)
2 |  2559.3(2.13) | 2106(1.89) | 1838.3(1.37) | 1579(1.17) | 2479.7(1.47)
4 |  1492.3(2.15) | 949.3(1.41) | 1035.5(1.59) | 905.5(1.34) | 1683.7(1.92)
8 |  759.1(1.74) | 574.7(1.47) | 522.7(1.29) | 489.8(1.37) | 792.9(1.31)
16 |  709.5(2) | 390.7(1.45) | 388.7(1.77) | 348.7(1.39) | 613.2(1.53)
32 |  495(2.09) | 284.9(1.3) | 253(1.43) | 243.4(1.69) | 399.2(1.44)
64 |  396.6(2.22) | 208.2(1.36) | 149.6(1.45) | 182.8(1.41) | 244.1(1.29)
128 |  296.1(1.87) | 176.2(1.53) | 144.7(1.9) | 155.2(1.69) | 201.2(1.46)
256 |  168.8(1.09) | 153.2(1.62) | 121.5(1.6) | 121.2(1.84) | 146.6(1.35)
512 |  262.4(1.86) | 150.2(1.61) | 106.9(1.34) | 111.5(1.55) | 136.1(1.38)
768 |  289.9(2.16) | 155.6(1.52) | 126.4(1.55) | 117.7(1.71) | 125.3(0.95)
1024 |  300.6(2.12) | 154.4(1.4) | 129.8(1.54) | 118.5(1.4) | 131.4(0.88)

#### Execution Time(ms) without multi-stream
*CPU Thread/CUDA Blocks

*(#), # is slow down

ChunkSize | 1/128*   |  2/64    | 4/32     | 8/16     | 16/8
----------|----------| ---------|----------|----------|--------
1 | 1978.4(0.97) | 2019.9(0.95) | 2173.1(0.97) | 2181.8(0.92) | 2602(0.98)
2 | 1131.4(0.94) | 1113.1(1) | 1111(0.83) | 1167.4(0.87) | 1271(0.75)
4 | 662(0.95) | 609(0.91) | 586.5(0.9) | 665.4(0.98) | 912.9(1.04)
8 | 418.5(0.96) | 403.4(1.03) | 352.2(0.87) | 378.2(1.06) | 481.4(0.8)
16 | 263.3(0.74) | 255.2(0.95) | 228.3(1.04) | 239.3(0.95) | 327.5(0.82)
32 | 255.1(1.08) | 178.3(0.81) | 145.4(0.82) | 181.9(1.26) | 276.9(1)
64 | 181.5(1.01) | 123.1(0.81) | 129.2(1.25) | 178.7(1.38) | 292.7(1.55)
128 | 174.6(1.1) | 116.7(1.01) | 134.9(1.77) | 201.6(2.2) | 353.2(2.57)
256 | 93.4(0.6) | 116.2(1.23) | 145.9(1.92) | 241.3(3.66) | 442.1(4.08)
512 | 123.5(0.88) | 132.2(1.41) | 185.1(2.33) | 327.3(4.55) | 614.1(6.23)
7681 | 132.6(0.99) | 145.5(1.42) | 220.9(2.71) | 407.4(5.91) | 777.4(5.89)
1024 | 141.2(1) | 161.5(1.46) | 255.1(3.02) | 477.4(5.65) | 920(6.19)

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
* It seems Async optimization tech improves the performance up to double.
 
* MPHR이 29,174개의 노드를 방문할때에 Hybrid(16)은 37,792의 노드를 방문함에도 수행속도가 155.3ms로 MPHR의 수행속도(246.6ms)보다 빨랐다 이는 계속해서 연속된 메모리만을 읽었으며 또한 MPHR은 parallel reduction or choose left most overlapping child node등의 작업을 해야 되기 때문.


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