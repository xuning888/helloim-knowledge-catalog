# 架构决策

- [Conn 无状态设计](conn-stateless.md) - Conn 只负责网络 I/O，重试状态由 RetryManager 独立持有
- [分片策略](sharding-strategy.md) - C2C 按 msgFrom%4 双分片、C2G 按 groupId%4 单分片
- [Kafka 分区策略](kafka-partition.md) - Murmur2 哈希保证同会话有序，Delivery BatchPush 减少 RPC
- [网关发现设计](gateway-discovery-design.md) - ZK 临时节点 + HTTP 按需拉取连接数，不写入高频数据到 ZK
