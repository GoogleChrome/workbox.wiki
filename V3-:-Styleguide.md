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

## Service Worker Event Listeners

Whenever one of our modules registers an event listener, we are blocking developers from being able to use modules in their own codes execution flow. This is a subtle problem that is easy to over look.

To overcome this, our styleguide dictates that no service worker events should be registered in the classes of a module and must only be registered in the default export of a module.

This means that:
1.) We are forced to make it possible for developers to use our lower level classes as we are doing it ourselves in the default export.
2.) We are forced to make sane API's to work with events.

## Plugins

A number of modules exist as both a standalone class and as a plugin that wraps the class with a lifecycle callback interface. Instead of extending the base class, the plugin should take in the parameters required to construct the base class and create its own internal instance for use inside of the lifecycle callback.

This ensures that methods which exist in the standalone class which are *not* meant to be called as lifecycle callbacks won't accidentally be treated as such when a plugin is used. A lifecycle callback method needs to be explicitly exposed via the plugin class.

For a concrete example, see the [`CacheableResponsePlugin`'s implementation](https://github.com/GoogleChrome/workbox/blob/43a2d5676d255721870dd010bd527929024b4bed/packages/workbox-cacheable-response/CacheableResponsePlugin.mjs#L39).