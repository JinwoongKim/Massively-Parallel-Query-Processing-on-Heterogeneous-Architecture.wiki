##Apr 26th, 2016
### Configurations

* Number of data : 100m _(NOTE : No stream used)_

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin`

* Number of queries : 1000

* QuerySet : ` /home/jwkim/dataFiles/query/real/real_dim_query.3.bin.0.01s.40m` _(NOTE : the query set for synthetic dataset has not been generated yet, the query set for NOAA has been used for this evaluation.)_


* Number of (CUDA) Blocks : 1 _(NOTE : No concurrent query processing has been occured)_ 

* Number of (CUDA) threads : 128

* Number of Degrees : 128
 
### Performance Results
#### Execution Time

* C : Chunk size

   MPHR  |  Hybrid(C : 128) | Hybrid(C : 16)
-------- | -----------------|-------------------
  246.6ms|   484.3ms        |  128.3ms

#### Number of visited Nodes

Device|   MPHR  |  Hybrid(C : 128) | Hybrid(C : 16)
-----|--------- | -----------------|-------------------
CPU  | 0        |   18,641          |  35,814
GPU  |  29,174   |  195,328          |  37,792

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
