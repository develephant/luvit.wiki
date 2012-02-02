This document is the new proposed API structure.  Once the re-factor is complete, it can be a temporary place for API docs till we get a better system.

## http

This module is for creating http clients and servers
### Functions

 - `http.createServer(callback(req, res))`
 - `http.request(options, callback(res))`

### Properties

 - `http.STATUS_CODES`

### Classes

#### http.ServerRequest

Inherits from `core.iStream`

This is `req` in `http.createServer(callback(req, res))`

Properties:

 - `req.socket` - the actual underlying `tcp.Tcp` instance

#### http.ServerResponse

Inherits from `core.iStream`

This is `res` in `http.createServer(callback(req, res))`

Properties:

 - `res.socket` - the actual underlying `tcp.Tcp` instance
 - `res.autoDate = true`
 - `res.autoServer = true`
 - `res.autoChunkedEncoding = true`
 - `res.autoContentLength = true`
 - `res.autoContentType = "text/html"`

Methods:

 - `req:setCode(code)`
 - `res:setHeader(name, value)`
 - `res:addHeader(name, value)`
 - `res:unsetHeader(name)`
 - `res:flushHead(callback())`
 - `res:writeHead(code, headers, callback())`
 - `res:writeContinue(callback())`
 - `res:write(chunk, callback())`
 - `res:finish(chunk, callback())`

#### http.ClientRequest

Inherits from `core.iStream`

This is `req` in `res = http.request(options, callback(res))`

#### http.ClientResponse

Inherits from `core.iStream`

This is `req` in `res = http.request(options, callback(res))`

#### http.Server

Inherits from `core.Emitter`

This is the return value of `http.createServer(...)`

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
