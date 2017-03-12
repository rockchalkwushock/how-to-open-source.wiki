Now Yogi is ready to begin writing his tests.

## The Test

_sum.test.js_
```javascript
import sum from '../src/sum';

test('adds 1 + 2 to equal 3', () => {
  const actual = sum(1, 2);
  const expected = 3;
  expect(actual).toEqual(expected);
});
```

I realize that `actual` and `expected` are not really needed you could just write this all as one line,
```javascript
test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toEqual(3);
});
```
but for the sake of reading in plain English I find this nice.

I hope you have realized at this point you can't run `npm test` yet because our `sum.js` does not exist.

## The Code

_src/sum.js_
```javascript
const sum = (a, b) => a + b;

export default sum;
```

_src/index.js_
```javascript
import sum from './sum';

export { sum };
```

## Executing the Tests
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm test
> how-to-open-source@0.1.0-beta.0 test /Users/codybrunner/Desktop/how-to-open-source
> cross-env BABEL_ENV=commonjs jest --config=.jestconfig.json

 PASS  __tests__/sum.test.js
  ✓ adds 1 + 2 to equal 3 (5ms)

Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        1.617s
Ran all test suites.
```