Things to note as you journey in the land of `luvit` 

* `luvit` is asynchronous from the ground up, necessitating the need for its own libraries.
* `luvit` is built atop `node's` `libuv`. The API between the two are very similar. This common foundation is the main reason why `luvit` sometimes stray from the `lua` way of doing things.
* `require` behaves more closely to `node's` than it does `lua`, but does fall back to lua's native require in luvit 2.0.
* Command-line arguments `arg` is `process.argv` in legacy luvit.  In the new luvi based luvit 2.0, it's a zero indexed table at `args`.