# PBench

PBench is a toolkit for Presto and Trino performance testing and operations. Originally a replacement for [Benchto](https://github.com/prestodb/benchto), PBench has grown to include:
* **Benchmarking** — run configurable, concurrent query workloads with results capturing and correctness verification
* **Workload replay** — replay recorded production query traffic against a cluster
* **Query forwarding** — monitor a source cluster and forward queries to one or more target clusters in real time
* **Table schema saving** — export table metadata and statistics for reproducing schemas across environments
* **Result comparison** — diff query output directories to detect regressions
* **DDL generation** — generate CREATE/INSERT scripts for benchmark datasets (TPC-DS, TPC-H, etc.)
* **Query JSON analysis** — load query info JSON files into databases for offline analysis

For a detailed explanation of PBench's design and architecture, see [Comprehensive Performance Benchmarking, Monitoring, and Reporting Infrastructure for Presto and Prestissimo](ComprehensivePerformanceBenchmarking.pdf).


* [QuickStart](QuickStart)

* [Installing PBench](Installing-PBench)

* [Configuring PBench](Configuring-PBench)

  * [Parameters](Parameters)

* [Using PBench](Using-PBench)

* [Running PBench](Running-PBench)

  * [Understanding PBench Output](Understanding-PBench-Output)

  * [Comparing Benchmarks](Comparing-Benchmarks)

* [Generating Benchmark Configurations](Generating-Benchmark-Configurations)

* [Development](Development)