Reporters are how Joe reports the results of the tests to you. As people have different needs for reporters, you Joe allows you to easily swap them out, or even combine them.

[Browse Reporters](https://npmjs.org/browse/keyword/joe-reporter).

## Install

To install a reporter, you would run `npm install --save-dev joe-reporter-VALUE` where `VALUE` is the name of the reporter, like so:

``` shell
npm install --save-dev joe-reporter-console
```

## Specify

To specify to Joe which reporter you would like to use, or which reporters you would like to use, you can do any of the following:

### Command Line

You can use the command line argument `--joe-reporter=VALUE` like so:

``` shell
node --joe-reporter=console my-tests.js
```

### Environment Variable

You can use the `JOE_REPORTER=VALUE` environment variable like so:

``` shell
export JOE_REPORTER=console
node my-tests.js
```

You can also do this method via code using:

``` javascript
process.env.JOE_REPORTER = 'console'
const joe = require('joe')
// continue as normal
```

### API

You can also specify which reporter you want to use directly in your code:

``` javascript
const joe = require('joe')
const Reporter = require('joe-reporter-console')
const reporter = new Reporter()
require('joe').setReporter(reporter)
// continue as normal
```

## Browsers

If you want to use your chosen reporter in a web browser, here are the instructions for various browser bundlers.

### [Browserify](http://browserify.org/)

If you use the [API](#api) example earlier, browserify should work without any special configuraiton.

In the instance that it does not, you can use the `-r joe-reporter-VALUE` argument with the Browserify command line tool, to indicate to Browserify that you would like to include the reporter with the  that reporter, like so:

``` shell
browserify -r joe-reporter-list -e ./test-input.js > ./bundled-test-output.js
```
