By default joe will use the [console reporter](https://github.com/bevry/joe-reporter-console), however we can use others as well.


## Find a Custom Reporter

[Available reporters can be found on the npm registry with the keyword `joe-reporter`](https://npmjs.org/browse/keyword/joe-reporter)


## Install a Custom Reporter

``` bash
npm install --save joe-reporter-blah
```

## Using a Custom Reporter

### Via the Command Line

``` bash
node my-tests.js --joe-reporter=blah

```

### Via [Browserify](http://browserify.org/)

1. Add the following inside `my-tests.js`
	
	``` javascript
	require('joe').setReporter('blah')
	```

2. Bundle the reporter with your tests

	``` bash
	browserify -r joe-reporter-blah -e my-tests.js > my-tests-bundled.js 
	```

3. Add the bundled file to your website

	``` html
	<script src="my-tests-bundled.js"></script>
	```