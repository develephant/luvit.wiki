This document is the new proposed API structure.  Once the re-factor is complete, it can be a temporary place for API docs till we get a better system.

## http

This module is for creating http clients and servers

Properties:

 - `http.STATUS_CODES`

### http.createServer(callback(req, res))

### http.request(options, callback(res))

### http.ServerRequest

Inherits from `core.iStream`

This is `req` in `http.createServer(callback(req, res))`

Properties:

 - `req.socket` - the actual underlying `tcp.Tcp` instance

### http.ServerResponse

Inherits from `core.iStream`

This is `res` in `http.createServer(callback(req, res))`

Properties:

 - `res.socket` - the actual underlying `tcp.Tcp` instance
 - `res.autoDate = true`
 - `res.autoServer = true`
 - `res.autoChunkedEncoding = true`
 - `res.autoContentLength = true`
 - `res.autoContentType = "text/html"`

#### req:setCode(code)

#### res:setHeader(name, value)

#### res:addHeader(name, value)

#### res:unsetHeader(name)

#### res:flushHead(callback())

#### res:writeHead(code, headers, callback())

#### res:writeContinue(callback())

#### res:write(chunk, callback())

#### res:finish(chunk, callback())

### http.ClientRequest

Inherits from `core.iStream`

This is `req` in `res = http.request(options, callback(res))`

### http.ClientResponse

Inherits from `core.iStream`

This is `req` in `res = http.request(options, callback(res))`

### http.Server

Inherits from `core.Emitter`

This is the return value of `http.createServer(...)`

## tcp

This module is for TCP clients and servers

### tcp.createServer(callback(socket))

### tcp.connect(options, callback(socket))

### tcp.Tcp

Inherits from `core.Stream`

This is the lua object wrapping `uv_tcp`

### tcp.Server

Inherits from `tcp.Tcp`

This is a smart TCP server

### tcp.Client

Inherits from `tcp.Tcp`

This is a smart TCP client

## core

This module is for various classes and utilities that don't need their own module.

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
