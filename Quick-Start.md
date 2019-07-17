<details>
<summary><strong>Table of Contents</strong></summary>

- [Installation](#installation)
- [Change the Code](#change-the-code)
- [Next Steps](#next-steps)
</details>

# Installation

You will need up-to-date versions of Python 3.3+, [Jupyter](https://jupyter.org), and [Node.js](https://nodejs.org) in order to install this extension for development purposes. Our tested configuration outputs:

```sh
python3 --version # Python 3.6.2
pip3 --version # pip 9.0.1 from ... (python 3.6)
node --version # v8.4.0
jupyter --version # 4.3.0
jupyterlab --version # 0.35.0 (This can be installed using "pip install jupyterlab==0.3.50")
ipython --version # 7.0.0
```

> If you've installed the non-development version of AISpace2 already (by following the [installation guide](https://aispace2.github.io/AISpace2/install.html)), then you will have everything you need except [Node.js](https://docs.npmjs.com/getting-started/installing-node). However, you will need to _uninstall_ that version of AISpace2 before installing the development version by running
> ```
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
    jupyter labextension install @jupyter-widgets/jupyterlab-manager
    ```
    Notice: you might need an older version of jupyter-widgets. See instructions [here](https://github.com/jupyter-widgets/ipywidgets/tree/master/packages/jupyterlab-manager).

    The following output should be shown at the end:
    ```
    ✨  Done in xx.xxs.
    ```

    This installs the extension locally, and links it to Jupyter. You will only need to do this once. If you are using Anaconda, or on certain configurations, you may need to use `pip` instead of `pip3`. In that case, it is crucial that `pip --version` outputs `python 3.x`, not `python 2.x`. On Windows, make sure you run these commands in the Command Prompt as an administrator.

3. Build the frontend of the extension:

    ```sh
    cd js
    npm install
    npm run build:dev
    npm run update-lab-extension
    jupyter labextension install
    cd ..
    ```

4. Launch JupyterLab: running `jupyter lab` and choosing a notebook from the `./notebooks/` directory should now work! The extension is now installed and ready for development!

# Change the Code

During development, you do not need to refresh the page nor reinstall the Jupyter extension as a result of Python changes, but you will need to restart the kernel (you can use the button in the toolbar at the top of the interface to restart the kernel). 

For frontend changes to take effect, you will need to wait for Webpack to finish recompiling: running `npm update-lab-extension` and then `jupyter labextension install` in `./js` directory. After recompiling, you need to refresh the page.

# Next Steps

Check out the official tutorials on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html) first, then check out our sidebar for more information.

# Debugging

To debug the front-end we suggest printing out what you want to examine (console.log(<input>) or window.alert(<input>)). We currently don't have a way to debug to back-end but to debug the notebook code (lines of code inside of a Jupyter notebook cell), we suggest ipdb

Install ipdb via: 
"pip install ipdb"

Usage:
import ipdb at the top of the notebook cell then insert "ipdb.set_trace()" before the line you'd like to debug

For executing line by line use "n" and for step into a function use "s" and to exit from debugging prompt use "c".