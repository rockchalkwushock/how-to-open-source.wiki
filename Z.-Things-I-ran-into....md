## "publishConfig":
This key was in my PJ and I wasn't quite sure what it was doing:
```json
"publishConfig: {
  "access": "restricted"
}
```
I'm thinking that this was set to `"restricted"` because the repository was initially a _private_ repository while I built the wiki and stepped through the process. I found out that this is referring to `npm` publishing your package to the public or not. [Read more here](https://docs.npmjs.com/misc/config)