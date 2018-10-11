The `Makefile` in the project root is an attempt to automagic things. It is incomplete and doesn't totally work. Instead:

1. Change version. For example, to move to `0.0.5`:

    `sed -i -e "s/__version__ =.*/__version__ = '0.0.5'/" planet/api/__version__.py`

1. Update `CHANGES.txt` to highlight relevant changes. To get a list from the most recent tag, for example 0.0.4:

    `git log --oneline --no-merges 0.0.4..master`

1. Commit updates from previous steps and tag and push

    ```
    git commit -m "release version x.y.z" .
    git tag x.z.z
    git push --follow-tags origin master
    ```
1. Install requirements

    The application dependencies are necessary to build the documentation.
    `pip install -r requirements.txt`

    If you have issues and/or conflicts, consider setting up a clean virtualenv.

1. Set up PYTHONPATH

    You might need to update your PYTHONPATH if you happen to get errors like:
    `ImportError: No module named planet`

    Assuming you are in the project root directory, you can do:
    `export PYTHONPATH=$(pwd):$PYTHONPATH`

1. Build release stuff

    Install pex and sphinx
    `pip install pex sphinx`

    `make pex docs-zip`

1. Create github release and upload binaries from zip: https://help.github.com/articles/creating-releases/

1. Publish to pypi (assumes `.pypirc` configured)

    Upgrade setuptools to the latest version `pip install setuptools --upgrade`

    Your `~/.pypirc` file should look like this:

    ```
    [distutils]
    index-servers =
        pypi
    
    [pypi]
    username: your username
    password: your password
    ```

    `python setup.py sdist bdist_wheel upload -r pypi`

    Check on the released version in pypi.

    https://pypi.python.org/pypi/planet

1. Update github pages:

    ```
    make gh-docs
    git push origin gh-pages
    git checkout master
    ```

    https://planetlabs.github.io/planet-client-python/

1. Hokey Pokey!