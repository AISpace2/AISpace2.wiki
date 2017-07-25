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