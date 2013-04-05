## Writing your tests

### Suites
A suite is a collection of tests. You define a suite by using `suite 'name', (suite,test) ->`. If you require, you can use a completion callback by doing `suite 'name', (suite,test,complete) ->`. When you don't use a completion callback, the suite will complete once all tests have completed.

### Tests
Tests are define by doing `test 'name', ->`. If you require, you can use a completion callback by doing `test 'name', (complete) ->`. When you don't use a completion callback, the test will complete once it has been executed.

### Execution Order
When you define a test, it is added to the queue of its parent Suite, and executed in order synchronously once the Suite has reached has finished executing.

For instance, take the following example:
``` coffeescript
joe.suite 'our suite', (suite,test) ->
	test 'first test', (complete) ->
		setTimeout(
			->
				console.log('this will be outputted second')
				complete()
			1000
		)
	test 'second test', ->
		console.log('this will be outputted third')
	console.log('this will be outputted first')
```

This will output:
```
our suite
this will be outputted first
our suite ➞  first test
this will be outputted second
our suite ➞  first test ✔   
our suite ➞  second test
this will be outputted third
our suite ➞  second test ✔   
our suite ✔  

2/2 tests ran successfully, everything passed
```

Without the completion callback in the first test, it would complete as soon as it has finished executing, which means it would complete before the timeout has completed, meaning that the second test would execute before the first test has actually finished, which is why we have support for completion callbacks.

The reason we created Joe, is that [Mocha](https://github.com/visionmedia/mocha) [does not support](https://gist.github.com/2306572) such execution flow, and would often just exit early or not run at all under such conditions. This is why Joe is awesome.

### Joe loves Chai
While completely independent of Joe, Joe works absolutely lovely with the [Chai](http://chaijs.com/) project. Chai provides us with assertions in the form of assert, should, and expect. It runs within the browser, and within node. It makes life a lot more lovely.


## Reporters
You can also use custom reporters with Joe. [More info here.](https://github.com/bevry/joe/wiki/Using-Custom-Reporters)