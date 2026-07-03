# ADR 0001: Use SNS+SQS instead of self-managed Kafka

## Status

Accepted

## Context

We need async communication between Orders and consumers (Catalog, Search).
Options considered: self-managed Kafka, AWS MSK, SNS+SQS.

## Decision

Use SNS (fan-out topic) + SQS (per-consumer queue).

## Consequences

- No cluster to operate; pay-per-use; native AWS IAM integration

* Less throughput ceiling than Kafka; no built-in replay/offset semantics
* Acceptable for this project's scale; revisit if throughput requirements
  exceed ~10K msg/s or if event replay becomes a hard requirement
