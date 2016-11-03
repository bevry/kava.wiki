This guide will walk you through how to install joe and how to use joe to fulfil all your testing needs.

## Preparation

First we must install joe in order to use it, this can be done like so:

``` shell
npm install --save-dev joe
```

Second, we must install a [reporter](https://github.com/bevry/joe/wiki/Reporters) for joe to use. To keep things simple, lets just use the [`console` reporter](https://npmjs.com/package/joe-reporter-console) which is the most popular one:

``` shell
npm install --save-dev joe-reporter-console
```

Thirdly, we must create the file where our tests will go, this can be anywhere, but lets say it will be at `./test.js` for this walkthrough. Inside `./test.js` we will include joe like so with a simple hello world test suite:

``` javascript
// Include joe using ES6
const {suite, test} = require('joe')
// Or using ES5
// var joe = require('joe')
// var suite = joe.suite
// var test = joe.test

// Hello world
suite('hello world', function (suite, test) {
  test('it works', function () {
    console.log('yay')
  })
})
```

Finally, we must run our tests. As Joe is just a package that you require, you don't need to run it through any special command line tools. Instead you just run your test file directly with node:

``` shell
node ./test.js
```

However, that will fail as Joe doesn't know which reporter to use. We must let Joe know we want to use the console reporter by doing:

``` shell
node --joe-reporter=console ./test.js
```

And now you will see the beautiful result of a working hello world test:

```
hello world
hello world ✔

1/1 tests ran successfully, everything passed
```

## Using

Before we begin, these things are important to understand about Joe:

1. Joe is powered under the hood by the [TaskGroup](https://github.com/bevry/taskgroup) flow control library
2. Tests in Joe inherit from TaskGroup's Task Class
3. Suites in Joe (a collection of tests) inherit from TaskGroup's TaskGroup Class

TaskGroup gives us things like accurate error reporting, powerful flow handling, optional completion callbacks, etc.

Joe gives us a nice testing API around these TaskGroup concepts and provides reporting focused on testing.

Together, this allows Joe to be incredibly simply, yet incredibly resourceful and powerful.

So let's get started.

### Tests

Tests can be written like so:

``` javascript
test('my synchronous test name', function () {
  console.log('running our test')
})
```

Which will output:

```
my synchronous test name
running our test
my synchronous test name ✔

1/1 tests ran successfully, everything passed
```

Tests can also become asynchronous by accepting a completion callback like so:

``` javascript
test('my asynchronous test', function (complete) {
  console.log('starting test...')
  setTimeout(function () {
    console.log('...finishing test')
    complete()
  }, 1000)
})
```

Which will output:

```
my asynchronous test name
starting test...
...finishing test
my asynchronous test name ✔

1/1 tests ran successfully, everything passed
```

#### Examples

Here is an example of a synchronous read file test:

``` javascript
const file = __filename
test('read the current file and assert it contains the word test', function () {
  // if this throws for whatever reason, the error will be caught by joe, and the test marked as failed
  if ( require('fs').readFileSync(file).indexOf('test') === -1 ) {
    // errors can also be returned rather than thrown
    return new Error(`could not find the word test within the file ${file}`)
  }
})
```

Here is an example of an asynchronous read file test:

``` javascript
const file = __filename
test('reading the current file is possible', function (complete) {
  console.log('commencing read of', file)
  require('fs').readFile(file, function (err, data) {
    // if there was an error, let your completion callback know
    if ( err )  return complete(err)

    // if there wasn't an error, let us know
    console.log('file read successfully')

    // call our completion callback to signify this test is now complete
    complete()
  })
})
```


### Suites

A suite is a collection of tests. They can be written like so:

``` javascript
suite('main suite', function (suite, test) {
  test('async test within main suite', function (complete) {
    console.log('  starting [async test within main suite]...')
    setTimeout(function () {
      console.log('  ...finishing [async test within main suite]')
      complete()
    }, 1000)
  })

  test('sync test within main suite', function () {
    console.log('  running [sync test within main suite]')
  })

  // create a child suite within the main suite
  suite('child suite', function (suite, test) {
    test('async test within child suite', function (complete) {
      console.log('  starting [async test within child suite]...')
      setTimeout(function () {
        console.log('  ...finishing [async test within child suite]')
        complete()
      }, 1000)
    })

    test('sync test within child suite', function () {
      console.log('  running [sync test within child suite]')
    })
  })
})
```

The receiving of the `suite` and `test` arguments, and their usage within, creates proper nesting structures, such that children are actually children and are treated as such, in regards to reporting and flow execution, as seen by the output of the above:

```
main suite
main suite ➞ async test within main suite
  starting [async test within main suite]......
  ...finishing [async test within main suite]
main suite ➞ async test within main suite ✔
main suite ➞ sync test within main suite
  running [sync test within main suite]
main suite ➞ sync test within main suite ✔
main suite ➞ child suite
main suite ➞ child suite ➞ test within child suite
  starting [async test within child suite]......
  ...finishing [async test within child suite]
main suite ➞ child suite ➞ async test within child suite ✔
main suite ➞ child suite ➞ sync test within main suite
  running [sync test within child suite]
main suite ➞ child suite ➞ sync test within child suite ✔
main suite ➞ child suite ✔
main suite ✔

4/4 tests ran successfully, everything passed
```

As you would notice from the above, by default Suites execute their items serially, that is one after the other, waiting for the current item to complete before starting the next. This is a sensible default, and is inherited from Suites inheritance of TaskGroup.


#### Concurrency

As Suites do inherit from TaskGroup, and as TaskGroup allows us to configure the concurrency via the `concurrency` option, we could have our suite execute in parallel by doing:

``` javascript
suite('main suite', function (suite, test) {
  // make this suite execute in parallel with unlimited concurrency
  this.setConfig({concurrency: 0})
  // continue just like before
  // ...
})
```

Which will alter the output to be the following:

```
main suite
main suite ➞ async test within main suite
  starting [async test within main suite]......
main suite ➞ sync test within main suite
  running [sync test within main suite]
main suite ➞ sync test within main suite ✔
main suite ➞ child suite
main suite ➞ child suite ➞ test within child suite
  starting [async test within child suite]......
  ...finishing [async test within child suite]
main suite ➞ child suite ➞ async test within child suite ✔
main suite ➞ child suite ➞ sync test within main suite
  running [sync test within child suite]
main suite ➞ child suite ➞ sync test within child suite ✔
main suite ➞ child suite ✔
  ...finishing [async test within main suite]
main suite ➞ async test within main suite ✔
main suite ✔

4/4 tests ran successfully, everything passed
```


#### Initialisation

Suites can also initialise asynchronously by accepting a completion callback, like so:

``` javascript
suite('main suite', function (suite, test, complete) {
  // add some tests immediately just like before
  test('this test is added to the suite immediately, just like in the previous example', function () {
    //code for your test
  })

  // add some tests after a 1 second delay
  setTimeout(function () {
    test('this test is added to the suite after a 1 second delay', function () {
      // code for your test
    })
    suite('this suite is added to the suite after a 1 second delay', function (suite, test) {
      test('some test', function () {
        // code for your test
      })
    })

    // call our suites completion callback to signify the suite is now ready to run
    complete()
  }, 1000)
})
```

This is because under the hood, the suite initialiser is just a TaskGroup Task, that Joe configures with the `suite` and `test` arguments, and the TaskGroup pops on the optional completion callback and executes it accordingly.


#### Example

Here is an example making use of all that we learned above:

``` javascript
// Prepare
const fsUtil = require('fs')
const pathUtil = require('path')
const dir = __dirname

// Create our suite, that will read the directory, and add tests for file
suite(`all files within ${dir} contain the word test`, function (suite, test, complete) {
  // Make the file tests occur in parallel to save time
  this.setConfig({concurrency: 0})

  // Add the file tests by reading the directory
  fs.readdir(dir, function (err, _files) {
    // Abort the test if there was an error
    if ( err )  return complete(err)

    // Add the tests for each file
    files.forEach(function (file) {
      const path = pathUtil.join(dir, file)

      // Add the test for reading and checking the file
      test(`checking ${file}`, function (complete) {
        fs.readFile(path, function (err, data) {
          if ( err )  return complete(err)
          if ( data.toString().indexOf('test') === -1 ) {
            return complete(new Error('could not find the word test'))
          }
          return complete()
        })
      })
    })

    // Directory has been read, tests have been added, signal our initialisation is complete
    // so that the items within our suite can be run
    return complete()
  })
})
```


### Hooks

Joe gives us support for before and after hooks for our tests and suites, such that we can perform synchronous and asynchronous actions before or after a specific test or suite, or all tests or suites within a particular suite.

To add before and after hooks to a specific Suite or Test, we would pass our listeners into the `before` and `after` options like so:

``` javascript
function before (complete) {
  console.log('this is running before the test:', this.name)
  setTimeout(function () {
    console.log('and has a completion callback making it asynchronous')
    complete()
  }, 1000)
}
function after () {
  console.log('this is running after the test:', this.name)
}
joe.test('our test with hooks', {before, after}, function (suite, test) {
  console.log('our test is running')
})
```

To add before and after hooks for every item within a suite, we can use event listeners like so:

``` javascript
joe.suite('our suite', function (suite, test) {
  this.on('test.before', function (test, complete) {
    console.log('this is running before the test:', test.name)
    setTimeout(function () {
      console.log('and has a completion callback making it asynchronous')
      complete()
    }, 1000)
  })
  this.on('test.after', function (test, complete) {
    console.log('this is running after the test:', test.name)
  })

  test('first test', function (complete) {
    setTimeout(function () {
      console.log('this is the output from the first test')
      complete()
    }, 1000)
  })

  test('second test', function () {
    console.log('this is the output from the second test')
  })
})
```


## Summary

This guide covers the most common operations of Joe, however Joe and its underlying TaskGroup are both very powerful and capable of much more.

Be sure to check out the other [documentation pages](https://github.com/bevry/joe/wiki), as well the [`joe-examples` repository](https://github.com/bevry/joe-examples) for many more examples of what you can do with Joe.

Enjoy!
