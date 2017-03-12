Babel can be a beast to setup because it is totally dependent on what you are wanting to build so please understand that what I'm providing here very well might not work in your own project!

```bash
Yellow-Stone:picnic-basket-generator yogibear$ touch .babelrc
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D babel-preset-es2015 babel-preset-react babel-preset-stage-0 babel-plugin-syntax-flow babel-plugin-transform-flow-strip-types ### only need the flow plugins if using flow.
```
_.babelrc_
```json
{
  "presets": [
    "es2015",
    "react",
    "stage-0"
  ],
  "plugins": [
    "syntax-flow",
    "transform-flow-strip-types",
  ]
}
```
More info on the hundreds of plugins, configs, & presets can be found here: [Babel](https://babeljs.io)