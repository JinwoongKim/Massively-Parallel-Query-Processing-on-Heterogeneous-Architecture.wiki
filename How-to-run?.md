## Quick Guide
Except _-d_ option, options have default value so  

| Option  | Description           | Default| Argument Type|
|---------|-----------------------|--------|--------------|
| -d      | number of data        |        |  1~          |
| -q      | number of query       | 0      |  1~          | 
| -b      | number of CUDA blocks | 128    |  1~          |
| -p      | number of CPU threads | 1      |  1~          |
| -s      | selection ratio(%)    | 0.01   | 0.01, 0.05, 0.25, 1.25, 6.25|
| -l      | scan type             | leaf   | 1:leaf, 2:extend leaf, 3: combined|
| -c      | chunk size            | Number of degrees, normally 128   | |
| -r      | # of repeat for search| 1       |  1~          |
| -e      | evaluation mode       | 0       |  1,2, 3      |
| -u      | clustering type       | Hilbert curve   | h, k |
| -i      | index type            | Hybrid tree   | r, m, h **(Should be passed on lastly)**|


#Note
### -d, D
Number of data to be indexed.

**Can't be skipped**

### -q, Q
Number of query for search

### -b, B
Number of CUDA blocks

### -p, P
Number of CPU threads

However, we use maximum threads for construction such as copy branch to node, etc

### -i, I   
Index type, **(Should be passed on lastly)**

r,R for R-tree

m,M for MPHR-tree

h,H for Hybrid tree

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
Evaluation mode, just for convenient

Run the program with various CUDA block, Chunk Size, and CPU threads without rebuilding the indices

**CUDA Block** : 1, 2, 4, 8, 16, 32, 64, 128

**ChunkSize** : 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 768, 1024

**CPU Threads** : 1,2,4,8,16,32

1 : With various CUDA block and ChunkSize

2 : With various CPU threads and ChunkSize

3 : With various CUDA block, CPU threads, and ChunkSize

#Example# 
./bin/cuda (arguments)
./bin/cuda -d 100m -q 10000 -p 1 : build an index after sorting using Hilbert-Curve and ...