Welcome to the planet-client-python wiki!

# Development

A virtual environment is strongly recommended; a tool like `virtualenvwrapper` can make this easier.

Once the project repository is cloned and a virtualenv is created, install the required packages using: `pip install -e .[dev]`. This will bring in all required development packages.

A `Makefile` is provided to automate some tasks:
* check - run flake8 and tests
* html-docs - generate docs
* pex - build pex executable

## Install a branch for testing

A handy means of installing a branch or tag is:

`pip install https://github.com/planetlabs/planet-client-python/archive/<branch-or-tag>.zip`

Similarly, this can be done using [pipsi](https://github.com/mitsuhiko/pipsi) like:

`pipsi install https://github.com/planetlabs/planet-client-python/archive/master.zip#egg=planet`

With virtualenvwrapper's [https://virtualenvwrapper.readthedocs.io/en/latest/command_ref.html#mktmpenv](mktmpenv), testing out a new version is as simple as:

`mktmpenv && pip install https://github.com/planetlabs/planet-client-python/archive/master.zip`

When the environment is deactivated, it is destroyed leaving only wheels in your cache.

## Managing Python 2 & 3

To run tests against multiple versions of Python, you can use [tox](http://tox.readthedocs.io/en/latest/).

Install tox in your local dev environment:

`$ pip install tox`

_(optionally: `$ pip install --user tox` to make the tool available outside of this project's virtualenv)_

Run tox:

`$ tox`

This will run tests against multiple Python 2.7 & Python 3+ versions -- if an interpreter for a specific Python version isn't available on your development machine, tox will just skip that version.

# Using in other Projects

To use in another project, adding the `planet` distribution as a requirement will bring in the required packages.
