## Committing the Code
Now that our package is built, tested, and ready to ship let's commit it and push up to Github:
```bash
Yellow-Stone:picnic-basket-generator yogibear$ git add .
Yellow-Stone:picnic-basket-generator yogibear$ git status ### check we are not committing any code we don't want too.
Yellow-Stone:picnic-basket-generator yogibear$ npm run commit
> picnic-basket-generator@0.1.0-beta.0 commit /Users/yogibea/Desktop/picnic-basket-generator
> git-cz

cz-cli@2.9.6, cz-conventional-changelog@1.2.0


Line 1 will be cropped at 100 characters. All other lines will be wrapped after 100 characters.

? Select the type of change that you are committing: feat:     A new feature
? Denote the scope of this change ($location, $browser, $compile, etc.):
  ### I skipped this since I was initializing all the code for repo.
  ### In the future you would want to provide the scope that has been updated/added.
? Write a short, imperative tense description of the change:
 Added rcjh funciton feature.
? Provide a longer description of the change:
 Initialized all code for repository and added initial feature.
? List any breaking changes or issues closed by this change:

[master 5a035f4] feat: Added rcjh funciton feature.
```
## Seeing our commit
```bash
Yellow-Stone:picnic-basket-generator yogibear$ git log 
### Now we can see that our commit has been logged and formatted by commitizen.
commit 5a035f49c1698d5e5d07aab46252b58d4f939263
Author: Yogi Bear <yogibear1961@gmail.com>
Date:   Sun Mar 12 16:55:59 2017 -0500

    feat: Added rcjh funciton feature.

    Initialized all code for repository and added initial feature.

commit a5079b66d4ea92384a994e520545a4c8d22b4514
Author: Yogi Bear <yogibear1961@gmail.com>
Date:   Thu Mar 9 21:55:32 2017 -0600

    first commit
```
## Pushing to Github
```bash
Yellow-Stone:picnic-basket-generator yogibear$ git push
```
## Checking out our package
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm info
```
What this command returns should look pretty familiar the majority of it will be our PJ. I have pulled out the differences to explain what they are meaning:
```json
{
  "dist-tags": { "latest": "1.0.0" },
  "versions": [ "1.0.0" ],
  "maintainers": [ "yogibear <yogibear1961@gmail.com>" ],
  "time": {
    "modified": "2017-03-12T22:34:12.583Z",
    "created": "2017-03-12T22:34:12.583Z",
    "1.0.0": "2017-03-12T22:34:12.583Z"
  },
  "readmeFilename": "README.md",
  "gitHead": "what head we are at",
  "dist": {
    "shasum": "SuperSecretDoubleProbation",
    "tarball": "https://registry.npmjs.org/picnic-basket-generator/-/picnic-basket-generator-1.0.0.tgz"
  },
  "directories": {}
}
```