So you've installed the needed tech and you are ready to get moving on this. Remember how there is always plenty of configuration to go around, well this falls inline with the usual suspects!

At this point I will assume that you have a Github account or you are probably not reading this; but you will need to set up an account with NPM.

Follow this link to set up your account with [NPM](https://www.npmjs.com/login).

Great you are back! It was painless right? Now go open up your terminal/command prompt and lets dive in!

## NPM
Once again I am _assuming_ you know your way around the terminal and at least enough commands to be dangerous to yourself and any machine you are on. We will start with logging into your NPM account via the command line:

```bash
Yellow-Stone:~ yogibear$ npm login
Username: yogibear
Password: picnic_baskets
Email: yogi_bear1961@gmail.com
```
Now if you run the following you will see that you now have a `.npmrc` file:
```bash
Yellow-Stone:~ yogibear$ ls -alt
-rw-------     1 yogibear  staff     288 Mar  9 22:13 .npmrc
```

## Setting up your NPM configuration
Now go ahead and type in the following commands to populate that `.npmrc`. This is what NPM will read from for initial setup to your `package.json`:
```bash
Yellow-Stone:~ yogibear$ npm set init-author-name Yogi Bear
Yellow-Stone:~ yogibear$ npm set init-author-email yogi_bear1961@gmail.com
Yellow-Stone:~ yogibear$ npm set init-author-url https://www.stealingUrBasket.com
Yellow-Stone:~ yogibear$ npm set init-author-license MIT ### preferential: default ISC
Yellow-Stone:~ yogibear$ npm set init-version 0.1.0 ### preferential: default 1.0.0
Yellow-Stone:~ yogibear$ npm set save-exact true
```
Let's do a quick timeout to discuss `save-exact`. This setting will tell NPM that whenever you _install_ a dependency to only grab the exact version. So for example at the time of this being written `redux` is at v3.6.0. So in our package.json we will see `"redux": "3.6.0"`. No `^` or `~` just the exact current stable version. So why would you want to do this? Well as I've found out from my own small projects managing dependecies can be a real pain in the you know what! Should their be a SemVer issue or a _breaking change_ is accidently pushed out for one of your projects dependencies this is a great way to protect yourself from it while you wait for a patch to come out.

### Update on `save-exact`
Read #5 on this [list](https://nodesource.com/blog/eleven-npm-tricks-that-will-knock-your-wombat-socks-off). `npm-shrinkwrap` will provide you with nearly the same protection as `save-exact`.

> _If you are like I was and have no idea what the `^` & `~` mean with version numbers digress for a moment and checkout this StackO [post](http://stackoverflow.com/questions/22343224/whats-the-difference-between-tilde-and-caret-in-package-json)!_

If you go into your `.npmrc` now you will see the following:
```bash
Yellow-Stone:~ yogibear$ vi .npmrc
####################################
//registry.npmjs.org/:_authToken=<SuperSecretDobuleProbation>
init-author-name=Yogi Bear
init-author-email=yogi_bear1961@gmail.com
init-author-url=https://www.stealingUrBasket.com
init-author-license=MIT
init-version=0.1.0
save-exact=true
```
There are other configs that can be set in your `.npmrc`, to learn more go [here](https://docs.npmjs.com/misc/config).


## Yarn...Coming Soon!