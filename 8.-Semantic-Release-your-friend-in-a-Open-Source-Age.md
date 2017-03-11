Yogi is itching to get started, but we still need to handle something first and that is automating our publishing process with `semantic-release`. If you choose to forgo using this awesome tool here is a quick run down of what you will be doing in your CLI as frequently as you push code:

```bash
### Add feature, Patch bug, etc.
### Bump PJ version according to SemVer
git add -A
git status ### check files committing are right
### pre-commit checks: type-check, lint, test
git commit -m "new feature/fixed bug." ### a meaningful commit message
### CI builds dist/ or maybe you do if not using CI
git tag 1.1.0
git push
git push --tags
npm publish
npm run info # check updated package.
```

I don't know about you but that is a lot to remember and my memory is garbage! So let's use what the community provided to us with `semantic-release`:

First you will want to install `semantic-release` globally:
```bash
Yellow-Stone:~ yogibear$ npm install -g semantic-release-cli
```

Then from your project's root directory:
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
  "version": "0.0.0-development",
  "description": "Making picnic baskets for the web.",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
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
    "semantic-release": "^6.3.2"
  }
}
```
So a few things changed in our PJ:
- `"version": "0.0.0-development",`
- `"scripts": { "semantic-release": "semantic-release pre && npm publish && semantic-release post" }`
- `"devDependencies": { "semantic-release": "^6.3.2" }`

If you notice the script that has been added will run after Travis CI has finished executing and exit's with `success`. Now when we `push` to the repository our testing will run and if it passes `semantic-release` will _publish_ our package. If the testing fails it will not _publish_ saving our consumers from getting a broken version.

If you want you can change your `version` back to whatever you are wanting to start with. I will go with: `"0.1.0-alpha.0` for right now.

Something that I have not really discussed at the this point and I'm sure many are thinking to themselves:

> What is this Server he keeps talking about?

To save myself keystrokes I'm going to refer you to a few great resources on this **extremely important** topic:

- [Semantic Versioning & NPM](https://docs.npmjs.com/getting-started/semantic-versioning)
- [Official SemVer Website](http://semver.org)
- [Alpha, Beta, RC](https://en.wikipedia.org/wiki/Software_release_life_cycle)