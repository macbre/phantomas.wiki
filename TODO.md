### Features

* **Wait for the last HTTP request to complete (aka post window.onload activity)**
* Emit an event on JavaScript error
* Benchmark reflows and repaints
* Export to [HAR format](http://www.softwareishard.com/blog/har-12-spec/) + metric naming convention after HTTP Archive format
* Reports for "cold" and "warm" browser cache
* "Unit test" style of performance monitoring
* Film strip of page being loaded

### Metrics

* **Number of POST requests**
* **Tracking services**
* **Not cached assets**
* **HTML comments length**
* Number of inline script tags
* Number of inline style tags
* **Number of inline styling (i.e. `style` attributes)**
* CSS complexity (number and complexity of selectors)
* **localStorage entries**
* **Cookies (length, total number, number per domain)**
* **Size of HTML hidden in CSS (display:none) on page load**
* **Number of DOM queries (via `document.getElementById`, `document.getElementsByTagName` and jQuery)**
* **Size of text nodes containing whitespaces only (i.e. the "cost" of formatted HTML)**
* **Number of cache (Varnish, Squid) hits and misses**
* **Number and size of HTTP headers sent and received**
* **Number of events bound using jQuery**
* **Number of DOM nodes insertions**
* **Monitor AJAX requests**
* Monitor calls to ``document.write``
* Get response content:
 * real response's size data, CSS/JS code analysis, ...
 * SPOF detection (initial page's HTML)
 * [Using sync XHR request](http://facebook.stackoverflow.com/questions/12215844/get-html-with-current-styles-maybe-inlined-of-a-page-that-finished-rendering-a)
 * [Dev branch](https://github.com/macbre/phantomas/tree/content-fetching-xhr)

### Suggestions

* Use Content Delivery Network
* **Use base64 encoding for small images**
* **Don't use query string (?foo=bar) in URLs to static assets + check caching TTL**
* Repeated DOM queries (for the same selectors)
* Detecting SPOFs (single points of failure) - [example](http://edition.cnn.com/2012/10/15/sport/football/football-liverpool-anfield/index.html)
* **Image tags without dimensions provided**

### phantomjs bugs nice to be fixed

* [Content-Length header isn't available for Content-Encoding:gzip](http://code.google.com/p/phantomjs/issues/detail?id=156)
* [Support for getting body of requests or responses](http://code.google.com/p/phantomjs/issues/detail?id=158)
* [bodySize wrong values](http://code.google.com/p/phantomjs/issues/detail?id=169)
* [PhantomJS Crash on multiple instances](http://code.google.com/p/phantomjs/issues/detail?id=673)
* [Retrieve JavaScript stack trace](http://code.google.com/p/phantomjs/issues/detail?id=166)