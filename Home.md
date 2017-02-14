Welcome to the planet-client-python wiki!

# Development

A virtual environment is strongly recommended, e.g. `virtualenvwrapper`

Once the project repository is cloned and a virtualenv is created, install the required packages using: `pip install -e .[dev]`. This will bring in all required development packages.

A `Makefile` is provided to automate some tasks:
* check - run flake8 and tests
* html-docs - generate docs
* pex - build pex executable

## Install a branch for testing

A handy means of installing a branch is:

`pip install https://github.com/planetlabs/planet-client-python/archive/v1.zip`

Similarly, this can be done using [pipsi](https://github.com/mitsuhiko/pipsi) like:

`pipsi install https://github.com/planetlabs/planet-client-python/archive/v1.zip#egg=planet`

With virtualenvwrapper's [https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html#mktmpenv](mktmpenv), testing out a new version is as simple as:

`mktmpenv && pip install https://github.com/planetlabs/planet-client-python/archive/v1.zip`

When the environment is deactivated, it is destroyed leaving only wheels in your cache.

## Managing Python 2/3

For now, create 2 virtual environments, one for each python version.

# Using in other Projects

To use in another project, adding the `planet` distribution as a requirement will bring in the required packages.
