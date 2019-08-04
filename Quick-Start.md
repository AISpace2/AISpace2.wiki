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

The quickest way to finish the installation is to run the install scripts in `/installScripts/` directory (see the Step 3 in the [user guide](https://aispace2.github.io/AISpace2/install.html#install)) We will also list all the steps out if you want to see what is done in detail:

1. Install the pre-requisites, JupyterLab and `ipywidgets`:

    ```sh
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

    and choosing a notebook from the `/notebooks/` directory should now work! The extension is now installed and ready for development!

# Change the Code

Most Python code that is imported in the notebooks is located in `/aipython/` directory. Whenever you make a change to the Python files in it, you need to restart the kernel to let the change take effect. You can use the button in the toolbar at the top of the interface to restart the kernel. 

Code controlling frontend behavior is located in `/js/` directory. Whenever you make a change to the files in it, you need to recompile them by running:

```sh
npm update-lab-extension
jupyter labextension install
```

in `/js/` directory. After recompiling, you need to refresh the page.

# Debug

**Debugging Jupyter Cell Code:**
debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running:

```sh 
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. Type any of the below commands in the bottom line and push enter to use any of the debugging options.
**Commands:**
n : Will go to the next line
s : Will step into the function currently selected
c : Will Close
<Variable> : Type in the name of the variable and it'll print out what's currently being stored there.

**Debugging the Front-End:**
Required:
* Visual Studio Code

**Steps:**
1. Ensure that VS Code is installed and that you have the debugger icon on the left menu (in the screen shot below it's the bug icon on the left panel)
![](https://code.visualstudio.com/assets/docs/editor/debugging/debugging_hero.png)
2. Push the gear icon next to the drop down (In the above the drop down is set to "Launch", select the gear icon to the right of that).
3. Step 2 should open a file called "launch.json." Paste this into launch.json
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Remote debugging",
            "sourceMaps": true,
            "url": "<URL>",
            "webRoot": "${workspaceFolder}/js",
        }
    ]
  }
```
In the above "<URL" should be set to a specific URL given by Jupyter Notebook. You must have Jupyter Lab running(By typing 'Jupyter lab' in the command line inside the AISpace2 project folder. Then open another terminal or use the VS code terminal and type the command 'Jupyter notebook list' and this will print out something like the following)
```
Currently running servers:
http://localhost:8888/?token=fdfkelfjel233 :: C:\Users\Dylan Yung\Documents\GitHub\AISpace2
```
You need to copy the url (In the above example it's 'http://localhost:8888/?token=fdfkelfjel233') and paste it where "<URL>" is in 'launch.json.' 'Jupyter notebook list' shows all the currently running Jupyter servers and the token is a security parameter to ensure whoever is accessing it is allowed to. So pasting this into launch.json gives VS debugger permission access to Jupyter server.
4. Open the file 'webpack.labExtension.js' you can find this file by using the hot-keys 'ctrl-p' and searching for that file name. Be sure to set 'mode: "development".' At the time of writing this tutorial this is what my webpack.labExtension.js is set too in full. Not all the below settings might be necessary.
```
const path = require("path");
const { VueLoaderPlugin } = require("vue-loader");

const babelLoader = {
  loader: "babel-loader",
  options: {
    cacheDirectory: true
  }
};

const tsLoader = [
  babelLoader,
  {
    loader: "ts-loader",
    options: {
      appendTsSuffixTo: [/\.vue$/],
      silent: true,
      transpileOnly: process.env.NODE_ENV !== "production"
    }
  }
];

module.exports = {
    /**
     * Bundle for the notebook containing the custom widget views and models.
     *
     * This bundle contains the implementation for the custom widget views and custom widget.
     * It must be an AMD module to work with Jupyter.
     */
    mode: "development",
    entry: ["babel-polyfill", "./src/index.ts"],
    output: {
      filename: "labExtension.js",
      path: path.resolve(__dirname),
      libraryTarget: "amd"
    },
    module: {
      rules: [
        {
          test: /\.ts$/,
          include: [path.join(__dirname, "./src")],
          use: tsLoader
        },
        {
          test: /\.js$/,
          include: [path.join(__dirname, "./src")],
          use: [babelLoader]
        },
        {
          test: /\.vue$/,
          include: [path.join(__dirname, "./src")],
          use: [
            {
              loader: "vue-loader",
              options: {
                loaders: {
                  ts: tsLoader
                }
              }
            }
          ]
        },
        {
          test: /\.html$/,
          include: [path.join(__dirname, "./src")],
          use: [
            {
              loader: "html-loader"
            }
          ]
        },
        {
          test: /\.css$/,
          include: [path.join(__dirname, "./src")],
          use: [
            "style-loader",
            { loader: "css-loader", options: { importLoaders: 1 } },
            {
              loader: "postcss-loader",
              options: {
                plugins: loader => [require("autoprefixer")()]
              }
            }
          ]
        },
        {
          test: /\.json$/,
          include: [path.join(__dirname, "./src")],
          loader: "json-loader"
        }
      ]
    },
    resolve: {
      extensions: [".vue", ".ts", ".js"],
      alias: {
        vue$: "vue/dist/vue.esm.js"
      }
    },
    externals: ["@jupyter-widgets/base", "underscore"],
    performance: {
        hints: false
    },
    plugins: [new VueLoaderPlugin()]
};
```
5. Ensure your 'webpack.development.js' has 'devtools: "inline-source-map".' At the time of writing this tutorial mine is set to the following. Like the Webpack.config.js not all these settings might be required.
```
/**
 * Webpack configuration for development.
 *
 * Contains plugins and settings that make development a better experience.
 */

const webpack = require("webpack");
const merge = require("webpack-merge");
const fs = require("fs");
const { execSync } = require("child_process");
const path = require("path");
const argv = require("yargs").argv;

const commonConfig = require("./webpack.common.js");
const DashboardPlugin = require("webpack-dashboard/plugin");
const ForkTsCheckerWebpackPlugin = require("fork-ts-checker-webpack-plugin");

if (!fs.existsSync(path.resolve(__dirname, "vendor", "vendor-manifest.json"))) {
  // This _should_ exist, since we run the command for you when you run `npm run dev`
  console.log(
    "Vendor files not found. Running 'npm run build:dev-dll' for you..."
  );
  execSync("npm run build:dev-dll");
  console.log("Done generating vendor files.");
}

const devConfig = {
  mode: "development",
  devtool: "inline-source-map",
  main: {
    plugins: [
      new webpack.DefinePlugin({
        "process.env.NODE_ENV": JSON.stringify("development")
      }),
      new webpack.DllReferencePlugin({
        context: ".",
        manifest: require("./vendor/vendor-manifest.json")
      }),
      new ForkTsCheckerWebpackPlugin({
        tslint: true,
        async: false,
        silent: true
      })
    ]
  }
};

// Only enable the dashboard plugin if --watch is specified
// The dashboard plugin annoyingly doesn't allow webpack to exit,
// so we only enable it with --watch, which doesn't exit anyways
if (argv.watch) {
  devConfig.main.plugins.push(new DashboardPlugin());
}

module.exports = merge.multiple(commonConfig, devConfig);
```
6. In the dropdown menu in the debugger set it to "Remote debugging" then push the green arrow to the left of it.

Note: For more info on how to debug using VS code debugger check out https://code.visualstudio.com/docs/editor/debugging