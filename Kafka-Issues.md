# Consumer Lag

**Date Logged**: 20/12/2024
**Environment**: Dev  

## Description
Messages pile up in a topic, and consumers are slow to process them.

## Cause
* Slow consumer processing.
* High message volume.
* Insufficient consumer instances.
* Poorly configured offsets.

## Solution
* Optimize consumer logic to reduce processing time.
* Scale up the number of consumer instances in the consumer group.
* Use partitions effectively to distribute the load.
* Tune **max.poll.interval.ms** and **fetch.min.bytes**.

## References
[max-poll-interval-ms](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html#max-poll-interval-ms)

# High Disk Usage on Brokers

**Date Logged**: 20/12/2024
**Environment**: Dev  

## Description
Kafka brokers run out of disk space.

## Cause
* High message volume with large payloads.
* Inefficient log cleanup policies.

## Solution
* Optimize **log.retention.bytes** and **log.retention.hours**.
* Use compression for messages (e.g., gzip, snappy).
* Monitor disk usage with tools like Prometheus and Grafana.

## References
[log-retention-bytes](https://docs.confluent.io/platform/current/installation/configuration/broker-configs.html#log-retention-bytes)

## Back To Home
[Home](https://github.com/dguptalearning/Knowledge_Repository/wiki)
 