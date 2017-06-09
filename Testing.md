# Testing in Workbox

Workbox is using a number of different tools to test the project and this document aims to outline the rough structure / flow for testing this repo.

To start with, it's worth calling out that each package is responsible for it's own tests. Looking under `./packages/<Package Name>/test/` you'll find the tests for that package.

To run all tests you need to run:

```shell
gulp test
```

To run the tests for a specific package run:

```shell
gulp test --project <Package Name>
```

## Tools Used

The test runner used in this project is [Mocha](https://mochajs.org/), this is used in the node, browser and service worker environments.

Individual tests will pull in any additional files they need, for example, [chai](http://chaijs.com/) for assertions and [sinon](http://sinonjs.org/) for mocking.

### Mocha Bootstrapping

This project is slightly unusual in the way it uses Mocha. When you start tests using `gulp test`, we are actually running a few [node](https://github.com/GoogleChrome/workbox/blob/master/test/bootstrap.js) [scripts](https://github.com/GoogleChrome/workbox/blob/master/utils/test-runner.js) which groups the test from each project together, runs them in the correct environment and publishes the results the command line.

This means that by putting a javascript file under a specific folder (i.e. `browser`, `sw` or `node`) will determine the environment that file is run in (More info after).

### Selenium Webdriver + Saucelabs

[selenium-assistant](https://googlechrome.github.io/selenium-assistant/) is used to orchestrate the browser testing (this is a thin wrapper on top of selenium-webdriver).

We do also use Saucelabs to support browser testing on Windows and may be used for testing browsers that can be easily tested locally or across platforms.

One thing that this project has that is slightly unusual is a bootstrapping script that does the following:

## Types of Tests & Folder Structure

There are a few types of tests we use in this repository:

- Browser 
- Service Worker
- Node

Below is some specific pieces of information

### Browser Unit Tests
`packages/<Package Name>/test/browser/**/*.js`

You can write normal Mocha tests here and you'll have access to `chai` for assertions and `sinon` for stubs and mocking, as well as sw-testing-helpers.

### Service Worker Unit Tests
`packages/<Package Name>/test/sw/**/*.js`

Add the following to have mocha, chai, sinon and sw-testing-helpers work in your service worker:

```javascript
importScripts('/__test/mocha/sw-utils.js');
```

Then just write normal mocha tests.

### Node Unit Tests
`packages/<Package Name>/test/node/**/*.js`

This is useful for node modules or integration tests (i.e. longer running, more intricate tests that manipulate the browser).

## Local Testing

When writing tests for the browser and service worker you won't want to run this from the command line as you'll want to see the errors thrown in the browser.

You can use the following to start a local test server:

```shell
gulp serve
```

This will give you a server where you can navigate to your packages `test/<test type>` and it'll load up the same test page that would be run from the command line - this allows you to run the tests the same way that the command line would run them.

## Special Test Serve Endpoint

One of the nice things about the test server (which is used to load the browser and service worker tests) is that they have a set of special endpoints (which are prefixed with two underscores '__').

For these tests we also start a second server on the current port number plus one. This allows testing of a second origin with and without CORs headers.

This includes:

- /__echo/filename/<filename>
  - Returns the filename
- /__echo/counter
  - Returns an incremented counter value
- /__echo/date/<filename>
  - Returns the filename with the current date appended to it
- /__echo/date-with-cors/<filename>
  - Same as above but with Access-Control-Allow-Origin: * header.
- /__test/404/
  - An endpoint that returns a 404 status
- /__test/redirect/<status code>
  - Returns a redirect with the supplied status code. Redirects to '/__echo/filename/<status code>
- /__test/cookie/<ID>
  - Returns the cookies as JSON.
- /__test/bundle/<Package Name>
  - Returns a build of the current package (Uses WB_TEST_BUNDLE environment variable to select dev or prod)
- /__test/mocha/browser/<Package Name>
  - This endpoint adds all the browser test files to a template and serves them to the browser (this is what runs the actual test files).
- /__test/mocha/sw/<Package Name>
  - Same as above but for service worker tests.
- /__test/mocha/sw-utils.js
  - This script initializes Mocha and Chai in the service worker test environments.

