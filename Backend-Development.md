<details>
<summary><strong>Table of Contents</strong></summary>

- [Structure](#structure)
- [Code Style](#code-style)
- [Deploying](#deploying)
</details>

# Structure

All the Jupyter-specific backend code is inside `./aispace2/`. `./aipython/` contains code from [AIPython](http://aipython.org) and should only be modified alongside the authors of the book; the code is intended to work as-is in the terminal (though they are [minor exceptions](https://aispace2.github.io/AISpace2/tutorial.html#tutorial-faq-relationship-aispace2-aipython)).

Since the backend of AISpace2 is a [Jupyter widget](http://ipywidgets.readthedocs.io/en/latest/index.html), make sure you read up on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html). These concepts are crucial to understand how messages are passed between the frontend and backend, which enables the interactivity in our visualizations.

# Code Style

We follow [Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html) (see additional docstrings examples [here](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)). To format Python files, we use [yapf](https://github.com/google/yapf), which you should have installed if you follow the installation procedure in [[Quick Start]]. You can run yapf by executing
 
```yapf aispace2/**/*.py --recursive --in-place```

in the root directory. You should do this before committing.

Also, since the AISpace2 project is developed by a team consisting of many people, for the sake of readability and maintainability, we encourage lots of explicit comments!

# Upgrading

You should test this widget on new versions of JupyterLab as they are released.

The main Python dependency is that of `ipywidgets`, which you can upgrade by running `pip3 install --upgrade ipywidgets` in the terminal. The dependency requirements for each user are listed in `setup.py`:

```py
'install_requires': [
        'ipywidgets>=7.0.0',
        'matplotlib>=2.0.0'
],
```

Developer requirements (like yapf) should go into `requirements-dev.txt` instead.

# Deploying

If you want every user to be able to install the latest version of AISpace2, you will need to push a new version to the Python Package Index (PyPI). The instructions to do that are found in the `RELEASE.md` file in the root directory.