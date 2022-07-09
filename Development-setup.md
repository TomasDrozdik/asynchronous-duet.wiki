# Development setup

For development you may install all the dependencies directly to your virtual environment.

This installs python code formatters `black` and `flake8` to which CI enforces compliance.
To enable automatic checks localy it also installs `pre-commit` and that enforces, checks, and auto repairs multiple formatting issues described in [`.pre-commit-config.yaml`](./.pre-commit-config.yaml)

```
(venv)$ pip install -r requirements.txt
(venv)$ pre-commit install # install git hooks
(venv)$ pre-commit # run all autoformatters
(venv)$ python -m duet.duetbench
```

Or you can install the package via pip in editable mode, i.e. binaries would reflect changes made to files. And run from your `$PATH`.
```
(venv)$ pip install -e .
```

# Tests

```
(venv)$ pytest
```

# CI pipeline

GitHub actions provide a CI pipeline that builds, installs and test the duet package