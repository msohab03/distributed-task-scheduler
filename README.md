# distributed-task-scheduler
Distributed task scheduler in Go with gRPC, PostgreSQL persistence, worker pools, and dead-letter queues

# Task Queue

A distributed task scheduler built in Go from scratch. Supports concurrent worker 
pools, gRPC job submission, PostgreSQL-backed persistence, exponential backoff 
retries, and dead-letter queues for failed jobs.

## Architecture
Client -> gRPC Server -> Job Dispatcher -> Worker Pool -> PostgreSQL -> Dead-Letter Queue

## Features

- gRPC API for job submission, status polling, and dead-letter inspection
- Configurable goroutine worker pools with graceful shutdown
- PostgreSQL persistence — jobs survive restarts with zero loss
- Exponential backoff retry with configurable max attempts
- Dead-letter queue for jobs that exhaust retries
- Benchmarked with k6 under sustained load

## Stack

Go, gRPC, Protocol Buffers, PostgreSQL, Docker
