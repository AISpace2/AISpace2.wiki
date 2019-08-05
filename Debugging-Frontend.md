<details>
<summary><strong>Table of Contents</strong></summary>

- [Debugging Jupyter Cell Code](#debugging-jupyter-cell-code)
- [Debugging TypeScript and Vue](#debugging-typescript-and-vue)
</details>

# Debugging Jupyter Cell Code
To debug the code inside notebook, we suggest using [`ipdb`](https://github.com/gotcha/ipdb). You can install it by running the following command in the command line:

```sh 
pip install ipdb
```

To use it, execute `import ipdb` at the top of the notebook cell, then insert `ipdb.set_trace()` before the line you'd like to debug. A new line will appear that says `ipdb>` and you can type the following commands below to debug.  
**Commands:**  
n : Go to the next line  
s : Step into the function currently selected  
c : Exit ipdb debugger  

To debug a variable simply type in the name of the variable and it'll print out what's currently being stored.

Here's an example of running the debugger:
![](http://www.blog.pythonlibrary.org/wp-content/uploads/2018/10/ipython_debugger.png)

# Debugging Typescript and Vue
**Required:**
* Visual Studio Code
* VS code Chrome Debugger
* Google Chrome

**Steps:**
1. Open VS Code and ensure you have the debugger icon on the left menu (in the screen shot below it's the highlighted icon on the left panel that's shaped like a crossed out bug). You may also need VS Code Chrome debugger which you can install by going to "extensions" and search "VS Code Chrome debugger".
![](https://code.visualstudio.com/assets/docs/editor/debugging/debugging_hero.png)

2. Push the gear icon next to the drop down (In the above image the drop down is set to "Launch", select the gear icon to the right).

3. Run Jupyter Lab(Commands to run should be under "Quick Start" in this GitHub Wiki). Step 2 should open a file called "launch.json." Paste the following into launch.json
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "chrome",
            "request": "launch",
            "name": "Remote debugging",
            "sourceMaps": true,
            "url": "Sample URL",
            "webRoot": "${workspaceFolder}/js",
        }
    ]
  }
```
**Notes:** 
* 'webRoot' should be set to where the 'package.json' file is, which is 'js' folder.  
* "Sample URL" in the above code should be set to a specific URL given by Jupyter. You must have Jupyter running, then open another terminal or use the VS code terminal and type the command 'Jupyter notebook list' and this will print out something like the following.
```
Currently running servers:
http://localhost:8888/?token=fdfkelfjel233 :: C:\Users\Dylan Yung\Documents\GitHub\AISpace2
```
You need to copy the url (In the above example it's 'http://localhost:8888/?token=fdfkelfjel233') and paste it where "Sample URL" is in 'launch.json.'  
_'Jupyter notebook list' shows all the currently running Jupyter servers and the token is a security parameter to ensure whoever is accessing it is allowed to. Pasting that link into launch.json gives VS debugger permission access to Jupyter server._

4. Open the file 'webpack.labExtension.js' you can find this file by using the VS code hot-keys 'ctrl-p' for Windows or 'command-p' for Mac and searching for that file name. Be sure to set 'mode: "development".' At the time of writing this tutorial this is what my webpack.labExtension.js is set too. Not all the below settings are necessary.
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

5. Ensure your 'webpack.development.js' has 'devtools: "inline-source-map".' At the time of writing this tutorial my 'webpack.development.js' is set to the following. Not all these settings are required.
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

6. In the dropdown menu in the debugger set it to "Remote debugging" then push the green arrow to the left of it and Google chrome should open the currently running Jupyter server.

**For more info on how to debug using VS code debugger:**  
https://code.visualstudio.com/docs/editor/debugging