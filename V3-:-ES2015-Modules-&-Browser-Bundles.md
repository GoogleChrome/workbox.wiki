This document covers how the source code is set up for V3 of Workbox and how it's intended to be released / published.

# Source Code Structure for a Package

Each package will have a structure of:

```
workbox-example/
    package.json
    index.mjs
    _private.mjs
    FileName1.mjs
    exampleDirectory/
        FileName2.mjs
```

- `package.json` is a normal NPM package file with the followingn pieces of information:
    - `"module": "./index.mjs"`: will be used by Rollup to find the ES2015 module code. This will point to `index.mjs`.
    - `"workbox": { "browserNamespace": "...." }`: will be the name appended for the browser namespace. For "workbox-example" could have `"workbox": { "browserNamespace": "example" }` meaning that developers would access this module via `google.workbox.example`. If we set `"browserNamespace": "xyz"` this would be accessed via `google.workbox.xyz`.
    - `"main": "./builds/browser/index.js"` will point to a browser friendly build of the module.
- `index.mjs` is the default export of the module. This should serve the most common use case for developers (i.e. workbox-routing should return something that handles routing).
- `index.mjs` will also expose any extra classes, objects that the developer should use.
- `index.mjs` should also expose any private / internal classes, objects etc as `_private` and can be achieved easily with `import * as _private from './_private.mjs`;
- `_private.mjs` This should be the central place where all private classes and objects are exposed to be used by other `workbox-*` modules.

## Generating Different Browser Bundles

All of the source code for Workbox V3 will be written in ES2015 modules and files will end with `.mjs` extension.

When generating a browser friendly bundle we generate `dev` and `prod` bundles where prod is aggressively stripped of any unnecessary code and will be minified.

This is done by using `process.env.NODE_ENV === 'production'` checks in our code that can be stripped by Rollup's dead code elimination.

```javascript
// Source code like this

if (process.env.NODE_ENV !== 'production') {
  console.log(`Hey this is super helpful but also increases file size.`);
} else {
  console.log(`Hi.`);
}

//  For dev builds, the above code will be outputted as
{
  console.log(`Hey this is super helpful but also increases file size.`);
}

// For prod builds, the output is
{
  console.log(`Hi.`);
}
```

You can extend this further to alter the export of a class

Our module can look like:

```javascript
const ourExport = (process.env.NODE_ENV === 'production') ? slimExport : largeExport;
export default ourExport
```

Again, Rollup will eliminate dead code and only include the appropriate code that is exported.

## How Do Workbox-* Modules Reference Each Other

When one Workbox module wants to use another module's code, it will need to reference the code via a normal import.

For example, `workbox-routing` wanting to throw a `WorkboxError`, which is in the `workbox-core` module, it would do the following:

```javascript
// Inside of a file in workbox-routing
import {_private} from 'workbox-core';

throw new _private.WorkboxError('error-code');
```

There are a few scenarios to consider in terms of how this works as an ES2015 module and how it works as a browser bundle:

**Running as an ES2015 Module**: `workbox-routing` will need to add `workbox-core` as a dependency. Lerna will manage the `npm -link`ing of `workbox-core` and this is how the ES2015 set up will work (it'll get the code from node_modules).
**Running as a browser iife**: When `workbox-core` is built, the index.mjs file will have all it's exports exported with the appropriate names (Default export is named 'default). Our build process will also apply a namespace to each module, so for code above Rollup will replace the import with:  `const _private = workbox.core._private;`.

This means we'll have shared code between modules and a more consistent explanation for API's and module code.

> If you are curious to learn more regarding the `.mjs` extension please read: https://github.com/nodejs/node-eps/blob/master/002-es-modules.md