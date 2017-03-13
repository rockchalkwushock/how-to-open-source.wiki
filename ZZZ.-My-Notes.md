# Issues I encountered:

## `"publishConfig":`
I'm not sure if this is only generated in _private_ repositories, but when I setup my project my PJ contained:
```json
`"publishConfig": {
   "access": "restricted"
}
```
Main thing to note should you have this in your PJ you **must** change `"restricted"` to `"public"` or `npm publish` will not _publish_ your package to the registry.

## Going from _Private_ to _Public_ with Semantic-Release
This could just be a _user_ error, but when making the change I lost or now possessed different gh-tokens & npm-tokens this caused the `npm publish` script to fail because of non-matching tokens. I was able to fix this by reinitializing the tokens with:
```bash
semantic-release-cli setup
```
