Here I will explain how the code for the Wallet is organized, and why it is architected the way it is.

## Architecture

The Wallet uses the [actix (not actix-web)](https://actix.rs/) actors framework in order to benefit from [asynchronous, non-blocking I/O](https://en.wikipedia.org/wiki/Asynchronous_I/O) which achieves better performance in applications that are [I/O bound](https://en.wikipedia.org/wiki/I/O_bound) such as this.

Is important to note that an async application is either complete async, or it isn't. Since a lot of libraries used by this application are not async themselves, we use the [SyncArbiter](https://docs.rs/actix/0.8.3/actix/sync/struct.SyncArbiter.html) mechanism provided by Actix to confine the use of those libraries to another thread that won't block the main-asynchronous thread of the Wallet.

So, at 10.000 feet the Wallet is a main thread that delegates all the blocking operations to a pool of worker threads (Boss-Worker model).

``` text
    +-----------------------+
    |                       |
    |  Wallet main thread   |
    |                       |
    +-----------------------+
              |
              |
              |
    +---------V--------------+
    |                        |
    |  Wallet worker thread  |--+
    |  (thread performing    |  |
    |   blocking I/O tasks)  |  |--+
    |                        |  |  |
    |                  cpu:1 |  |  |
    +------------------------+  |  |
      |                   cpu:2 |  |
      +-------------------------+  |
        |                 ...cpu:N |
        +--------------------------+
```

In reality, there are more threads involved though, running the application in my machine which has eight logical cores, the threads reported are:

``` shell
> ps -T -p $(pgrep witnet)
  PID  SPID TTY          TIME CMD
17462 17462 pts/0    00:00:00 witnet
17462 18357 pts/0    00:00:00 rocksdb:low0
17462 18358 pts/0    00:00:00 rocksdb:high0
17462 18359 pts/0    00:00:00 witnet
17462 18375 pts/0    00:00:00 rocksdb:dump_st
17462 18376 pts/0    00:00:00 witnet
17462 18377 pts/0    00:00:00 witnet
17462 18378 pts/0    00:00:00 witnet
17462 18379 pts/0    00:00:00 witnet
17462 18380 pts/0    00:00:00 witnet
17462 18381 pts/0    00:00:00 witnet
17462 18382 pts/0    00:00:00 witnet
17462 18383 pts/0    00:00:00 witnet
17462 18384 pts/0    00:00:00 event.loop
17462 18385 pts/0    00:00:00 jsonrpc-eventlo
17462 18386 pts/0    00:00:00 witnet
17462 18387 pts/0    00:00:00 witnet
17462 18388 pts/0    00:00:00 witnet
```

You can see there are threads for [Rocksdb](https://rocksdb.org/), the database used by the application, for the [event loop](https://en.wikipedia.org/wiki/Event_loop) dispatching and parking the asynchrounous tasks and application threads, eight of which are the worker threads showed above (the application starts a thread per each logical cpu core by default).