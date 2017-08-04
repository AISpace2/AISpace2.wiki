# Introduction

We'll go over what technologies we use on the front-end, how our build process works, and tools we use to keep our code tidy.

# Technologies

All our front-end code uses [TypeScript](http://www.typescriptlang.org/), a typed superset of JavaScript. Even though Jupyter widgets are based on [Backbone](backbonejs.org), we use [Vue](https://vuejs.org/) as much as possible. The reasoning for this is two-fold: one, Vue works better with the highly interactive visualizations that we are building, and two, the visualization layer is intended to be agnostic to what lies underneath. Jupyter Lab, which is coming out eventually, doesn't use Backbone, so it doesn't make sense to glue our application to that.

# Tools

We use [Babel](https://babeljs.io/) to allow us to use cutting-edge JavaScript features, [TSLint](https://palantir.github.io/tslint/) to lint our code, and [prettier](prettier.io) for code formatting.

# Build Process

```
cd js
npm install
npm run dev # watches and recompiles your code. Lint built in.
npm run format # formats your code
```

# Scripts

You can run the following by going into the `js/` directory and running `npm run <name>`. For example, to generate a production build, run `npm run build:prod`. Of course, these are in addition to the standard npm commands, like `npm install` or `npm update`.

|Name|Description|
|------|-----------|
|`dev` |Runs continuously in development mode, automatically rebuilding whenever your files change.|
|`format`|Formats HTML, CSS, JavaScript and TypeScript code in the front-end. You should run this before committing. This does not format `.vue` files yet.|
|`build:dev`|Builds a development version of the extension, then exits. You should generally use `dev` for development instead.|
|`build:dev-dll`|Builds [[DLLs|Webpack#webpackdlljs]]. You won't need to run this yourself; it is only used during development, and is run before `dev` or `build:dev`.|
|`build:prod`|Builds a production version of the extension, then exits. This is run automatically for you if you follow the [release procedure](https://github.com/aispace2/aispace2/blob/master/RELEASE.md).|