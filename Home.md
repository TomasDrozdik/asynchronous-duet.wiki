# Asynchronous Duet Benchmarking

> This is practical part of a [Master Thesis](https://github.com/TomasDrozdik/asynchronous-duet-thesis) by Tomáš Drozdík on Charles University, field of study Software Systems.

Tool for running Asynchronous Duet Benchmarks.

This repository contains multiple parts that were used to reasearch the topic of Asynchronous Duet Benchmarks for the Mater Thesis.

It consists of:
* python `duet` package that provides 2 tools:
    1. `duetbench` for running benchmarks in asynchronous duet, synchronous duet and sequential configuration
    2. `duetprocess` for processing results
* docker build files for 3 benchmark suites:
    * [Renaissance suite](https://renaissance.dev/)
    * [DaCapo suite](https://dacapo-bench.org/)
    * [ScalaBench suite](https://www.scalabench.org/)
    * [SPECcpu](https://www.spec.org/cpu2017/): build files are not publicly available so they are not part of this repository
* Jupyter notebooks that analyze data from `duet` tools



