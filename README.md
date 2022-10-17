# go-event-processor

A Go library for consuming Kafka messages with built-in retry, backoff, and concurrency control. Designed for event-driven services that need reliable message processing with automatic failure recovery.

## Overview

Processing events from Kafka at scale requires careful handling of failures, retries, and consumer lag. This library provides a cron-based consumer that monitors failed messages and retries them with configurable backoff strategies, so transient errors don't require manual intervention.

## Features

- **Automatic retry** — failed messages are retried with exponential backoff
- **Concurrency control** — configurable worker pools for parallel processing
- **Consumer lag monitoring** — track and alert on processing backlog
- **Dead letter handling** — messages that exhaust retries are moved to a DLQ
- **Metrics** — Prometheus-compatible metrics for observability

## Installation

```bash
go get github.com/daniel-mekuria/go-event-processor
```

## Quick Start

```go
import "github.com/daniel-mekuria/go-event-processor/pkg/cronsumer"

consumer := cronsumer.New(cronsumer.Config{
    Brokers: []string{"localhost:9092"},
    Topic:   "events",
    GroupID: "my-service",
    Retry: cronsumer.RetryConfig{
        MaxAttempts: 5,
        Backoff:     cronsumer.ExponentialBackoff,
    },
}, handler)

consumer.Start()
```

See the `examples/` directory for complete working examples.

## Configuration

| Parameter | Description | Default |
|---|---|---|
| `MaxAttempts` | Max retry attempts per message | 3 |
| `Backoff` | Backoff strategy (`exponential`, `linear`) | `exponential` |
| `Concurrency` | Number of worker goroutines | 1 |
| `SessionTimeout` | Kafka consumer session timeout | 30s |

See `backoff-strategy-structure.md` for details on retry timing.

## Development

```bash
make test      # run tests
make lint      # run linters
make build     # build the library
```

## License

See `LICENCE` file.
