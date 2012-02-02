This document is the new proposed API structure.  Once the re-factor is complete, it can be a temporary place for API docs till we get a better system.

## core

This module is for various classes and utilities that don't need their own module.

### core.Object

#### Object:extend()

Creates a new sub-class.

#### Object:new(...)

Creates a new instance and calls `obj:initialize(...)` if there is an initialize method one.

### core.Emitter

Inherits from `core.Object`

#### Emitter:on(name, callback(...))

#### Emitter:once(name, callback(...))

#### Emitter:emit(name, ...)

#### Emitter:removeListener(name, callback(...))

#### Emitter:wrap(name)

### core.iStream

Inherits from `core.Emitter`

This is an abstract interface that works like `core.Stream` but doesn't actually contain a uv struct (it's pure lua)

### core.Handle

Inherits from `core.Emitter`

### core.Stream

Inherits from `core.Handle`

### core.Error

Inherits from `core.Object`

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

## pipe

### pipe.Pipe

Inherits from `core.Stream`

## tty

### tty.Tty

Inherits from `core.Stream`

## process

### process.spawn(command, args, options)

### process.Process

Inherits from `core.Handle`
