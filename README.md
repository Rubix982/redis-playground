# Redis Playground

A structured environment for exploring Redis at a deep level—memory, persistence, replication, commands, edge cases, and performance quirks. Designed as a "tech dojo" to uncover behaviors that most engineers never notice.

> TODO: This repository is just in place, like the [elasticsearch-playground](https://github.com/Rubix982/elasticsearch-playground/tree/main), or the [postgres-playground](https://github.com/Rubix982/postgres-playground) repository. This one is specifically for Redis that will be developed as time goes on.

## 🔬 Experiment Scenarios

| Scenario                                  | Concepts Covered                                               |
| ----------------------------------------- | -------------------------------------------------------------- |
| Key Eviction Under Memory Pressure        | Maxmemory policies, LRU/LFU, memory fragmentation              |
| Large Hash vs Many Small Keys             | Memory usage, access patterns, CPU trade-offs                  |
| Persisted vs Volatile Data                | RDB snapshots, AOF, durability guarantees, crash recovery      |
| Pub/Sub Message Ordering & Latency        | Channels, blocking behavior, subscription patterns             |
| Streams & Consumer Groups                 | Stream persistence, offsets, pending entries, backlog          |
| Lua Scripting & Transactions              | Atomicity, EVAL vs MULTI/EXEC, side effects                    |
| Expire, TTL, & Keyspace Events            | Eviction callbacks, key notifications, pub/sub interactions    |
| Cluster Slot Allocation & Rebalancing     | Sharding, resharding, hash slots, failover behavior            |
| Replica Lag & Failover Simulation         | Replication, asynchronous writes, master promotion             |
| Pipeline vs Non-Pipeline Commands         | Network latency, batching, throughput optimization             |
| Redis Modules Exploration                 | RediSearch, RedisJSON, RedisGraph, module internals            |
| Bitfield & HyperLogLog Edge Cases         | Approximate data structures, precision, memory trade-offs      |
| Lua Script Performance Under Load         | CPU cost, blocking vs non-blocking operations                  |
| Connection Saturation & Client Limits     | maxclients, timeout behavior, connection pool design           |
| Key Expiration Race Conditions            | TTL edge cases, cleanup delays, eviction priority              |
| Snapshot Corruption & Recovery            | RDB file tampering, crash scenarios, fsync tuning              |
| Slowlog Analysis                          | Detecting bottlenecks, command profiling, latency tracking     |
| Pub/Sub vs Streams Under High Concurrency | Delivery guarantees, ordering, backpressure                    |
| Cluster Node Failure & Slot Migration     | HA behavior, data rebalancing, failover testing                |
| Sentinel Failover Behavior                | Leader election, quorum, automatic failover                    |
| LRU vs LFU Policy Trade-offs              | Hot key behavior, eviction strategy, performance impact        |
| Memory Fragmentation Diagnostics          | jemalloc metrics, fragmentation ratio, tuning                  |
| Backup & Restore Edge Cases               | RDB/AOF recovery, partial restore, version incompatibility     |
| Multi-Key Atomic Operations               | Transactions, WATCH/MULTI/EXEC, race conditions                |
| Nested Data Structures                    | Hashes of sets, lists in hashes, memory and access patterns    |
| Security Misconfigurations                | Unauthenticated access, ACLs, TLS, brute-force testing         |
| Latency Benchmarking & Stress Testing     | Redis-benchmark, custom load, network partition simulations    |
| Expiry & Eviction Interactions            | TTL collision with eviction, keyspace notifications            |
| Cross-Region Replication Simulation       | WAN latency, replica consistency, eventual consistency testing |
| Debugging Unexpected Behavior             | CLI tricks, MONITOR, LOGGING, redis-cli exploration            |

## 💡 Learning Strategy

1. **📌 Contextual Framing**  
   Model Redis behaviors in realistic scenarios. Include trade-offs, performance bottlenecks, and failure modes.

2. **🧱 Minimal Playground Setup**  
   Use Docker Compose or single-node clusters. Include RDB/AOF, Sentinel, and cluster nodes. Keep environment reproducible.

3. **🧨 Experimentation / Trigger Point**  
   Define what you are testing: memory limits, replication lag, failover, script behavior, pub/sub guarantees, etc.

4. **🔬 Observations & Diagnostics**  
   Record logs, latency metrics, memory stats (`INFO MEMORY`), slowlog output, and command traces.

5. **📉 Retrospective**  
   Analyze root causes: why did eviction happen, why did replication lag occur, why did a script block?

6. **🛠️ Remediation & Optimization**  
   Explore config tuning, command patterns, data structures selection, replication strategies, and clustering improvements.

7. **🔐 Hardening & Best Practices**  
   Authentication, ACLs, network isolation, persistence configuration, backup strategies, and monitoring.

## 📚 Resources

- [Official Redis Documentation](https://redis.io/documentation)
- [Redis Commands Reference](https://redis.io/commands)
- [Redis Modules](https://redis.io/modules)
- [Redis Cluster Tutorial](https://redis.io/docs/manual/scaling/)
- [Redis Performance & Memory Optimization Guide](https://redis.io/docs/manual/memory/)
- [Redis Sentinel](https://redis.io/docs/manual/sentinel/)
- [Redis Streams](https://redis.io/docs/data-types/streams/)
