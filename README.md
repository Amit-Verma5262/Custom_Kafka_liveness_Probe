# Kafka Consumer Health Check (Spring Boot)

A robust Kafka consumer liveness health check based on offset progression, exposed via Spring Boot Actuator.  
It helps detect stuck, stalled, or unhealthy consumers beyond basic connectivity checks.

---

## Overview

Kafka does not provide a native “consumer alive” signal.  
This health check infers consumer health by observing offset movement, which is the most reliable indicator of active consumption.

The health status is exposed via Spring Boot Actuator and can be used by:
- Kubernetes liveness/readiness probes
- Monitoring systems
- Deployment validation during scaling or rollouts

---

## Purpose

This health check ensures that a Kafka consumer is:

- Connected to Kafka
- Actively polling and processing messages
- Not stuck, stalled, or deadlocked
- Handling rebalances gracefully

---

## What It Checks

For each topic partition consumed by the consumer group:

- **Committed Offset**  
  Last offset successfully processed and committed by the consumer

- **Log End Offset (LEO)**  
  Latest offset available in the partition

- **Consumer Lag**  
  lag = logEndOffset - committedOffset

  
---

## How It Works

### High-Level Flow

1. Fetch topic partitions dynamically using AdminClient
2. Retrieve Log End Offsets for each partition
3. Retrieve consumer group committed offsets
4. Compare offsets to determine consumer state:
 - Is it progressing?
 - Is it stuck?
 - Is lag within limits?

---

## Health Decision Logic

### UNHEALTHY when
- Offsets cannot be fetched (Kafka or AdminClient failure)
- Consumer offsets are not progressing
- Consumer lag exceeds the configured threshold

### HEALTHY when
- Consumer offsets are advancing
- Lag is within the acceptable range
- Consumer is temporarily rebalancing

---

## Rebalance-Aware Design

Kafka rebalances can temporarily pause offset progression.

This health check:
- Detects rebalance scenarios
- Does not fail the health status during rebalancing
- Prevents false negatives during:
- Deployments
- Scaling events
- Rolling restarts

---

## Why Offset Progression Matters

Kafka does not expose:
- Consumer heartbeats
- Poll loop status
- Thread liveness

Offset movement reliably indicates:
- Active polling
- Successful message processing
- No deadlocks or infinite loops
- No stuck consumer threads

---

## Technology Stack

- Java
- Spring Boot
- Spring Boot Actuator
- Apache Kafka
- Kafka AdminClient

---

## Use Cases

- Kubernetes liveness and readiness probes
- Production consumer monitoring
- Detecting silent consumer failures
- Safer rolling deployments
- Kafka-heavy microservices

---

## Example Health Response

```json
{
"status": "UP",
"details": {
  "consumerGroup": "order-processing-group",
  "maxLag": 42,
  "partitionsChecked": 6,
  "rebalanceInProgress": false
}
}
