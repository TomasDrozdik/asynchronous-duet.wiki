# Asynchronous Duet Benchmarking

> This is practical part of a [Master Thesis](https://github.com/TomasDrozdik/asynchronous-duet-thesis) by Tomáš Drozdík on Charles University, field of study Software Systems.

Tool for running Asynchronous Duet Benchmarks.

This repository contains multiple parts that were used to reasearch the topic of Asynchronous Duet Benchmarks for the Mater Thesis.

It consists of:
* python `duet` package ([install guide](https://github.com/TomasDrozdik/asynchronous-duet/wiki/Install)) that provides 2 tools:
    1. [`duetbench`](https://github.com/TomasDrozdik/asynchronous-duet/wiki/duetbench) for running benchmarks in asynchronous duet, synchronous duet and sequential configuration
    2. [`duetprocess`](https://github.com/TomasDrozdik/asynchronous-duet/wiki/duetprocess) for processing results
* [Benchmark docker images](https://github.com/TomasDrozdik/asynchronous-duet/wiki/Benchmark-docker-images) for 3 benchmark suites:
    * [Renaissance suite](https://renaissance.dev/)
    * [DaCapo suite](https://dacapo-bench.org/)
    * [ScalaBench suite](https://www.scalabench.org/)
    * [SPECcpu](https://www.spec.org/cpu2017/): build files are not publicly available so they are not part of this repository
* Jupyter notebooks that analyze data from `duet` tools
* [Helper scripts](https://github.com/TomasDrozdik/asynchronous-duet/wiki/Helper-scripts) to build images, move images, archive the package and initialize environment of fresh EC2 instances and run measurements there


# TL;DR

## Install
```
# Install duet tools
python3 -m venv venv
source venv/bin/activate
pip install .
```

## Build
```
# Build docker images, WARNING: need git LFS
git lfs checkout
# Provide zipped speccpu to ./benchmarks/speccpu/speccpu.zip
./build.sh -d <docker|podman>
# Make sure following docker images exist: ["barrier-agent", "renaissance", "dacapo", "scalabench", "speccpu"]
```

## Run
```
# Run test configs, if result dir exists, command fails
duetbench --verbose --outdir results.test --docker <podman|docker> ./benchmarks/renaissance/test.duet.yml ./benchmarks/dacapo/test.duet.yml ./benchmarks/scalabench/test.duet.yml ./benchmarks/speccpu/test.duet.yml 2>&1 | tee results.test.log

# Run actual runs see [Runs iterations and timeouts](#runs-iterations-and-timeouts)
duetbench --verbose --outdir results --docker <podman|docker> ./benchmarks/renaissance/duet.yml ./benchmarks/dacapo/duet.yml ./benchmarks/scalabench/duet.yml ./benchmarks/speccpu/duet.yml 2>&1 | tee results.log
```

## Process
```
duetprocess <outdir_from_duetbench=results> --output results.csv
```




