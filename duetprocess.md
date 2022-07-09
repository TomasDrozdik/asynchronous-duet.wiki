# Process results

To compare the A and B benchmarks, first process the raw copied results from the containers.
Each benchmark suite returns results in its own format.
To compare them results need to be unified.

**Requirements**: benchmark suite has to give us this information:
* _wallclock start_ of an inner harness iteration
* _wallclock end_ of an inner harness iteration

For example Renaissance suite does not give this to us directly, but it is fairly easy to calculate that.

This is the help message:
```
(venv)$ duetprocess --help
usage: duetprocess [-h] [-o OUTPUT] [--json | --csv] {parse,overlaps} ...

optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT, --output OUTPUT
                        Output file
  --json                Serialize DataFrame to JSON
  --csv                 Serialize DataFrame to CSV (default)

command:
  {parse,overlaps}
```

As you can see it duet results directory and creates single results CSV file.

## Results schema

| Field                | Description                                    |
| -------------------- | ---------------------------------------------- |
| suite                | suite name                                     |
| benchmark            | benchmark name                                 |
| runid                | run number, might not be in order of execution |
| iteration            | internal harness iteration number              |
| pair                 | type - A or B                                  |
| order                | order - AB/BA                                  |
| iteration_start_ns   | timestamp of iteration start in nanoseconds    |
| iteration_end_ns     | timestamp of iteration end in nanoseconds      |
| *artifact_resuls*    | any artifact value can be parsed and included  |
| *other_suite_result* | any values added by particular suite parser    |



# Interpret results

Then to interpret the unified results format there are Jupyter notebooks in [./notebooks](./notebooks).


# Write new benchmark parser

Parsers are written in [parser_benchmark.py](./duet/parser_benchmark.py) and then need to be registered in  [process.py](./duet/process.py) global variable `BENCHMARK_PARSERS` that maps suite name to parser function.

Suite parser function interface:
```python
def process_renaissance(result_file: ResultFile, logger) -> pd.DataFrame:
```


# Write new artifact parser

Parsers for artifacts are written in [parser_artifact.py](./duet/parse_artifact.py) and then need to be registered in  [process.py](./duet/process.py) global variable `ARTIFACT_PARSERS` that maps artifact key name to parser function. 

Artifact parser function interface:
```python
def parse_lscpu(contents: str) -> str:
```
