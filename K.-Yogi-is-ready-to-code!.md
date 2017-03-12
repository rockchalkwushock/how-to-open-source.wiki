After all that setup & configuration work it's finally time for Yogi to make his React Component. Yogi will be writing his package via the TDD methodology though so let's bring in what we need to get started:

```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D babel-cli babel-jest enzyme eslint jest jest-cli react react-addons-test-utils react-dom react-test-renderer regenerator-runtime
```

Yogi's `devDeps` are looking like this now:
```json
"devDependencies": {
  "babel-cli": "6.23.0",
  "babel-jest": "19.0.0",
  "babel-plugin-syntax-flow": "6.18.0",
  "babel-plugin-transform-flow-strip-types": "6.22.0",
  "babel-preset-es2015": "6.22.0",
  "babel-preset-react": "6.23.0",
  "babel-preset-stage-0": "6.22.0",
  "commitizen": "2.9.6",
  "cross-env": "3.2.3",
  "cz-conventional-changelog": "2.0.0",
  "enzyme": "2.7.1",
  "eslint": "3.17.1",
  "eslint-config-equimper": "1.4.0",
  "eslint-plugin-flowtype": "2.30.3",
  "flow-bin": "0.41.0",
  "flow-typed": "2.0.0",
  "husky": "0.13.2",
  "jest": "19.0.2",
  "jest-cli": "19.0.2",
  "react": "15.4.2",
  "react-addons-test-utils": "15.4.2",
  "react-dom": "15.4.2",
  "react-test-renderer": "15.4.2",
  "regenerator-runtime": "0.10.3",
  "semantic-release": "^6.3.2"
}
```

## Configuring Jest

With `jest` we can setup a config file or pass a `jest` config object in our PJ (I go with a config file, but it's totally up to you which to choose). If you are wanting to know more about `jest` I suggest starting with their docs & examples [here](https://facebook.github.io/jest/):

_.jestConfig.json_
```json
{
  "bail": true,
  "testEnvironment": "node",
  "collectCoverageFrom": [
    "src/*.js"
  ],
  "coverageThreshold": {
    "global": {
      "branches": 100,
      "functions": 100,
      "lines": 100,
      "statements": 100
    }
  }
}
```
In a brief summary what we have told `jest` to do is:

- `bail` on any instance of a failed test.
- `testEnvironment` our declared environment is node.
- `collectCoverageFrom` our `src/` because that is our package's code.
- `coverageThreshold` for our package should be 100% across all levels.

## The Scripts

Yogi will need to update his testing script for jest and we will go ahead and make a few more:
```json
"scripts": {
  "flow": "flow check src __tests__",
  "lint": "eslint src __tests__",
  "pre-commit": "npm run lint && npm run flow && npm run test:coverage",
  "test": "cross-env BABEL_ENV=commonjs jest --config=.jestConfig.json",
  "test:coverage": "npm test -- --coverage",
  "test:watch": "npm test -- --watch"
}
```

### npm run flow && npm run lint

When Yogi wants to _lint_ or _type-check_ he wants to only target his source code and his tests instead of everything in the project directory.

### npm run test

Utilizing `process.env.BABEL_ENV` from the `babel-cli` we can target specific environments in our `.babelrc`. Yogi strictly wants to only test his source code as _commonjs_, since this is what the package will output as and be consumed as by our users. We then pass `jest` our configurations we made in `.jestConfig.json`.

### npm run test:_coverage_|_watch_

A cool little trick I learned in the tutorial by [@kentcdodds](https://github.com/kentcdodds) was the use of `--` with npm scripts. Normally I would have scripts that would say `jest` over and over again because I'm passing different flags, but with this little nugget of knowledge Yogi can now run his `test` script and pass flags to that script.

### npm run pre-commit

All the scripts Yogi just made are for tasks he would want to carry out prior to committing code, so we will pass those as commands in our `pre-commit` script. We will pass the `test:coverage` script as our testing script because we will want to generate code coverage documents for our package.