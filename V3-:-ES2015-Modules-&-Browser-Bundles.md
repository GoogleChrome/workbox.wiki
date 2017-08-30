This document covers how the source code is set up for V3 of Workbox and how it's intended to be released / published.

# Source Code Structure for a Package

Each package will have a structure of:

```
workbox-example/
    package.json
    index.mjs
    FileName1.mjs
    FileName2.mjs
    _ExcludedFileName1.mjs
    exampleDirectory/
        FileName3.mjs
        _ExcludedFileName2.mjs
    internal/
        PrivateFileName1.mjs
        PrivateFileName2.mjs
        _ExcludedFileName3.mjs
```

- `package.json` is a normal NPM package file with the followingn pieces of information:
    - `"module": "./index.mjs"`: will be used by Rollup to find the ES2015 module code. This will point to `index.mjs`.
    - `"workbox": { "browserNamespace": "...." }`: will be the name appended for the browser namespace. For "workbox-example" could have `"workbox": { "browserNamespace": "example" }` meaning that developers would access this module via `google.workbox.example`. If we set `"browserNamespace": "xyz"` this would be accessed via `google.workbox.xyz`.
    - `"main": "./builds/commonjs/index.js"` will point to a common JS build of the module.
- `index.mjs` is the default export of the module. This should serve the most common use case for developers (i.e. workbox-routing should return something that handles routing).
- `FileName1.mjs` & `FileName2.mjs` will be accessible like so:
    - *As ES2015 Module*: `import FileName1 from `workbox-example/FileName1`
    - *As Browser Module*: `const FileName1 = google.workbox.example.FileName1`
- `exampleDirectory/*` should have it's files made available like so:
    - *As ES2015 Module*: `import FileName3 from `workbox-example/exampleDirectory/FileName3`
    - *As Browser Module*: `const FileName3 = google.workbox.example.exampleDirectory.FileName3`
- `internal` will be able the same as `exampleDirectory`. These classes shouldn't be documented publicly and should only be used by `workbox-*` modules. They will still be accessible via ES2015 and browser modules, but
their use will not be encouraged at all.
- Files starting with an underscore will not be documented publicly and will not be accessible in the browser. These files should never be used directly in ES2015 modules, but rather be dynamically used by other classes. This means the files can be imported and used in dev builds but excluded in production builds.

## Generating Different Browser Bundles

All of the source code for Workbox V3 will be written in ES2015 modules.

This has the great property that any file from a module can be accessed through the file path.

When generating a browser friendly bundle we generate `dev` and `prod` bundles where prod is stripped of any unnecessary code (i.e. friendly debug messages, assertion checks, etc).

This is done by using `process.env.NODE_ENV` in our code to wrap code that can be stripped and Rollup will strip out dead code.

```javascript
// Source code like this

if (process.env.NODE_ENV !== 'prod') {
  console.log(`Hey this is super helpful but also increases file size.`);
} else {
  console.log(`Hi.`);
}

//  For dev builds we'll get
{
  console.log(`Hey this is super helpful but also increases file size.`);
}

// For prod builds we'll get
{
  console.log(`Hi.`);
}
```

You can extend this further to alter the export of a class

Our module can look like:

```javascript
const ourExport = (process.env.NODE_ENV === 'prod') ? slimExport : largeExport;
export default ourExport
```

Again, Rollup will eliminate dead code and only include the appropriate code that is exported.

## How Do Workbox-* Modules Reference Each Other

When one Workbox module wants to use another module's code, it will need to reference the code via a normal import.

For example, `workbox-routing` wanting to throw a `WorkboxError`, which is in the `workbox-core` module, would do the following:

```javascript
// Inside of a file in workbox-routing
import WorkboxError from 'workbox-core/internal/WorkboxError.mjs';

throw new WorkboxError('error-code');
```

There are a few scenarios to consider in terms of how this works as an ES2015 module and how it works as a browser bundle:

**Running as an ES2015 Module**: `workbox-routing` will need to add `workbox-core` as a dependency. Lerna will manage the `npm -link`ing of `workbox-core` and this is how the ES2015 set up will work (it'll get the code from node_modules).
**Running as a browser iife**: When `workbox-core` is build, the browser entry file (discussed below) will be generated resulting in the global namespace `google.workbox.core.internal.WorkboxErrors` existing. When `workbox-routing` is build by Rollup, the Rollup build config will mark all `workbox-*` modules as dependencies, meaning no module will have it's code inlined. The Rollup configs `globals` option will be set up to replace `workbox-core/internal/WorkboxError` with the global namespace `google.workbox.core.internal.WorkboxError`.

```javascript
import WorkboxError from 'workbox-core/internal/WorkboxError.mjs';

// Will Become

const WorkboxError = google.workbox.core.internal.WorkboxError;
```

All of this means we'll have shared code between modules and a more consistent explanation for API's and module code.

## Browser Entry

As we saw above, the ES2015 module structure is dependent on the locations of files. To have a sane browser development story, we need the browser bundle to have the same namespace structure as file structure. To achieve this, there is a build step that will mimic the file structure as a global namespace.

```
- FileName1.mjs
- someDirectory/
    - FileName2.mjs
    - nested/
        - FileName3.js
- internal
    - FileName4.mjs
```

This will result in a browser entry file called `._browser.mjs`. This is named so that it's exlcuded from the npm release. This file would have the following contents:

```javascript
import FileName1 from './FileName1.mjs';
import FileName2 from './someDirectory/FileName2.mjs';
import FileName3 from './someDirectory/nested/FileName3.mjs';
import FileName4 from './internal/FileName4.mjs'

export default {
  FileName1,
  someDirectory: {
    FileName2,
    nested: {
      FileName3,
    },
  },
  internal: {
    FileName4,
  },
};
```

This allows the module and browser bundles to have matching module structure.

> If you are curious to learn more regarding the `.mjs` extension please read: https://github.com/nodejs/node-eps/blob/master/002-es-modules.md