As of April 5, 2014, if you have a file `my_app/app/utils/foo.js` and you want to unit test that, then in your `my_app/tests/unit/foo-test.js` file, import it using

``` javascript
var Foo = require('my_app/utils/foo')['default'];