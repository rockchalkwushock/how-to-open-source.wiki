## The Test

_rcjh.test.js_
```javascript
import rcjh from '../src/rcjh';

test('returns: ROCK CHALK JAYHAWK, KU!', () => {
  const actual = rcjh();
  const expected = 'ROCK CHALK JAYHAWK, KU!';
  expect(actual).toEqual(expected);
});
```

I realize that `actual` and `expected` are not really needed you could just write this all as one line,
```javascript
import rcjh from '../src/rcjh';

test('returns: ROCK CHALK JAYHAWK, KU!', () => {
  expect(rcjh()).toEqual('ROCK CHALK JAYHAWK, KU!');
});
```
but for the sake of reading in plain English I find this nice.

If you try to run `npm test` our test will fail because their is no code to match the test so let's write that now:

## The Code

_src/rcjh.js_
```javascript
const rcjh = () => 'ROCK CHALK JAYHAWK, KU!';

export default rcjh;
```

_src/index.js_
```javascript
import rcjh from './rcjh';

export { rcjh };
```

## Executing the Tests
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm test
> picnic-basket-generator@0.1.0-beta.0 test /Users/yogibear/Desktop/picnic-basket-generator
> cross-env BABEL_ENV=commonjs jest --config=.jestConfig.json

 PASS  __tests__/rcjh.test.js
  ✓ returns: ROCK CHALK JAYHAWK, KU! (3ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.63s
Ran all test suites.
```
## Updating Travis CI

Now we need to update our `.travis.yml` so it will call our tests. We will want to test our code prior to releasing it so that if testing fails our release is never made and we can troubleshoot what the failure was. We will also set it to only test our _master_ branch as that is the code that will be getting published to `npm`. As we accrue other branches for _features_ or _api updates_ we can add them to this list:

_.travis.yml_
```yaml
language: node_js
cache:
  directories:
    - node_modules
branches:
  only:
    - master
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
  - npm run semantic-release
```

Great! So our code is passing all the tests and let me tell you being a Jayhawk fan this a pretty sweet package 😉 