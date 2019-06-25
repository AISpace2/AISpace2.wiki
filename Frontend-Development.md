<details>
<summary><strong>Table of Contents</strong></summary>

- [Quick Start](#quick-start)
- [Workflow](#workflow)
- [Technologies](#technologies)
- [Tools](#tools)
- [Scripts](#scripts)
- [Upgrading](#upgrading)
- [Analytics Tracking](#analytics-tracking)
- [Troubleshooting](#troubleshooting)
</details>

# Quick Start
Install [node](https://nodejs.org), `cd` to the `js/` directory and run `npm install`.

# Workflow

You should launch Jupyter Lab with `jupyter lab --watch` to activate the watcher for jupyter lab.

You should also run `npm run update-lab-extension` inside the `js/` directory whenever you changed your frontend code. 

For these changes to take effect, you will need to refresh the page when viewing the notebook. Check your console regularly to make sure no errors are being emitted and preventing compilation.


# Technologies

All our front-end code uses [TypeScript](http://www.typescriptlang.org/), a typed superset of JavaScript. Even though Jupyter widgets are based on [Backbone](http://backbonejs.org), we use [Vue](https://vuejs.org/) for all our visualizations. The reasoning for this is two-fold: first, Vue works better for the highly interactive visualizations we are building, allowing us to compose reusable components and not worry about data synchronization; and secondly, the visualization layer is intended to be agnostic to what lies underneath. [Jupyter Lab](https://github.com/jupyterlab/jupyterlab), which is coming out eventually, doesn't use Backbone, so we chose to not glue our application to it. Another gotcha is that we piggyback off of [Bootstrap](http://getbootstrap.com/) for some styling (which is used by Jupyter Notebook currently), but Bootstrap is not going to be used in Jupyter Lab.

# Tools

We use [Babel](https://babeljs.io/) to allow us to use cutting-edge JavaScript features, [TSLint](https://palantir.github.io/tslint/) to lint our code, [Prettier](https://prettier.io) for code formatting, and [Webpack](https://webpack.js.org/) to tie everything together (see our [[Webpack setup|Webpack]]).

Note that at the time of this writing, Prettier [does _not_ support formatting of `.vue` files](https://github.com/prettier/prettier/issues/2097). Some editor plugins for prettier, such as the one for Atom, do support this indirectly.

# Scripts

You can run the following by going into the `js/` directory and running `npm run <name>`. For example, to generate a production build, run `npm run build:prod`. Of course, these are in addition to the standard npm commands, like `npm install` or `npm update`.

|Name|Description|
|------|-----------|
|`dev` |Runs continuously in development mode, automatically rebuilding whenever your files change. (Only works with Jupyter Notebook)|
|`format`|Formats HTML, CSS, JavaScript and TypeScript code in the front-end. You should run this before committing. This does not format `.vue` files yet.|
|`build:dev`|Builds a development version of the extension, then exits. You should generally use `dev` for development instead.|
|`build:dev-dll`|Builds [[DLLs|Webpack#webpackdlljs]]. You won't need to run this yourself; it is only used during development, and is run before `dev` or `build:dev`.|
|`build:prod`|Builds a production version of the extension, then exits. This is run automatically for you if you follow the [release procedure](https://github.com/aispace2/aispace2/blob/master/RELEASE.md).|
|`update-lab-extension`|Compiles and updates the extension for Jupyter Lab.|

Your development process will generally look like this:
```sh
npm run update-lab-extension # Run this every time when you make some changes in frontend code.
jupyter lab --watch          # Launches Jupyter Lab with watcher.
```

# Upgrading

You can update all frontend dependencies by executing `npm upgrade` in the `js/` directory. However, due to the version ranges specified inside `package.json`, some outdated dependencies might not be upgraded. You can verify this by running `npm outdated` and seeing if there is any output. If so, you can choose to upgrade anyways by running `npm install package_name_here@latest` for each package and confirming everything still works as you expect. This will automatically update `package.json` for you to point to the latest versions.

# Analytics Tracking

We have very basic analytics tracking enabled, powered by Google Analytics. It currently tracks which visualizations people use, and the controls they use for each one. This information will help us understand which tools are useful and where we can improve.

You can substitute your own tracking key by editing `js/src/index.ts`. You may also want to do this for the pages hosted on the `gh-pages` branch. Note that analytics are disabled during development by default.

# Troubleshooting

Sometimes you may find that your changes aren't propagating, even after restarting Jupyter, refreshing the page, clearing the cache and making sure no errors were thrown during compilation. This is probably because Jupyter is picking up the previously installed version of AISpace2, instead of your development version. To reset the list of installed extensions, you can run `jupyter labextension list`, note the app dirs, and edit `build_config.json` in settings folder.

For example, if you get the following output:

```
Known labextensions:
   app dir: /anaconda3/share/jupyter/lab
        @jupyter-widgets/jupyterlab-manager v0.38.1  enabled  OK
        aispace2 v0.6.9  enabled  OK*

   local extensions:
        aispace2: /Path/To/File/AISpace2/js
```

Then you can edit `/anaconda3/share/jupyter/lab/settings/build_config.json`

```json
{
  "local_extensions": {}
}
```

After that, you should uninstall AISpace2 by executing `pip3 uninstall aispace2` (and perhaps `pip uninstall aispace2` in case you accidentally installed it under Python 2), then re-run the installation procedure. Hopefully your changes are picked up then! 