<details>
<summary><strong>Table of Contents</strong></summary>

- [Installation](#installation)
- [Change the Code](#change-the-code)
- [Next Steps](#next-steps)
</details>

# Installation

You will need up-to-date versions of Python 3.3+, [Jupyter](https://jupyter.org), and [Node.js](https://nodejs.org) in order to install this extension for development purposes. Our tested configuration outputs:

```sh
python3 --version # Python 3.6.8
pip3 --version # pip 19.1.1 from ... (python 3.6)
node --version # v8.9.4
jupyter --version # 4.5.0
jupyter lab --version # 1.0.2
ipython --version # 7.6.1
```

1. Clone the repo:
    ```sh
    git clone https://github.com/AISpace2/AISpace2
    cd AISpace
    ```
2. Install a development version of the extension:

    ```sh
    pip3 install -e .
    pip3 install -r requirements-dev.txt
    jupyter labextension install @jupyter-widgets/jupyterlab-manager
    ```

    This installs the extension locally, and links it to Jupyter. You will only need to do this once. If you are using Anaconda, or on certain configurations, you may need to use `pip` instead of `pip3`. In that case, it is crucial that `pip --version` outputs `python 3.x`, not `python 2.x`. On Windows, make sure you run these commands in the Command Prompt as an administrator.

3. Build the frontend of the extension:

    ```sh
    cd js
    npm install
    npm run update-lab-extension
    jupyter labextension install
    cd ..
    ```

4. Launch JupyterLab: running `jupyter lab` and choosing a notebook from the `./notebooks/` directory should now work! The extension is now installed and ready for development!

# Change the Code

Most Python code that is imported in the notebooks is located in `./aipython/` directory. Whenever you make a change to the Python files in it, you need to restart the kernel to let the change take effect. You can use the button in the toolbar at the top of the interface to restart the kernel. 

Code controlling frontend behavior is located in `./js/` directory. Whenever you make a change to the files in it, you need to recompile them by running:

```
npm update-lab-extension
jupyter labextension install
```

in `./js/` directory. After recompiling, you need to refresh the page.

# Next Steps

Check out the official tutorials on [custom widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Custom.html) and [low level widgets](http://ipywidgets.readthedocs.io/en/latest/examples/Widget%20Low%20Level.html) first, then check out our sidebar for more information.

# Debugging

To debug the frontend we suggest printing out what you want to examine (e.g., `console.log()` or `window.alert()`). We currently don't have a way to debug the backend but to debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running:

```
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. To examine line by line use `n`, to step into a function use `s`, and to exit from debugging prompt use `c`.