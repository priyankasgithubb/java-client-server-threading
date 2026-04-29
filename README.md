# Java Client-Server System (Threading Models)

This project demonstrates different server architectures using Java socket programming, including single-threaded, multithreaded, and thread pool implementations. It also analyzes their performance under concurrent load using Apache JMeter.

## Features

* Single-threaded server implementation
* Multithreaded server (thread-per-client)
* Thread pool-based server using ExecutorService
* Concurrent client simulation
* Performance testing using Apache JMeter

* ## Tech Stack

* Java (Socket Programming)
* Multithreading
* ExecutorService (Thread Pool)
* Apache JMeter (Load Testing)

* Load Testing (Apache JMeter)
Configuration:
Threads (Users): 200
Ramp-up Period: 10 seconds
Protocol: TCP Sampler
Multiple test runs performed for consistency

Results Summary

| Approach        | Avg Response Time| Throughput | Error Rate|
|-----------------|------------------|------------|-----------|
| Single-threaded | ~1 ms            | ~20/sec    | 0%        |
| Multi-threaded  | ~2 ms            | Higher     | 0%        |
| Thread Pool     | ~1–2 ms          | Stable     | 0%        |

### Single-threaded Performance

<img width="1432" height="623" alt="image" src="https://github.com/user-attachments/assets/9c342ba5-fe8a-4402-a012-7c8ff26fa907" />

### Multi-threaded Performance

<img width="1434" height="698" alt="image" src="https://github.com/user-attachments/assets/6de17c08-d5db-499b-b43c-27a545649774" />

### Thread-Pool Performance

<img width="1430" height="837" alt="image" src="https://github.com/user-attachments/assets/d2589171-b39b-4eea-9a64-624f845b9530" />

* Important Observation

The response time across all implementations appears similar because:

The server performs minimal processing
Each request only sends a small response

In real-world systems, heavier workloads would show:

Single-threaded → slow
Multi-threaded → faster but unstable at scale
Thread Pool → best balance of performance and stability

This project demonstrates how concurrency models directly impact server performance.
While multi-threading improves responsiveness, thread pools provide the most efficient and scalable solution in real-world applications.




