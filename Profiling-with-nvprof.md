## Nvprof
Sometimes, you have no idea why the program shows better performance than others even though you wrote that program. Actually, it happens all the time for everyone, and that's why you need to know about [_**nvprof**_](http://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-overview). Nvprof gives you more details about the performance in terms of global memory access patterns, throughput, cache hit/miss, etc.

Basically, Nvprof is the command-line profiling tool which is developed by [Nvidia](www.nvidia.com).

### Useful Options
`--profile-from-start off` option enables you to profile your program from `cudaProfilerStart();` to `cudaProfilerStop();`. That is, you can specify the scope to profile.

### Cautions!!
You don't need to put `-g` option into Makefile but you need to **REMOVE** `-default-stream per-thread` from Makefile and disabled `DumpToFile/DumpFromFile` function to run metric/event collectors.

### Example&log
ferrari01@~/git/ursus ∴ nvprof --profile-from-start off  --metrics achieved_occupancy,dram_read_throughput,dram_read_transactions,gld_efficiency,gld_requested_throughput,gld_throughput,gld_transactions,gld_transaction
s_per_request,sm_efficiency,warp_execution_efficiency --timeout 300 ./bin/cuda -d 100m -q 1000
==10012== NVPROF is profiling process 10012, command: ./bin/cuda -d 100m -q 1000

18:20:33,330 [evaluator.cpp:98:SetDevice] INFO  - 1st GPU(Tesla K20m) is selected

 Evaluator :
 number of data = 100000000
 number of degrees = 128
 number of thread blocks = 128
 number of threads = 128
 number of searches = 1000
 number of cpu cores = 16
 number of CPU threads = 1
 data type = synthetic
 cluster type = hilbert
 scan level = 1
 chunk size = 128
 selectivity = 0.01
 query size = 40m

 DataSet :
 Number of dimensions = 3
 Number of data = 100000000
 DataSet path = /home/jwkim/dataFiles/input/synthetic/synthetic_200m_3d_data.bin
 DataSet type = DATASET_TYPE_BINARY
 Data type = DATA_TYPE_SYNTHETIC
 Cluster type = CLUSTER_TYPE_HILBERT

 DataSet :
 Number of dimensions = 3
 Number of data = 2000
 DataSet path = /home/jwkim/dataFiles/query/synthetic/synthetic_dim_query.3.bin.0.01s
 DataSet type = DATASET_TYPE_BINARY
 Data type = DATA_TYPE_SYNTHETIC
 Cluster type = CLUSTER_TYPE_HILBERT


18:20:34,780 [hybrid.cpp:30:Build] INFO  - Build Hybrid Tree
18:20:34,781 [hybrid.cpp:210:DumpFromFile] INFO  - Load an index file (./index_files/DATA_TYPE_SYNTHETIC_DATASET_TYPE_BINARY_DATA_CLUSTER_TYPE_HILBERT_3DIMS_100M_TREE_TYPE_HYBRID_128_DEGREES32_DEGREES2)
18:20:56,306 [hybrid.cpp:246:DumpFromFile] INFO  - Done, time = 21.524824s
18:20:57,794 [evaluator.cpp:262:PrintMemoryUsageOftheGPU] INFO  -  Used Memory 4117(MB) / GPU Capacity 5032(MB) ( 81.81 % )
18:20:57,795 [hybrid.cpp:382:Search] INFO  - #1) Evaluation
==10012== Warning: Some kernel(s) will be replayed on device 0 in order to collect all events/metrics.
==10012== Execution timeout, stopping the application...
==10012== Profiling application: ./bin/cuda -d 100m -q 1000
==10012== Profiling result:
==10012== Metric result:
Invocations                               Metric Name                        Metric Description         Min         Max         Avg
Device "Tesla K20m (0)"
        Kernel: ursus::tree::global_ParallelScan_Leafnodes(float*, __int64, unsigned int, unsigned int, unsigned int)
         24                        achieved_occupancy                        Achieved Occupancy    0.466961    0.550390    0.508693
         24                      dram_read_throughput             Device Memory Read Throughput  10.673GB/s  33.026GB/s  20.988GB/s
         24                    dram_read_transactions           Device Memory Read Transactions        4440       14993        8792
         24                            gld_efficiency             Global Memory Load Efficiency     123.55%     191.38%     146.83%
         24                  gld_requested_throughput          Requested Global Load Throughput  21.926GB/s  37.144GB/s  28.752GB/s
         24                            gld_throughput                    Global Load Throughput  11.457GB/s  29.752GB/s  19.958GB/s
         24                          gld_transactions                  Global Load Transactions        2905        6506        4418
         24              gld_transactions_per_request      Global Load Transactions Per Request    1.264693    1.546243    1.407666
         24                             sm_efficiency                   Multiprocessor Activity      58.66%      67.44%      63.03%
         24                 warp_execution_efficiency                 Warp Execution Efficiency      96.13%      98.78%      97.41%

