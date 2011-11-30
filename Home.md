Welcome to the luvit wiki!

Take a look at [projects](https://github.com/creationix/luvit/wiki/Projects)

This project moves as fast as *you* the community moves.  Some features required to reach full parity with nodeJS are:

 - HTTPS/TLS and all the rest of what openssl bindings bring.
 - Working UDP.  There is some, but I don't know if it works, and libuv is still incomplete too. (no multicast I think)
 - DNS.  Currently all host names have to be ip addresses.  We need to bind against c-ares through libuv so that any hostname can be used.
 - Proper streams.  Our streams are primitive.  There isn't proper back-pressure or error propagating.  ALso note this in an evolving API in node as well, so it's a moving target.

Also it would be great if people used Luvit as it to write some applications.  There is more than enough here to write real apps.  Let me know what works and what really needs to be done.

Luvit is much faster and more efficient than NodeJS in many cases (especially initial ram overhead).  It has proper co-routines and a really nice FFI thanks to luajit.  Let's show what this project can uniquely accomplish!