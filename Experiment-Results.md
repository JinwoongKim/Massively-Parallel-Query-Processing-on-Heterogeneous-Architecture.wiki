##Dec 22nd, 2015

###MPHR Trees

* Number of data : 32m

* Number of dimensions : 3

* DataSet : `/home/jwkim/dataFiles/input/real/NOAA0.bin`

Sorting |Bottom-up Construction
------- | -------------
  2.5s  |   0.07s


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

##APr 20th, 2016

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

After optimizing memcpy, it becomes 21ms. 763c20b95067e3975940fb23c5cd4c0e948d8043

