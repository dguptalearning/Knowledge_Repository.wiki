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

## Back To Home
[Home](https://github.com/dguptalearning/Knowledge_Repository/wiki)
 