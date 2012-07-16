phantomas core uses [EventEmitter](http://nodejs.org/docs/latest/api/events.html), well known from nodejs, to trigger events each module can attach handlers to.

## Generic events

_In the order of triggering_

### pageBeforeOpen
fired before the page is requested

### pageOpen
fired just after page is requested

### loadStarted
Loading of the page has just started. You can now try to inject custom JavaScript code in the page environment.

### init
phantomJS page was created, but URL is not yet loaded

### loadFinished
Page is successfully loaded

### loadFailed
Page failed to load

### report
Triggered just before the final report is generated. The last chance to add or modify a metric.

## HTTP traffic

### onResourceRequested
HTTP request was sent (request object from phantomJS is passed to the listener)

### send
HTTP request was sent (additional request data is passed to the listener)

### onResourceReceived
Chunk of the response was received (response object from phantomJS is passed to the listener)

### recv
The whole response was received  (additional response data is passed to the listener)

### base64recv
The base64-encoded response was received  (additional response data is passed to the listener)

## Browser events

### consoleLog
Emitted when console.log is called from within the page