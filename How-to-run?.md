## Quick Guide


| Option  | Description           | Default| Argument Type|
|---------|-----------------------|--------|--------------|
| -d      | number of data        |        |  1~          |
| -q      | number of query       |        |  1~          | 
| -b      | number of CUDA blocks | 128    |  1~          |
| -p      | number of CPU threads | 1      |  1~          |
| -s      | selection ratio(%)    | 0.01   | 0.01, 0.05, 0.25, 1.25, 6.25|
| -l      | scan type             | leaf   | 1:leaf, 2:extend leaf, 3: combined|
| -c      | chunk size            | Number of degrees, normally 128   | |
| -r      | # of repeat for search|        |For evaluation|
| -e      | evaluation mode       |        |For evaluation |
| -u      | clustering type       | Hilbert curve   | Hilbert curve, k-means and Hilbert curve  |
| -i      | index type            | Hybrid tree   | MPHR, Hybrid tree,**(Should be passed on last)**|


#Note
### -d, D
Number of data to be indexed, Can't be skipped

### -q, Q
Number of query for search

### -b, B
Number of CUDA blocks

### -p, P
Number of CPU threads
However, we use maximum threads for construction such as copy branch to node, etc

### -i, I   
Index type, **(Should be passed on last)**

### -s, S   
Query selectivity

### -u, U
Cluster type

## Only for Hybrid Indexing
### -l, L
Scan type

### -c, C   
Chunk size

## Only for Evaluation
### -r, R   
Number of repeat of search

### -e, E   
evaluation mode
1 : 
2 : 

#Example# 
./bin/cuda (arguments)
./bin/cuda -d 100m -q 10000 -p 1 : build an index after sorting using Hilbert-Curve and ...