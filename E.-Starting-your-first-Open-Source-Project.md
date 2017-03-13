I will imagine it's a no brainer that you know how to make a repository here on Github so I won't go into that. So do that now if you have not.

Let's go back to the CLI and get started:
```bash
Yellow-Stone:~ yogibear$ cd picnic-basket-generator
# Assuming from this point on that you have already ran git init,
# and connected your remote.
```
Now we can run one of two commands `npm init` or `yarn init`:

_Running `npm init`_
```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm init
? name: (picnic-basket-generator) # you can name this anything default is in ()
? version: (0.1.0) # same here
? description: Making picnic baskets for the web. # description of your project
? entry point: (index.js) # where our consumer will export from, more on this later.
? test command: # we will make one of these a little later on so skip on past it.
? git repository: (https://github.com/theRealSlimYogi/open-source-project.git)
? keywords: open-source-project
? license: (MIT)

{
  "name": "picnic-basket-generator",
  "version": "0.1.0",
  "description": "Making picnic baskets for the web.",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/theRealSlimYogi/picnic-basket-generator.git"
  },
  "author": "Yogi Bear <yogibear1961@gmail.com> (https://www.stealingUrBaskets.com)",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/theRealSlimYogi/picnic-basket-generator/issues"
  },
  "homepage": "https://github.com/theRealSlimYogi/picnic-basket-generator#readme"
}

Is this ok? (yes)
```

Notice all the configs we added to the `.npmrc` being populated here? Muy bueno!

_Running `yarn init`_
```bash
Yellow-Stone:picnic-basket-generator yogibear$ yarn init
yarn init v0.21.3
question name (picnic-basket-generator):
question version (0.1.0):
question description: Making picnic baskets for the web.
question entry point (index.js):
question repository url (https://github.com/theRealSlimYogi/picnic-basket-generator.git):
question author (Yogi Bear <yogibear1961@gmail.com> (https://www.stealingUrBaskets.com)):
question license (MIT):
## Enter will conclude the process no example is shown as with npm init.
success Saved package.json
```