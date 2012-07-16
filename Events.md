phantomas core uses [EventEmitter](http://nodejs.org/docs/latest/api/events.html), well known from nodejs, to trigger events each module can attach handlers to.

## Generic events

_In the order of triggering_

### pageBeforeOpen
fired before the page is requested.

### pageOpen
fired just after page is requested.

### loadStarted
Loading of the page has just started.

### init
phantomJS page was created, but URL is not yet loaded. You can now try to inject custom JavaScript code in the page environment.

### loadFinished
Page is successfully loaded.

### loadFailed
Page failed to load.

### report
Triggered just before the final report is generated. The last chance to add or modify a metric.

## HTTP traffic

### onResourceRequested
HTTP request was sent (request object from phantomJS is passed to the listener).

``` js
phantomas.on('onResourceRequested', function(res) {
  // ...
});
```

### send
HTTP request was sent (additional request data is passed to the listener).

``` js
phantomas.on('send', function(entry, res) {
  // ...
});
```

### onResourceReceived
Chunk of the response was received (response object from phantomJS is passed to the listener).

``` js
phantomas.on('onResourceReceived', function(res) {
  // ...
});
```

### recv
The whole response was received  (additional response data is passed to the listener).

``` js
phantomas.on('recv', function(entry, res) {
  // ...
});
```

### base64recv
The base64-encoded response was received  (additional response data is passed to the listener).

``` js
phantomas.on('base64recv', function(entry, res) {
  // ...
});
```

## Browser events

### consoleLog
Emitted when `console.log` is called from within the page.

``` js
phantomas.on('consoleLog', function(msg) {
  // ...
});
```