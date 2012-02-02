This document is the new proposed API structure.  Once the re-factor is complete, it can be a temporary place for API docs till we get a better system.

# http

This module is for creating http clients and servers
## Functions

 - `http.createServer(callback(req, res))`
 - `http.request(options, callback(res))`

## Properties

 - `http.STATUS_CODES`

## Classes

TODO: fill out methods for these classes

 - `http.ServerRequest`
 - `http.ServerResponse`
 - `http.ClientRequest`
 - `http.ClientResponse`
 - `http.Server`

# tcp

This module is for TCP clients and servers

## Functions

 - `tcp.createServer(callback(socket))`
 - `tcp.connect(host, port, callback(socket))`

## Classes

 - `tcp.Tcp`
