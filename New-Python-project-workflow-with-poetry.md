- [New Python project workflow with poetry](#new-python-project-workflow-with-poetry)
  - [Initialization](#initialization)
    - [Initialize the project](#initialize-the-project)
    - [Initialize git](#initialize-git)
    - [Create a virtual environment](#create-a-virtual-environment)
    - [Activate your project environment](#activate-your-project-environment)
  - [Install your package in editable mode](#install-your-package-in-editable-mode)
    - [Check that your package is available](#check-that-your-package-is-available)
    - [Add a dependency](#add-a-dependency)
  - [Testing](#testing)
    - [(Force) pytest update](#force-pytest-update)
    - [Configure pytest](#configure-pytest)
    - [Declare tests](#declare-tests)
      - [(Simple) example](#simple-example)
      - [Define a new functionality](#define-a-new-functionality)
      - [Write the corresponding test set in a `test_XXX.py` file](#write-the-corresponding-test-set-in-a-test_xxxpy-file)
      - [Run the test suite](#run-the-test-suite)
    - [COMMIT](#commit)
  - [Documentation](#documentation)
    - [Add documentation dependencies as extras](#add-documentation-dependencies-as-extras)
    - [Install extras documentation dependencies](#install-extras-documentation-dependencies)
    - [Build the documentation](#build-the-documentation)
    - [Configure the documentation](#configure-the-documentation)
      - [COMMIT](#commit-1)
  - [Package](#package)

1. structure a python project
2. commit often
3. declare/run tests
4. build documentation
5. package project

## Initialization

### Initialize the project

- ?what is project/(sub)package/module

```bash
cd PATH
poetry new my-project --src --name my-package
cd my-project
code .
# tree
```

### Initialize version control with git

```bash
git init
git status
git add -A
git status
git commit -m "poetry: create new project"
git status
```

### Create a virtual environment

```bash
poetry config virtualenvs.in-project true --local
code poetry.toml
git status
git add poetry.toml
git commit -m "poetry: configure local virtual environment"
```

### Activate your project environment

```bash
poetry shell
# exit
```

## Install your package in editable mode

```bash
code pyproject.toml
poetry install
code poetry.lock
git add ...
git commit -m "poetry: install package in editable mode"
```

### Check that your package is available

```bash
poetry run python
```

```python
>>> import my_package
>>> my_package.__version__
>>> exit()  # or quit()
```

See also `.venv/lib/pythonXXX/site-packages/my_package/RECORD`.

### Add a dependency

```bash
code pyproject.toml
poetry add numpy
```

Any trouble? (:

## Testing

```bash
poetry add pytest --group dev
poetry install --only dev
poetry run pytest
```

### Configure pytest

Configuration from [`pyproject.toml` requires `pytest>=6.0`](https://docs.pytest.org/en/6.2.x/customize.html?highlight=pyproject#pyproject-toml)

```bash
# pyproject.toml
[tool.poetry.group.dev.dependencies]
pytest = "^6.0"

[tool.pytest.ini_options]
minversion = "6.0"
addopts = "-ra -q -vv"
testpaths = ["tests"]
```

```bash
poetry update
poetry run pytest
```

### Declare tests

#### (Simple) example

```bash
code tests/test_my_package.py
```

#### Define a new functionality

```bash
code src/my_package/operations.py  # and save the file
```

```python
# src/my_package/operations.py
def addition(x, y):
    return x + y
# and save the file
```

#### Write the corresponding test set in a `test_XXX.py` file

```bash
code tests/test_addition.py  # and save the file
```

```python
from my_package.operations import addition
def test_addition():
    assert addition(1, 2) == 3
# and save the file
```

#### Run the test suite

```bash
poetry run pytest
```

### COMMIT

IF TESTS PASS

```bash
git status
git add ...
git commit -m "tests: new feature addition"
```

## Documentation

### Create an optional documentation group of dependencies

```bash
poetry add sphinx --group docs
code pyproject.toml
```

```bash
# pyproject.toml
[tool.poetry.group.docs.dependencies]
Sphinx = { version = "^4.0.3" }
```

Add an optional section and flag above the previous section

```bash
# pyproject.toml
[tool.poetry.group.docs]
optional = true

[tool.poetry.group.docs.dependencies]
Sphinx = { version = "^4.0.3" }
```

### Install optional documentation dependencies

```bash
# poetry update
poetry install --with docs
# poetry install --only docs
poetry run sphinx-quickstart docs
```

### Build the documentation

```bash
poetry run sphinx-build -b html docs docs/_build/html
# or equivalently
# cd docs
# poetry run make html

open docs/_build/html/index.html
```

### Configure the documentation

In `docs/conf.py`, uncomment and replace with the following

```bash
code docs/conf.py
```

```python
import os
import sys
sys.path.insert(0, os.path.abspath("../src"))
```

#### COMMIT

IF TESTS PASS

```bash
poetry run pytest
```

```bash
git status
git add docs
git commit -m "docs: initialize documentation with sphinx"
```

## Package

```bash
poetry build
```
