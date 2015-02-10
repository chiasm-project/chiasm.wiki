### 2/8/15
* Cleaned up code, got CodeMirror working with config editor.

### 2/7/15
* Started config editor, added unit tests.

### 2/6/15
* Added DOM support in runtime and related tests.

### 2/5/15

* Added [runtime module](http://curran.github.io/visEditor/docs/runtime.html) and [its unit tests](https://github.com/curran/visEditor/blob/gh-pages/tests/runtimeTest.js).
* Updated [design document](https://github.com/curran/visEditor).

### 2/4/15

* Added [computeLayout module](http://curran.github.io/visEditor/docs/computeLayout.html) for nested box layout, and [unit tests for it](https://github.com/curran/visEditor/blob/gh-pages/tests/computeLayoutTest.js)
* Added Docco and JSHint steps to [Gulp build](https://github.com/curran/visEditor/blob/gh-pages/gulpfile.js)
* Added runtime diagram to design doc.
![Runtime Diagram](http://curran.github.io/visEditor/images/Runtime.png)

### 2/3/15

* Started [visEditor project](https://github.com/curran/visEditor)
* Set up Grunt and Mocha for unit testing.
* Added [configDiff module](http://curran.github.io/visEditor/docs/configDiff.html) and [configDiff unit tests](https://github.com/curran/visEditor/blob/gh-pages/tests/configDiffTests.js).
* Next steps:
  * nested box layout algorithm
  * runtime environment
  * dummy vis plugin
  * layout plugin
  * editor plugin
  * links plugin