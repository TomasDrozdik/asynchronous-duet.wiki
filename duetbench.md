# `duetbench` config

For each `duetbench` run you need a config file that describes what to run, how and how many times to run it.
This config file is uniquely tied to docker images it is build for e.g. `renaissance` image above uses `/duet` workdir and config file has to reflect that.

Example: [renaissance duet YAML config](./benchmarks/renaissance/duet.yml)

``` yml
duetbench:
  suite: renaissance                # name of the benchmark suite - used for parsing results
  verbose: true                     # debug logging
  seed: 42                          # fix random seed, otherwise default python seed
  docker_command: podman            # command to invoke docker in shell, default is docker

  remove_containers: true           # remove containers after finish

  duet_repetitions: 2               # number of asynchronous duet repetitions, default 0
  sequential_repetitions: 2         # sequential repetitions, default 0

  schedule: randomized_interleaving_trials # what schedule to use on benchmarks

  artifacts:                        # artifacts to gather before the run on the host by `duetbench` process
    uname: uname -a                 # `uname` artifact, run `uname -a > {results_dir}/artifacts/uname`
    lscpu: lscpu                    # similar, results placed to `{results_dir}/artifacts/lscpu`


  duets:                            # list of duets to run, these must be top level YAML elements,
    - chi-square                    # invalid names: `artifacts`, `duetbench`

chi-square:
  image: renaissance                   # docker image to run for a duet run, must exist on the system

  timeout: 300                         # timeout of a run in seconds, if benchmark runs for longer than
                                       # given amount of seconds it will stop the process with the TERM signal,
                                       # some results might be available by then so the harness tries to copy results

  results:                             # list of result files to copy from the container after each run
    - /duet/results                    # has to be an absolute path in the context of a Docker image it runs in,
                                       # for renaissance image it is workdir `/duet/`

  A:                                   # A run
    run: echo RunningA > /duet/results # command to run the benchmark harness in the container

  B:                                   # B run, optional, if not present does A/A run
    run: echo RunningB > /duet/results
```


## Inheritance and Overriding

Since these configs can get pretty repetetive, e.g. `a-benchmark` might share image or results with `b-benchmark` especially if both are in the same suite configs support inheritance.

It means that you can specify elements such as `results`, `image` in the `duetbench` top level object and other benchmarks will inerit them.

Of course sometimes it might be useful to override just one benchmark in particular then you can specify a field in bottom level as well e.g. `a-benchmark` top level field and thus override the top level setting from `duetbench`. 


## Run base commands

Run commands tend to share most parts, thus it also makes sense to apply DRY principle and use `run_base` command on the top level (with inheritance and override property mentioned above) that is the base for run commands, actual run command would be `f{run_base} {run}`.

```
duetbench:
  ...
  image: dacapo
  run_base: java -jar dacapo-9.12-d3s.jar --iterations 50 --no-validation -o /duet/results.csv

  duets:
    - avrora

avrora:
  A:
    run: avrora
```


## Synchronized duet runs

Synchronized runs require barrier file name that is created before the measurement.
Therefore there is a special field `syncduet_run_base` similar to `run_base` but this one will be picked by synchronized runs only.
It has a `$$` placeholder that is replaced by the name of the barrier in `duetbench`.

```
syncduet_run_base: java -agentpath:/barrier/java-ubench-agent/out/agent/libubench-agent.so -jar dacapo-9.12-d3s.jar --iteration-barrier $$ --
iterations 50 --no-validation -o /duet/results.csv
```

This is tightly coupled to synchronous duet implementation, libubench-agent.so and modified harnesses in particular, but this option was only made available for comparison with other methods.


# Run a benchmark

```
(venv)$ duetbench --help
usage: duetbench [-h] [-o OUTDIR] [-f] [-d DOCKER] [-v] [--filter FILTER [FILTER ...]] configs [configs ...]

positional arguments:
  configs               YAML config files for the duet benchmark

optional arguments:
  -h, --help            show this help message and exit
  -o OUTDIR, --outdir OUTDIR
                        Output directory
  -f, --force           Overwrite output directory if present
  -d DOCKER, --docker DOCKER
                        Docker command to use - docker/podman
  -v, --verbose         Use DEBUG log level
  --filter FILTER [FILTER ...]
                        Only run benchmarks matching these filters
```

Once you have the tools installed, config read, and docker image built it is as simple as `duetbench <config>` for example:
```
(venv)$ duetbench ./benchmarks/renaissance/duet.yml
```

Logging should give you an idea of what is going on, it also logs all the outputs from the benchmarks themselves so you can examine that as well.

Results themselves have fixed naming schema `<suite_name>.<benchmark_name>.<runid>.<duet_order>.<run_type>.<results_file_from_config>`.
```
(venv)$ ls -lRh results.renaissance.test
results.renaissance.test:
total 36K
drwxrwxrwx 1 root root 4.0K May 15 18:49 artifacts
-rwxrwxrwx 1 root root 7.7K May 15 18:49 renaissance.chi-square.0.duet.AB.A.results.json
-rwxrwxrwx 1 root root 7.8K May 15 18:49 renaissance.chi-square.0.duet.AB.B.results.json
-rwxrwxrwx 1 root root 7.7K May 15 18:50 renaissance.chi-square.1.duet.BA.A.results.json
-rwxrwxrwx 1 root root 7.7K May 15 18:50 renaissance.chi-square.1.duet.BA.B.results.json

results.renaissance.test/artifacts:
total 9.5K
-rwxrwxrwx 1 root root   33 May 15 18:49 date
-rwxrwxrwx 1 root root    7 May 15 18:49 hostname
-rwxrwxrwx 1 root root 2.6K May 15 18:49 lscpu
-rwxrwxrwx 1 root root 1.5K May 15 18:49 meminfo
-rwxrwxrwx 1 root root   93 May 15 18:49 uname
```

This fixed naming schema is utilized later in processing by `duetprocess`.


# How `duetbench` does it?

In order to write correct run configs it is worth understanding roughly what `duetbench.py` does.
That can be done illustrated with a bash script:

```bash
# Start containers, in interactive and detatched mode at the same time running bash - that keeps them running until we exec
docker run --name containerA -it -d <image_a> bash
docker run --name containerB -it -d <image_b> bash

for repetition in <repetitions> ; do
    # Launch benchmarks in parallel in specified order (random, swap, in_order) and wait
    docker exec containerA bash -c "<run-command-for-A>" &
    docker exec containerB bash -c "<run-command-for-B>" &
    wait

    # Copy each result file
    docker cp containerA:<result_path> local_host_output_path
    docker cp containerB:<result_path> local_host_output_path
done

docker stop containerA
docker stop containerB

if <remove_containers> ; then
    docker rm containerA
    docker rm containerB
fi
```
