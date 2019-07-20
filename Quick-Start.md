<details>
<summary><strong>Table of Contents</strong></summary>

- [Installation](#installation)
- [Change the Code](#change-the-code)
- [Debug](#debug)
</details>

# Installation

You will need [Python 3.3+](https://www.python.org/downloads/), pip3 (which comes with Python 3), and [Node.js](https://nodejs.org/en/download/) 8 in order to install this extension for development purposes. Our tested configuration outputs:

```sh
python3 --version # Python 3.6.8
pip3 --version # pip 19.1.1 from ... (python 3.6)
node --version # v8.9.4
```

We recommend that Node.js version be 8. If your Node.js version is 9 or 10, there might be some unexpected behavior during the installation. In that case you can use Node.js 8 by installing [nvm](https://github.com/nvm-sh/nvm/blob/master/README.md) and running

```sh
nvm install 8
nvm use 8
```

in the same folder as where you will be installing the extension.

Firstly, you need to clone the AISpace2 repository:

```sh
git clone https://github.com/AISpace2/AISpace2
```

The quickest way to finish the installation is to run the install scripts in `./installScripts/` directory (see the Step 3 in the [user guide](https://aispace2.github.io/AISpace2/install.html#install)) We will also list all the steps out if you want to see what is done in detail:

1. Install the pre-requisites, JupyterLab and `ipywidgets`:

    ```sh
    pip3 install jupyterlab==1.0.2
    pip3 install ipywidgets==7.5.0
    If you have Jupyter lab and ipy widgets we require Jupyter Lab 1.0.2 and ipywidgets 7.5.0. You can upgrade using:
    pip3 install --upgrade jupyterlab
    pip3 install --upgrade ipywidgets
    ```

2. Install a development version of the extension:

    ```sh
    cd /PATH/TO/FOLDER/AISpace2
    jupyter labextension install @jupyter-widgets/jupyterlab-manager
    pip3 install -r requirements-dev.txt
    pip3 install -e .
    ```

    This installs the extension locally, and links it to Jupyter. You will only need to do this once. If you are using Anaconda, or on certain configurations, you may need to use `pip` instead of `pip3`. In that case, it is crucial that `pip --version` outputs `from ... (python 3.x)`, not `python 2.x`. On Windows, make sure you run these commands in the Command Prompt as an administrator.

3. Build the frontend of the extension:

    ```sh
    cd js
    npm install
    npm run update-lab-extension
    jupyter labextension install
    cd ..
    ```

4. Launch JupyterLab:

    ```sh
    jupyter lab
    ```

    and choosing a notebook from the `./notebooks/` directory should now work! The extension is now installed and ready for development!

# Change the Code

Most Python code that is imported in the notebooks is located in `./aipython/` directory. Whenever you make a change to the Python files in it, you need to restart the kernel to let the change take effect. You can use the button in the toolbar at the top of the interface to restart the kernel. 

Code controlling frontend behavior is located in `./js/` directory. Whenever you make a change to the files in it, you need to recompile them by running:

```sh
npm update-lab-extension
jupyter labextension install
```

in `./js/` directory. After recompiling, you need to refresh the page.

# Debug

To debug the frontend we suggest printing out what you want to examine (e.g., `console.log()` or `window.alert()`). We currently don't have a way to debug the backend but to debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running:

```sh 
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. To examine line by line use `n`, to step into a function use `s`, and to exit from debugging prompt use `c`.