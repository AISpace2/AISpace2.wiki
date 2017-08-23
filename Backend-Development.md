<details>
<summary><strong>Table of Contents</strong></summary>

- [Quick Start](#quick-start)
- [Dev Workflow](#dev-workflow)
- [Structure](#structure)
- [Code Style](#code-style)
- [Deploying](#deploying)
</details>

# Quick Start

Follow the instructions [[here|Quick Start#installation]] to get set up.

# Dev Workflow

Because you installed AISpace2 with the editable option (that's what the `-e` flag you used when installing with `pip` was for), you will not need to reinstall the extension every time you make changes to it. Instead, for your Python changes to take place inside Jupyter, all you have to do is restart the kernel (_Kernel > Reset ..._ within the notebook), or restart Jupyter. After doing so, all the changes you make should take effect. If it doesn't, try restarting Jupyter, refreshing the page, or uninstalling the extension and following the installation procedure again.

# Structure

All the Jupyter-specific backend code is inside `aispace2/`. `aipython/` contains code from [AIPython](http://aipython.org) and should only be modified alongside the authors of the book; the code is intended to work as-is in the terminal (though they are minor exceptions, such as the differences in import statements).

Since the backend of AISpace2 is a [Jupyter widget](http://ipywidgets.readthedocs.io/en/latest/index.html), make sure you read up on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html). These concepts are crucial to understand how messages are passed between the frontend and backend, which enables the interactivity in our visualizations.

# Code Style

We follow [Google's Python Style Guide](https://google.github.io/styleguide/pyguide.html) (see additional docstrings examples [here](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html)). To format Python files, we use [yapf](https://github.com/google/yapf), which you should have if you have followed the installation instructions correctly. You can run yapf by executing
 
```yapf aispace2/**/*.py --recursive --in-place```

in the root directory. You should do this before committing.

# Upgrading

You should test this widget on new versions of Jupyter Notebook as they are released (and we hope that this extension will work with JupyterLab someday).

The main Python dependency is that of `ipywidgets`, which you can upgrade by running `pip3 install ipywidgets --upgrade` in the terminal. The dependency requirements for each user are listed in `setup.py`:

```py
'install_requires': [
        'ipywidgets>=7.0.0',
        'matplotlib>=2.0.0'
],
```

Developer requirements (like yapf) should go into `requirements-dev.txt` instead.

# Deploying

If you want every user to be able to install the latest version of AISpace2, you will need to push a new version to the Python Package Index (PyPI). The instructions to do that are found in the `RELEASE.md` file in the root directory.
