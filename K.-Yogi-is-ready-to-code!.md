After all that setup & configuration work it's finally time for Yogi to make his React Component. Yogi will be writing his package via the TDD methodology though so let's bring in what we need to get started:

```bash
Yellow-Stone:picnic-basket-generator yogibear$ npm i -D babel-jest enzyme jest jest-cli react react-addons-test-utils react-dom react-test-renderer regenerator-runtime
```

Yogi's `devDeps` are looking like this now:
```json
"devDependencies": {
  "babel-jest": "19.0.0",
  "babel-plugin-syntax-flow": "6.18.0",
  "babel-plugin-transform-flow-strip-types": "6.22.0",
  "babel-preset-es2015": "6.22.0",
  "babel-preset-react": "6.23.0",
  "babel-preset-stage-0": "6.22.0",
  "commitizen": "2.9.6",
  "cz-conventional-changelog": "2.0.0",
  "enzyme": "2.7.1",
  "eslint-config-equimper": "1.4.0",
  "eslint-plugin-flowtype": "2.30.3",
  "flow-bin": "0.41.0",
  "flow-typed": "2.0.0",
  "husky": "0.13.2",
  "jest": "19.0.2",
  "jest-cli": "19.0.2",
  "react": "15.4.2",
  "react-addons-test-utils": "15.4.2",
  "react-dom": "15.4.2",
  "react-test-renderer": "15.4.2",
  "regenerator-runtime": "0.10.3",
  "semantic-release": "^6.3.2"
}
```