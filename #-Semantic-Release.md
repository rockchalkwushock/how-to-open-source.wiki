# Semantic-Release your friend in a Open Source Age
This will greatly relieve the burden of repeatedly typing out many commands in the terminal for publishing and keeping up with SemVer on your package.
```bash
Yellow-Stone:picnic-basket-generator yogibear$ semantic-release-cli setup
? Is the GitHub repository private? (y/N) # Enter
? What is your npm registry? (https://registry.npmjs.org/) # Enter
? What is your npm username? theRealSlimYogi
? What is your GitHub username? theRealSlimYogi
? What CI are you using? Travis CI
? Do you want a `.travis.yml` file with semantic-release setup? (Y/n) # Enter
```
Now if you look at your project you will notice some things have been added:
1. There is now a `.travis.yml` file present.
2. The `package.json` has been updated.

_`.travis.yml`_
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
after_success:
  - npm run semantic-release
branches:
  except:
    - /^v\d+\.\d+\.\d+$/
```

_`package.json`_
```json
{
  "name": "picnic-basket-generator",
  // Notice our version has been replaced.
  // This can be changed back or to whatever you choose.
  "version": "0.0.0-development", // I will set this to 0.1.0-alpha.0 later on.
  "description": "Making picnic baskets for the web.",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    // Notice the following script that has been added.
    // Now after Travis CI has finished this script will run publishing the package.
    "semantic-release": "semantic-release pre && npm publish && semantic-release post"
  },
  "repository": {
    "type": "git",
    "url": "https://github.com/theRealSlimYogi/picnic-basket-generator.git"
  },
  "keywords": ["picnic-baskets"],
  "author": "Yogi <yogi_bear1961@gmail.com> (https://www.stealingUrBaskets.com)",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/theRealSlimYogi/picnic-basket-generator/issues"
  },
  "homepage": "https://github.com/theRealSlimYogi/picnic-basket-generator#readme",
  "devDependencies": {
    "semantic-release": "^6.3.2" // Notice the added devDep.
  }
}
```