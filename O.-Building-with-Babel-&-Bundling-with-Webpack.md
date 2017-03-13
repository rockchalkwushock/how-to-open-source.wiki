I realize there are several manners of _building_ or _bundling_ code so feel free to use what you are most comfortable with. I will be using `webpack`. If you are looking to learn the in's and out's of `webpack` visit their [docs](https://webpack.js.org).

## Building the Config
This will be a little different than using `webpack` to bundle code that will run an application. First let's install `webpack`:
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D babel-loader webpack
```

_webpack.config.js_
```javascript
const join = require('path').join;

module.exports = {
  entry: join(__dirname, 'src'), // where should webpack start bundling from?
  output: {
    path: join(__dirname, 'dist'), // what should the output directory be?
    library: 'how-to-open-source', // name of the library
    libraryTarget: 'umd' // What manner should the library be output in?
  },
  devtool: 'source-map',
  module: {
    rules: [
      {
        test: /\.js$/,
        use: 'babel-loader',
        exclude: /node_modules/
      }
    ]
  }
};

```

## Build Scripts

```json
"scripts": {
  "build:commonjs": "cross-env BABEL_ENV=commonjs babel src --out-dir lib",
  "build:umd": "webpack --output-filename picnic-basket-generator.js",
  "build:umd.min": "webpack -p --output-filename picnic-basket-generator.min.js",
}
```

We will only be using `webpack` for bundling code that will go to the browser as a `<script>`; however, we still need to build our code as a library the consumer can use. Using `babel` we will transpile our code from ES6 to CommonJS for our users to consume since it is still the standard at the time of this writing. We need to change where our code will be consumed from in our PJ as well:
```json
  "browser": "dist/picnic-basket-generator.js",
  "main": "lib/index.js",
```
Notice we changed `"main"` to point to our newly transpiled CommonJS code in `lib/`. Now whenever a user of our package uses our code it will point to the code in `lib/`:
```javascript
const rcjh = require('picnic-basket-generator').rcjh;
// OR
import { rcjh } from 'picnic-basket-generator';
```
Likewise we have setup a module path for our browser ready code and the files have been conveniently given the name of our package via the `webpack` CLI.

## That's a lot of build scripts...
Yep it sure is so we are going to make use of yet another cool thing I learned in the tutorial `npm-run-all`:
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D npm-run-all
```
Now we can create a sort of _master_ build script:
```json
"build": "npm-run-all --parallel build:*",
```
We can now run **all** our build scripts in parallel via one command!

## Updating Travis CI
We want to keep everything as automated as possible so we will add our build to Travis as well:
```yaml 
language: node_js
cache:
  directories:
    - node_modules
notifications:
  email: false
node_js:
  - '7'
  - '6'
  - '4'
before_script:
  - npm prune
script:
  - npm run test:coverage
  - npm run build
after_success:
  - npm run report-coverage
  - npm run semantic-release
```

## Cleaning directories
You might want to clean out directories prior to building and to do so across all OS's you can make use of a package called `rimraf`.
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D rimraf
```
```json
"prebuild": "rimraf  coverage dist lib package *.tgz",
```
Using the git-hook `prebuild` now before our `build` script is ran these directories will be removed from the project directory.