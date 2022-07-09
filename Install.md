# Install

Ideally use python3 virtual environment:
```
(venv)$ pip install .
```

This should install scripts `duetbench` and `duetprocess` as well as dependencies for postprocessing in jupyter notebooks.

Verify that the ommands are available:

`duetbench`:
```
(venv) ➜  asynchronous-duet git:(master) ✗ duetbench -h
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

`duetprocess`:
```
(venv) ➜  asynchronous-duet git:(master) ✗ duetprocess -h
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