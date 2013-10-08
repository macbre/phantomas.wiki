### Features

* **Wait for the last HTTP request to complete (aka post window.onload activity)**
* Benchmark reflows and repaints
* Reports for "cold" and "warm" browser cache
* "Unit test" style of performance monitoring

### Metrics

* Tracking services
* Number of inline script tags
* Number of inline style tags
* Get response content:
 * real response's size data, CSS/JS code analysis, ...
 * SPOF detection (initial page's HTML)
 * [Using sync XHR request](http://facebook.stackoverflow.com/questions/12215844/get-html-with-current-styles-maybe-inlined-of-a-page-that-finished-rendering-a)
 * [Dev branch](https://github.com/macbre/phantomas/tree/content-fetching-xhr)

### Suggestions

* Use Content Delivery Network
* Detecting SPOFs (single points of failure) - [example](http://edition.cnn.com/2012/10/15/sport/football/football-liverpool-anfield/index.html)

### phantomjs bugs nice to be fixed

* [Content-Length header isn't available for Content-Encoding:gzip](http://code.google.com/p/phantomjs/issues/detail?id=156)
* [Support for getting body of requests or responses](http://code.google.com/p/phantomjs/issues/detail?id=158)
* [bodySize wrong values](http://code.google.com/p/phantomjs/issues/detail?id=169)
* [PhantomJS Crash on multiple instances](http://code.google.com/p/phantomjs/issues/detail?id=673)
* [Retrieve JavaScript stack trace](http://code.google.com/p/phantomjs/issues/detail?id=166)