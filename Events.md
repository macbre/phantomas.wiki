phantomas core uses [EventEmitter](http://nodejs.org/docs/latest/api/events.html), well known from nodejs, to trigger events each module can attach handlers to via `phantomas.on()` function.

> Please note that not all events are exposed to npm module via ipc events (these events are marked as _internal_).

## Generic events

> In the order of triggering. Refer to [PhantomJS events docs](https://github.com/ariya/phantomjs/wiki/API-Reference-WebPage#wiki-webpage-onInitialized).

### pageBeforeOpen  _internal_
fired before the page is requested.

### pageOpen  _internal_
fired just after page is requested.

### loadStarted  _internal_
Loading of the page has just started.

### init  _internal_

> Not fired when in ``--disable-js`` mode

PhantomJS page was created, but URL is not yet loaded. You can now try to inject custom JavaScript code in the page environment.

### progress
Reports the progress of loading the page

``` js
phantomas.on('progress', function(progress, incr) { /* ... */ });
```

### loadFinished  _internal_
Page is successfully loaded.

### loadFailed  _internal_
Page failed to load.

### report  _internal_
Triggered just before the final report is generated. The last chance to add or modify a metric.

## HTTP traffic

### send
HTTP request was sent (additional request data is passed to the listener).

``` js
phantomas.on('send', function(entry, res) { /* ... */ });
```

### recv
The whole response was received  (additional response data is passed to the listener).

``` js
phantomas.on('recv', function(entry, res) { /* ... */ });
```

### base64recv
The base64-encoded response was received  (additional response data is passed to the listener).

``` js
phantomas.on('base64recv', function(entry, res) { /* ... */ });
```

## Browser events

### consoleLog  _internal_
Emitted when `console.log` is called from within the page.

``` js
console.log('%s: %s', 'foo', 123);

phantomas.on('consoleLog', function(msg, data) {
  // msg = 'foo: 123'
  // data = ['%s: %s', 'foo', 123]
});
```

### jserror  _internal_
Emitted when JavaScript error occurs

``` js
phantomas.on('jserror', function(msg, trace) { /* ... */ });
```

### alert  _internal_
Emitted when ``alert()`` function is called

``` js
phantomas.on('alert', function(msg) { /* ... */ });
```

### confirm  _internal_
Emitted when ``confirm()`` function is called

``` js
phantomas.on('confirm', function(msg) { /* ... */ });
```

### prompt  _internal_
Emitted when ``prompt()`` function is called

``` js
phantomas.on('prompt', function(msg) { /* ... */ });
```

## npm module events

When you're using phantomas npm module to run phantomas from within Node.js code the following events can be bound to:

```
$ ./examples/promise.js | grep "Milestone reached"
Milestone reached: responseEnd
Milestone reached: domInteractive
Milestone reached: domReady
Milestone reached: domComplete
```

via

```js
run.on('milestone', function(milestone) {
        console.log('Milestone reached: %s', milestone);
});
```