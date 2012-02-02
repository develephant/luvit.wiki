This document is the new proposed API structure.  Once the re-factor is complete, it can be a temporary place for API docs till we get a better system.

## http

This module is for creating http clients and servers
### Functions

 - `http.createServer(callback(req, res))`
 - `http.request(options, callback(res))`

### Properties

 - `http.STATUS_CODES`

### Classes

TODO: fill out methods for these classes

 - `http.ServerRequest` > `core.iStream`
 - `http.ServerResponse` > `core.iStream`
 - `http.ClientRequest` > `core.iStream`
 - `http.ClientResponse` > `core.iStream`
 - `http.Server` > `core.Emitter`

## tcp

This module is for TCP clients and servers

### Functions

 - `tcp.createServer(callback(socket))`
 - `tcp.connect(options, callback(socket))`

### Classes

 - `tcp.Tcp` > `core.Stream` - object around the raw libuv userdata
 - `tcp.Server` > `tcp.Tcp` - smart Tcp server
 - `tcp.Client` > `tcp.Tcp` - smart Tcp client

## core?

Not sure that every little class needs it's own module.  Here is a place for several till I find a better place to put them

### Classes

 - `core.Object`
 - `core.Emitter` > `core.Object`
 - `core.iStream` > `core.Emitter`
 - `core.Handle` > `core.Emitter`
 - `core.Stream` > `core.Handle`
 - `core.Error` > `core.Object`
 - `core.

## pipe

### Classes

 - `pipe.Pipe` > `core.Stream`

## tty

### Classes

 - `ttp.Tty` > `core.Stream`

## process

### Functions

 - `process.spawn(command, args, options)`

### Classes

 - `process.Process` > `core.Handle`
