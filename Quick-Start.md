<details>
<summary><strong>Table of Contents</strong></summary>

- [Installation](#installation)
- [Development Workflow](#development-workflow)
- [Additional Information](#additional-information)
</details>

# Installation

You will need up-to-date versions of Python 3.3+, [Jupyter](https://jupyter.org), and [Node.js](https://nodejs.org) in order to install this extension for development purposes. Our tested configuration outputs:

```sh
python3 --version # Python 3.6.2
pip3 --version # pip 9.0.1 from ... (python 3.6)
node --version # v8.4.0
jupyter --version # 4.3.0
ipython --version # 7.0.0
```

> If you've installed the non-development version of AISpace2 already (by following the [installation guide](https://aispace2.github.io/AISpace2/install.html)), then you will have everything you need except [Node.js](https://docs.npmjs.com/getting-started/installing-node). However, you will need to _uninstall_ that version of AISpace2 before installing the development version by running
> ```
> jupyter nbextension disable aispace2 --user --py
> jupyter nbextension uninstall aispace2 --user --py
> pip3 uninstall aispace2
> ```

1. Clone the repo:
    ```sh
    git clone https://github.com/aispace2/aispace2
    cd aispace2
    ```
2. Install a development version of the extension:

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

    This installs the extension locally, and links it to Jupyter. You will only need to do this once. If you are using Anaconda, or on certain configurations, you may need to use `pip` instead of `pip3`. In that case, it is crucial that `pip --version` outputs `python 3.x`, not `python 2.x`. On Windows, make sure you run these commands in the Command Prompt as an administrator.

3. Build the frontend of the extension:

    ```sh
    cd js
    npm install
    npm run build:dev
    npm run update-lab-extension
    cd ..
    ```

4. Launch Jupyter: running `jupyter notebook` and choosing a notebook from the `notebooks/` directory should now work! The extension is now installed and ready for development!

5. If you are using Jupiter Lab, also run:
 ```sh
 jupyter labextension install js.
 ```
 and launch Jupiter Lab by running 'jupyter lab'. 

# Development Workflow

1. Launch Jupyter: `jupyter notebook`
2. Launch a watcher that recompiles your changes whenever the frontend changes: `cd js; npm run dev`

During development, you do not need to refresh the page nor reinstall the Jupyter extension as a result of Python changes, but you will need to restart the kernel (_Kernel > Restart (and Clear All)_). For front-end changes to take effect, you will need to wait for Webpack to finish recompiling, then refresh the page.

# Next Steps

Check out the official tutorials on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html) first, then check out our sidebar for more information.