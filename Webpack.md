# Introduction

[webpack](https://webpack.js.org/) is a module bundler that compiles our TypeScript files, resolves imports to CSS stylesheets, and down-compiles our JavaScript code into a single file that Jupyter can use to load our widget. If you're not familiar with webpack, it can be a bit daunting to understand what's going on, but the good news is that most of the time, it works seamlessly for you behind-the-scenes. On this page, we'll go into more detail of what our webpack configuration provides, and explain some of the features we've added to make the development experience better.

# Overview

- [`webpack.config.js`](js/webpack.config.js) is the starting point that is automatically read when you run webpack. Ours only delegates to either the development or production configurations.
- [`webpack.common.js`](js/webpack.common.js) contains common configuration settings used by the development and production configurations
- [`webpack.development.js`](js/webpack.development.js) contains development-specific configuration settings. These settings are geared to making the development experience better
- [`webpack.production.js`](js/webpack.production.js) contains production-specific configuration settings. This will make sure the extension we ship to users is as small and fast as possible
- [`webpack.dll.js`](js/webpack.dll.js) is used to generate DLLs for development. You will rarely need to fiddle with this file.

## Crash Course

While this is not a webpack tutorial, let's quickly go over a few webpack things to get on the same page. webpack expects an exported object with certain keys:

```js
{
  entry: "index.js" // The file webpack will start at in order to resolve all dependencies
  output: {
    // The file that is generated that contains everything
    filename: "index.js",
    path: path.resolve(__dirname, "..", "aispace2", "static")
  },
  module: {
    rules: [{
        test: /\.ts$/, // Regex indicating when to apply this loader
        use: [{
            loader: "ts-loader", // Name of the loader (npm package) to process files of this type
            options: {} // Any loader-specific options
          },
          {
            // Other loaders
          }
        }
      ]
    },
    resolve: {
      extensions: [".vue", ".ts", ".js"], // If we import a file without an extension, it will add these and try it
    },
    externals: ["jupyter-js-widgets", "underscore"] // Modules webpack will not bundle into our output; expected to exist as globals
  }
}
```

> Our webpack configuration (and entire project) was originally derived from [jupyter-widget-cookiecutter](https://github.com/jupyter-widgets/widget-cookiecutter), though it has substantially diverged since then. 

## [`webpack.common.js`](js/webpack.common.js)

Our webpack configuration actually outputs three files:
1. `extension.js`, under `module.exports.notebookExtension`, provides generic glue code that lets Jupyter load our extension properly. Specifically, it sets up `require` so that it can find our module `aispace2` (this is the module that is requested by the `_view_module` and `_model_module` properties when setting up a new widget).
2. `index.js`, under `module.exports.main`, contains all the code for our extension. If you want to change some webpack settings, chances are you'll be working here.
3. `embed.js`, under `module.exports.embeddable`, generates a small file that allows our widget to be loaded when rendered by a static notebook viewer. It is currently unused, since our module can't be embedded (it depends on a Python backend).

The common functionality of all our webpack configurations (with the exception of `webpack.dll.js`) is to understand how to load various file types (e.g. through `require()` or `import`). For example, loaders are set up to process TypeScript files and run them through Babel, so we can use all the latest TypeScript/JavaScript features in any ES5-compliant browser.

## [`webpack.development.js`](js/webpack.development.js)

Our development configuration contains a few niceties for developers:

1. We use [webpack-dashboard](https://github.com/FormidableLabs/webpack-dashboard) to display webpack's output, which provides an overhead view of build progress and status.
2. We run TypeScript in transpile-only mode, which means TypeScript doesn't type check. This greatly improves compilation times. Of course, the point of TypeScript _is_ type checking, so instead we [`fork-ts-checker-webpack-plugin`](https://github.com/zinserjan/ts-checker-webpack-plugin), which runs the type checker on a separate thread. That way, we get the benefits of type checking and fast compilation.
3. We split library files into a separate file that doesn't need to be re-compiled when changes to our widget are made. For information, see our dll configuration: 

## [`webpack.production.js`](js/webpack.production.js)

Our production configuration aims to make our final extension that gets shipped to users as small and fast as possible. Two main things to call out: the Uglify plugin minimizes our code and removes dead code, and we define the environment variable `NODE_ENV=production`, which turns on production settings for external libraries.

## [`webpack.dll.js`](js/webpack.dll.js)

We generate [DLLs](https://webpack.js.org/plugins/dll-plugin/) for development purposes. Briefly, this takes library modules that rarely change, and compiles them into a separate file. Then whenever we update our application code, we don't need to regenerate the library modules, resulting in faster build times. Note that we only enable DLLs during development, and that they have no effect during production. Also worth noting is that libraries do not _have_ to be separated into DLLs; it is only a performance optimization, and failing to do so only means they get bundled into `index.js`, slowing down build times a bit. In other words, all imports will continue working whether or not they are in DLLs or not.

Any library imported into [`vendor.js`](js/vendor/vendor.js) will be separated into a single DLL by running `webpack --config webpack.dll.js` (aliased under `npm run build:dev-dll`). This will generate `js/vendor/vendor-manifest.json`, which is later used by webpack to map imports into the vendor file, and `aispace2/static/vendor_lib.js`, which contains all our packaged code. These generated files do not (and should not) be committed into the repository.

The downside to using DLLs is that they must be regenerated every time libraries are added to `vendor.js` or updated. Because this is confusing, we have decided to always generate DLLs any time npm development commands are run. This means initial builds aren't much faster than not using DLLs, but subsequent builds still enjoy substantial speedups.