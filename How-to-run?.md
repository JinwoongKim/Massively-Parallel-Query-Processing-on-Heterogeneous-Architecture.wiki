## Argument List


| Option  | Description     | Default| Argument Type|Note|
|---------|-----------------|--------|-----|------|
| -d      | number of data  ||1~|number of data to be indexed|
| -q      | number of query ||1~| number of query to be passed on the GPU|
| -b      | number of CUDA blocks |   128   |1~||
| -p      | number of CPU threads |   1   |1~|However, we use maximum threads for construction such as copy branch to node, etc|
| -i      | index type |   hybrid tree   | MPHR, Hybrid tree|**(Should be passed on last)**|
| -s      | selection ratio(%) |    0.01 (%)   | 0.01, 0.05, 0.25, 1.25, 6.25 (%)||
| -l      | scan type|   leaf   | 1:leaf, 2:extend leaf, 3: combined| This is only for Hybrid Indexing|
| -c      | chunk size |   Number of degrees, normally 128   | |This is only for Hybrid Indexing|
| -r      | number of repeat of search | For evaluation    |
| -e      | evaluation mode | For evaluation |
| -u      | cluster type|   Hilbert curve   | Hilbert curve, k-means and Hilbert curve  | |

#Example# 
./bin/cuda (arguments)
./bin/cuda -d 100m -q 10000 -p 1 : build an index after sorting using Hilbert-Curve and ...