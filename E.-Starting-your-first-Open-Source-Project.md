I will imagine it's a no brainer that you know how to make a repository here on Github so I won't go into that. So do that now if you have not.

Let's go back to the CLI and get started:
```bash
myMachine:~ me$ cd open-source-project
# Assuming from this point on that you have already ran git init,
# and connected your remote.
```
Now we can run one of two commands `npm init` or `yarn init`:

_Running `npm init`_
```bash
myMachine:open-source-project me$ npm init
name: (open-source-project) # you can name this anything default is in ()
version: (0.1.0) # same here
description: Making picnic baskets for the web. # description of your project
entry point: (index.js) # where the our consumer will export from, more on this later.
test command: # we will make one of these a little later on so skip on past it.
git repository: (https://github.com/theRealMe/open-source-project.git)
keywords: open-source-project
license: (MIT)

{
  "name": "open-source-project",
  "version": "0.1.0",
  "description": "My first open source project",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/theRealMe/open-source-project.git"
  },
  "author": "Me Myself <me@gmail.com> (https://www.mySite.com)",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/theRealMe/open-source-project/issues"
  },
  "homepage": "https://github.com/theRealMe/open-source-project#readme"
}

Is this ok? (yes)
```

Notice all the configs we added to the `.npmrc` being populated here? Muy bueno!

_Running `yarn init`_
```bash
myMachine:open-source-project me$ yarn init
yarn init v0.21.3
question name (open-source-project):
question version (0.1.0):
question description: My first open source project
question entry point (index.js):
question repository url (https://github.com/theRealMe/open-source-project.git):
question author (Me Myself <me@gmail.com> (https://www.mySite.com)):
question license (MIT):
## Enter will conclude the process no example is shown as with npm init.
success Saved package.json
```