This document is a collection of tips to help experienced Python developers learn the ropes with writing luvit applications.  This contains a mix of  the language level differences between python and lua as well as the different I/O and concurrency models.

## The non-blocking Event Loop

Many python libraries traditionally uses blocking I/O unless you used one of the new non-blocking event loop systems.  If your haven't used something like twisted, then the idea of not waiting for I/O will seem weird and difficult at first.

TODO: show code examples of timers, file access and http requests using python standard library and compare with callback code in luvit.  Also show example of event emitter code.

## Writing Classes

Lua is a very minimal language and doesn't have the concept of classes or even inheritance.  It does provide the primitives to implement your own.  Luvit adds it's own Object Oriented library.

TODO: show examples of creating classes, instances, and subclasses in both python and luvit.
