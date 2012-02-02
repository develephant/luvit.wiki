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

 - `http.ServerRequest`
 - `http.ServerResponse`
 - `http.ClientRequest`
 - `http.ClientResponse`
 - `http.Server`

## tcp

This module is for TCP clients and servers

### Functions

 - `tcp.createServer(callback(socket))`
 - `tcp.connect(options, callback(socket))`

### Classes

 - `tcp.Tcp` - object around the raw libuv userdata
 - `tcp.Server` - smart Tcp server
 - `tcp.Client` - smart Tcp client

## core?

Not sure that every little class needs it's own module.  Here is a place for several till I find a better place to put them

### Classes

 - `core.Handle`
 - `core.Stream`
 - `core.Emitter`
 - `core.Error`

## pipe

### Classes

 - `pipe.Pipe`

## tty

### Classes

 - `ttp.Tty`

## process

### Functions

 - `process.spawn(command, args, options)`

### Classes

 - `process.Process`
