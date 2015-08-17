Welcome to the planet-client-python wiki!

# Development

A virtual environment is strongly recommended, e.g. `virtualenvwrapper`

Once the project repository is cloned and a virtualenv is created, install the required packages using: `pip install -e .[dev]`. This will bring in all required development packages.

A `Makefile` is provided to automate some tasks:
* check - run flake8 and tests
* html-docs - generate docs
* pex - build pex executable

## Managing Python 2/3

For now, create 2 virtual environments, one for each python version.

# Using in other Projects

To use in another project, adding the `planet` distribution as a requirement will bring in the required packages.
