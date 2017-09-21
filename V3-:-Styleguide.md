This page outlines any generic rules that the Workbox project is adhering to in terms of its implementation and its API.

## Positional and Destructured Arguments
### Methods
For methods called against a Workbox module, we will use positional arguments.

🎉 **Good**
```js
router.registerRoutes([...]);
```

☠️ **Bad**
```js
router.registerRoutes({routes: [....]});
```

*Reasoning*
- Avoids verbose code

*Exemptions*
- If you are expecting a wide variety of optional values, having an options object makes more sense. But required fields should be positional.
    ```js
    new Route(matchFunc, handleFunc, options);
    ```

## Callbacks
If we are calling a callback (i.e. calling out of a Workbox module), we will use destructuring.

🎉 **Good**
```js
plugin.cacheDidUpdate({cacheName, request, cachedResponse, newResponse});
```

☠️ **Bad**
```js
router.cacheDidUpdate(cacheName, request, cachesRedponse, newResponse);
```
*Reasoning*
- Developers can select just the elements they care about
    ```js
    plugin.cacheDidUpdate({cachedResponse})
    ```
- Useful for developers learning about the api
    ```js
    {
        cacheDidUpdate: (values) => console.log(values),
    }
    ```
