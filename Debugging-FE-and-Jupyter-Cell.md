# Debugging Jupyter Cell Code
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

# Debugging the Front-End
**Required:**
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