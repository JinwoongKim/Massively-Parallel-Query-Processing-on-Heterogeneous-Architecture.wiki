1. Motivation

1.1. Big data

1.2. GPU has a limited memory size

1.3. Fully utilize both CPU and the GPU


2. Hybrid Indexing
Traverse internal nodes on CPU. Scanning leaf nodes on the GPU in parallel.

...
chunk size is multiple of # of degrees ( threads)

In evaluations, write down the copy and host-device calling overhread


