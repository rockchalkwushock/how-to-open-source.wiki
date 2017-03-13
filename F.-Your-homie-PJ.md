> _PJ who?_

Sorry for my slang but PJ is short for `package.json`. I will refer to it as PJ from here on because I'm lazy and it's less keystrokes. 😃 

How much do you know about your homie PJ? Well for publishing to NPM you better get to know him pretty well! In this seciton we will dive in to the important parts you need to understand. As always if you want to know more...go [here](https://docs.npmjs.com/getting-started/using-a-package.json).

So what do you need to know and what is important to publishing your first project? It's kind of important to let people know a few things:
- `"name": "picnic-basket-generator"` What do we call your do-hicky or better yet how do we search for it?
- `"version": "0.1.0"` What version is this? Is it stable, alpha, beta, rc?
- `"description": ""` Short description of your project.
- `"author": "Your Name <email> (website)"` Get your name out there and let people know who made this awesome piece of tech!
- `"homepage": ""` Where is the project found? You can link to your README or if you have a website for the tech link it here!
- `"license": "MIT"` [This is open source...license it!](https://help.github.com/articles/licensing-a-repository/)
- `"repository": ""` Where is the code kept at?
- `"bugs": ""` Where to report issues?

These are pretty much basic things that every PJ has in it. Now for what you should know when it comes to building an open source project:
- `"main": "index.js"`

Remember how we said this is where the consumer will export our package from?

All those times you have written the following you were pointing to `"main":` you just didn't realize it:
```javascript
const express = require('express');
// OR
import React from 'react';
```
I'm going to dumb this down a lot; but basically when this code runs the Javascript Engine will say _hey what is react and where do I find it?_ So following the directory tree all the way to `"main":` we see that `react` is telling the JavaScript Engine look to `react.js` for all the need code if it is imported into a file:
```plaintext
node_modules/
  react/
    dist/
    lib/
    node_modules/
    LICENSE
    package.json ---> "main": "react.js"
    PATENTS
    react.js
    README.md
```
So now all the code that `react.js` exposes through exports is made avaliable to your file all through that one import statement (we will talk about tree-shaking a little further down the road.)
This is a very crucial part of your PJ because no one can consume your code if you aren't pointing to where they ought to consume it from!
- `"files": [<string>]`

This can be handled 1 of 2 ways; however if you read #10 on this [list](https://nodesource.com/blog/eleven-npm-tricks-that-will-knock-your-wombat-socks-off) you might want to be wary of option 2:

1. You can include the `"files":` key in your PJ which is a _white list_ of what NPM should include when publishing your package.

2. You can create a `.npmignore` in your project's root directory which serves as a _black list_ of what you want NPM to _not_ include in the package at publishing time. Definitely read #10 on the link referenced above!!!

An example of what you might find in a typical package:
```plaintext
node_modules/
  picnic-basket-generator/
    dist/
    LICENSE
    package.json
    README.md
```
Some packages choose to add `node_modules`, `CHANGELOG.md`, etc. Some will even include the original source code in the package. In short think:

> _What does my consumer need to use my package?_

Probably not any of your testing, examples, api docs, or config files for development.

I would say `picnic-basket-generator` provides the consumer with the bare minimum you should provide; but that is just my opinion, and I haven't even published yet so your grain of salt should be the size of the salt mines in Hutchinson, Kansas!

For more information on all the elements of the `package.json` visit [NPM](https://docs.npmjs.com/files/package.json).