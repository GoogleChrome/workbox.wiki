This document covers how the source code is set up for V3 of Workbox and how it's intended to be released / published.

# Source Code Structure for a Package

Each package will have a structure of:

```
workbox-example/
    package.json
    index.mjs
    browser.mjs
    FileName1.mjs
    FileName2.mjs
    exampleDirectory/
        FileName3.mjs
    internal/
        PrivateFileName1.mjs
        PrivateFileName2.mjs
```

- `package.json` is a normal NPM package file but two pieces of information it will include:
    - "module" will be used by Rollup to find the ES2015 module code. This will point to `index.mjs`.
    - "browserNamespace" will be the name appended for the browser namespace. For "workbox-example" we would use `"browserNamespace": "example"` meaning that developers would access this module via `google.workbox.example`. If we set `"browserNamespace": "xyz"` this would be accessed via `google.workbox.xyz`.
- `index.mjs` is the default export of the module. This should serve the most common use case for developers (i.e. workbox-routing should return something that handles routing).
- `browser.mjs` is what the browser bundle will export. **This should probably be auto-generated**.
- `FileName1.mjs` & `FileName2.mjs` will be accessible like so:
    - *As ES2015 Module*: `import FileName1 from `workbox-example/FileName1`
    - *As Browser Module*: `const FileName1 = google.workbox.example.FileName1`
- `exampleDirectory/*` should have it's files made available like so:
    - *As ES2015 Module*: `import FileName3 from `workbox-example/exampleDirectory/FileName3`
    - *As Browser Module*: `const FileName3 = google.workbox.example.exampleDirectory.FileName3`
- `internal` will be able the same as `exampleDirectory`. These classes shouldn't be documented publicly and should only be used by `workbox-*` modules.

## How Do Workbox-* Modules Reference Each Other

When one Workbox module wants to use another module's code, it will need to reference the code via a normal import.

For example, `workbox-routing` wanting to throw a `WorkboxError` which is in the `workbox-core` module. It would use:

```javascript
// Inside of a file in workbox-routing
import WorkboxError from 'workbox-core/internal/WorkboxError';

throw new WorkboxError('error-code');
```

- How does this work?
    - For ES2015 modules, where will the WorkboxError file come from?
        - `workbox-routing` will need to add `workbox-core` as a dependency. Lerna will manage the `npm -link`ing during development. For release, the dependency will be downloaded with `workbox-routing`.
    - For browsers, will Rollup inline WorkboxError into the browser bundle?
        - When we generate the browser bundle, we will have a Rollup config that will treat the `workbox-*` modules as "external dependencies" and set the globals in the config to replace these with a global reference.
            ```javascript
              import WorkboxError from 'workbox-core/internal/WorkboxError';

              // Will Become

              const WorkboxError = google.workbox.core.internal.WorkboxError
            ```

All of this means we'll have shared code between modules and a more consistent explanation for API's and module code.



