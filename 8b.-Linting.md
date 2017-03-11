It's a smart thing to add linting to catch those _I ran out of coffee_ typo errors and give contributors to your project the rules of how they should be writing their code to be merged into the master branch. Consistency is the key! You are more than welcome to use whatever configuration you would like in your project, and set up the rules for how you want things done. 

I like to market my coding buddy [@Equimper](https://github.com/EQuimper)'s very nice Eslint package that he built so I will be using that. 

```bash
Yellow-Stone:picnic-basket-generator yogibear$ touch .eslintrc .eslintignore
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D eslint-config-equimper
```
_.eslintrc_
```json
{
  "extends": "equimper"
}
```
_.eslintignore_
```plaintext
# Node
node_modules
npm-debug.log
```

For more information visit: [Eslint](http://eslint.org) or [JSHint](http://jshint.com).