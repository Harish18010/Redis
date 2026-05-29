

## Overview
A high-performance, in-memory key-value database built from scratch in C++. This project implements a non-blocking, event-driven architecture to handle concurrent TCP client connections efficiently, inspired by the internal design of Redis. It serves as a practical demonstration of low-level systems programming, networking, and custom data structure implementation.

## Key Features
* **Event-Driven Networking:** Utilizes a single-threaded event loop (`poll()`) for asynchronous, non-blocking I/O, allowing the server to handle multiple concurrent connections without thread-context switching overhead.
* **Custom Data Structures:** Features a progressively resizing hash table that distributes rehashing workloads over time, eliminating latency spikes during peak loads.
* **Advanced Memory Management:** Includes a Time-To-Live (TTL) expiration system backed by a Min-Heap priority queue for O(1) lookup of expiring data.
* **Asynchronous Background Processing:** Employs a custom POSIX thread pool to offload heavy memory deallocation tasks, ensuring the main event loop remains unblocked.
* **Complex Data Types:** Supports standard string key-value pairs as well as sorted sets (implemented via a hybrid AVL Tree and Hash Map for strict O(log N) query performance).

## Technical Stack
* **Language:** C++
* **Networking:** POSIX Sockets, TCP/IP
* **Concurrency:** POSIX Threads (`pthread`), Event Loop (`poll`)
* **Dependencies:** None (Standard C/C++ libraries only)

## Build and Run

**1. Compile the Server**
Ensure you have `g++` installed, then compile the server components:

```bash
g++ -O3 14_server.cpp hashtable.cpp zset.cpp avl.cpp heap.cpp thread_pool.cpp -o redis_server -pthread
```

**2. Compile the Client**

```bash
g++ -O3 client.cpp -o redis_client
```
**3. Run the Application**
Start the server in one terminal:

```bash
./redis_server
```

Run the client in a separate terminal to execute commands:

```bash
./redis_client
```
