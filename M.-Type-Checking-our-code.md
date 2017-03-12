This being a named function that just returns a string we can run type-checking with `flow` as follows:
```javascript
/* @flow */
const rcjh = (): string => 'ROCK CHALK JAYHAWK, KU!';

export default rcjh;
```
What we have declared in our code is that the function `rcjh()` should return a `string` as it's value. 

If we were to add a function with parameters we could type-check our arguments as well:
```javascript
/* @flow */
const sum = (a: number, b: number): number => a + b;
sum('one', '2'); // Flow-Error: type not compatible with expected param type: number
```