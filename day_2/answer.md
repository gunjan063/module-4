Node.js Architecture
Node.js is built on an event-driven, non-blocking architecture that allows it to handle multiple requests efficiently.

Main parts of Node.js architecture:
JavaScript Engine (V8)
Node.js Core APIs
Native Bindings
Event Loop
libuv
JavaScript Engine (V8)
V8 is Google’s JavaScript engine.
It converts JavaScript code into machine code.
This allows JavaScript to run very fast.
Node.js uses V8 to execute JavaScript outside the browser.
Node.js Core APIs
Core APIs are built-in modules provided by Node.js.
Examples: fs, http, path, events.
They allow developers to interact with the file system, network, and OS.
These APIs internally use native code and libuv.
Native Bindings
Native bindings connect JavaScript code with C/C++ code.
They allow Node.js to use low-level system features.
Used when performance or OS-level access is required.
Event Loop
The Event Loop handles asynchronous operations in Node.js.
It continuously checks for pending tasks and executes callbacks.
This allows Node.js to be non-blocking and handle many requests at once.

What is libuv?      
libuv is a C library used by Node.js.
It handles asynchronous operations and OS-level tasks.
Why Node.js needs libuv
JavaScript alone cannot handle low-level system tasks.
libuv provides non-blocking I/O and event handling.
Responsibilities of libuv
File system operations
Network operations
Timers
Event loop management
Thread pool management
Thread Pool
What is a thread pool?
A thread pool is a group of background threads.
It is used to perform heavy or blocking tasks.
Why Node.js uses a thread pool
To avoid blocking the main event loop.
To improve performance for slow operations.
Operations handled by the thread pool
File system operations (fs)
Cryptography
DNS lookups
Compression Worker Threads
What are worker threads?
Worker threads allow running JavaScript in parallel threads.
Each worker has its own event loop.

Why are worker threads needed?
For CPU-intensive tasks.
To prevent blocking the main thread.
Difference between thread pool and worker threads
Thread Pool:
Used internally by Node.js for background tasks.
Worker Threads:
Used by developers to run parallel JavaScript code.