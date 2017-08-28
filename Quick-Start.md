<details>
<summary><strong>Table of Contents</strong></summary>

- [Installation](#installation)
- [Development Workflow](#development-workflow)
- [Additional Information](#additional-information)
</details>

# Installation

You will need up-to-date versions of Python 3.3+, [Jupyter](https://jupyter.org), and [node](https://nodejs.org) in order to install this extension for development purposes. Our tested configuration outputs:

```sh
python3 --version # Python 3.6.2
pip3 --version # pip 9.0.1 from ... (python 3.6)
node --version # v8.4.0
jupyter --version # 4.3.0
ipython --version # 7.0.0
```

The easiest way to ensure you have these dependencies is to first install the extension locally on your computer by following the [installation instructions](https://aispace2.github.io/AISpace2/install.html), then [installing node](https://docs.npmjs.com/getting-started/installing-node).

> If you have previously followed our installation guide and installed AISpace2 locally (including if you just did it to install dependencies), you will need to _uninstall_ that version of AISpace2 before installing the development version by running
> ```
> jupyter nbextension disable aispace2 --user --py
> jupyter nbextension uninstall aispace2 --user --py
> pip3 uninstall aispace2
> ```
> If, after running through the development installation instructions below, you find that your changes aren't propagating, it is probably because it is picking up the previously installed version of AISpace2. To reset the list of installed extensions, you can run `jupyter nbextension list`, note the config dirs, and edit `notebook.json` in each one so the `load_extension` object is empty.

After cloning, to install a development version of the extension, run the following in the root directory:
```sh
pip3 install -e .
pip3 install -r requirements-dev.txt
jupyter nbextension install --py --symlink --sys-prefix aispace2
jupyter nbextension enable --py widgetsnbextension
jupyter nbextension enable --py --sys-prefix aispace2
```

The following output should be shown at the end:
```
Enabling notebook extension aispace2/extension...
    - Validating: OK
```

This will install the extension locally, and link it to Jupyter. You will only need to do this once. If you are using Anaconda, or on certain configurations, you may need to use `pip` instead of `pip3`. In that case, it is crucial that `pip --version` outputs `python 3.x`, not `python 2.x`. On Windows, make sure you run these commands in the Command Prompt as an administrator.

All that is left to do is to install all the dependencies for the frontend of the extension.

```sh
cd js
npm install
npm run build:dev
cd ..
```

Launching Jupyter (`jupyter notebook`) and choosing a notebook from the `notebooks/` directory should now work.

# Development Workflow

1. Launch Jupyter: `jupyter notebook`
2. Launch a watcher that recompiles your changes whenever the frontend changes: `cd js; npm run dev`

During development, you do not need to refresh the page nor reinstall the Jupyter extension as a result of Python changes, but you will need to restart the kernel (_Kernel > Restart (and Clear All)_). For front-end changes to take effect, you will need to wait for Webpack to finish recompiling, then refresh the page.

# Additional Information

Check out the tutorials on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html) first, then check out our sidebar for more information.
