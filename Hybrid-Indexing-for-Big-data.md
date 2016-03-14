#Introduction#

1. Motivation

1.1. Big data

1.2. GPU has a limited memory size

1.3. Fully utilize both CPU and the GPU


2. Hybrid Indexing
Traverse internal nodes on CPU. Scanning leaf nodes on the GPU in parallel.

...
chunk size is multiple of # of degrees ( threads)

In evaluations, write down the copy and host-device calling overhread

  1 In my previous work~\cite{KIM2013a}, we have shown that GPU indexing
  2 outperforms the CPU-based indexing in terms of the multi-dimensional range
  3 query search performance. However, in order to take advantage of both CPU and
  4 the GPU, we should consider a hybrid indexing scheme. In fact, each processor
  5 has its own advantages. For instance, CPU has relatively large cache memory and
  6 run time stack whereas GPU has a tiny run time and cache memory. But GPU has a
  7 large number of core and high memory bandwidth in contrast with CPU.
  8
  9 With these properties, I am considering a hybrid indexing scheme which
 10 traverses internal nodes on CPU which has a large cache memory so that we can
 11 go back to parent node without any modification of existing algorithms and then
 12 we can just scan leaf nodes in parallel with hundreds of, thousands of GPU core
 13 when we reach the leaf level.



