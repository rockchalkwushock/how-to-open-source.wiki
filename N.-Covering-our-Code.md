Now lets run our `test:coverage` script and see what we get:
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm run test:coverage
> picnic-basket-generator@0.1.0-beta.0 test:coverage /Users/yogibear/Desktop/picnic-basket-generator
> npm test -- --coverage


> picnic-basket-generator@0.1.0-beta.0 test /Users/yogibear/Desktop/picnic-basket-generator
> cross-env BABEL_ENV=commonjs jest --config=.jestConfig.json "--coverage"

 PASS  __tests__/rcjh.test.js
  ✓ returns: ROCK CHALK JAYHAWK, KU! (3ms)

----------|----------|----------|----------|----------|----------------|
File      |  % Stmts | % Branch |  % Funcs |  % Lines |Uncovered Lines |
----------|----------|----------|----------|----------|----------------|
All files |      100 |      100 |      100 |      100 |                |
 index.js |      100 |      100 |      100 |      100 |                |
 rcjh.js  |      100 |      100 |      100 |      100 |                |
----------|----------|----------|----------|----------|----------------|
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.574s
Ran all test suites.
```
Now that we have a `coverage` directory with our coverage outputs lets setup code coverage with an external party. Their are many out there I feel [`codecov`](https://codecov.io) is the easiest to integrate with personally, but I've used [`coveralls`](https://coveralls.io) as well.
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D codecov
```
Now we will need to setup a script for exporting our coverage out to codecov.
```json
"scripts": {
  "report-coverage": "cat ./coverage/lcov.info | codecov",
}
```
## Running coverage at the right time

Now we need to update our `.travis.yml` as before so the script runs when we want it to. We can report our coverage _after_ we have ran our tests since `test:coverage` is outputting the `coverage` directory. So we place this script in the `after_success` section:

_.travis.yml_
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
after_success:
  - npm run report-coverage
  - npm run semantic-release
```