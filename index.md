# 领域知识（Domain）

- [Chat](domain/entities/chat.md) - 会话载体，C2C/C2G 的统一视图，承载消息列表和元数据
- [Group](domain/entities/group.md) - 群组实体，成员管理与群内操作的控制面
- [Message](domain/entities/message.md) - 消息实体，IM 系统中传输的最小信息单元
- [Session](domain/entities/session.md) - 用户会话路由表，记录用户当前连接的网关信息
- [User](domain/entities/user.md) - 用户实体，IM 系统中最基础的参与主体

# 业务概念（Business Concepts）

- [Chat Type](domain/concepts/chat-type.md) - C2C 单聊与 C2G 群聊的定义和差异
- [Server Sequence](domain/concepts/server-seq.md) - 服务端全局递增消息序号，保证会话内消息有序
- [Sharding](domain/concepts/sharding.md) - 数据分片策略，C2C 双分片查询、C2G 单分片查询

# 服务（Services）

- [Gateway](services/gateway/) - TCP 长连接网关，帧解析、协议适配、飞行队列重试
- [Dispatch](services/dispatch/) - 指令路由服务，clientSeq 去重、Kafka 分区路由
- [Chatlist](services/chatlist/) - 会话列表服务，管理用户聊天列表
- [Session](services/session/) - 用户路由表服务，记录在线状态和网关位置
- [Message](services/message/) - 消息逻辑服务，消息持久化与离线存储
- [Delivery](services/delivery/) - 消息分发服务，查询路由表并投递到目标网关
- [Store](services/store/) - 消息存储服务，分离存储逻辑与业务逻辑
- [WebApi](services/webapi/) - HTTP API 服务，向外暴露 IM 功能接口
- [User](services/user/) - 用户管理服务，管理用户信息和社交关系

# 消息流（Flows）

- [C2C 消息流转](flows/c2c-message-flow.md) - 单聊消息完整链路：发送→路由→持久化→投递→ACK
- [离线消息拉取](flows/offline-message-flow.md) - Redis ZSet 存储 + MySQL 补洞 + 客户端多拉
- [认证流程](flows/auth-flow.md) - JWT 签发 → TCP AuthCmd → Gateway/Dispatch 链路校验
- [网关发现](flows/gateway-discovery.md) - ZK 临时节点注册 + PathChildrenCache 监听 + HTTP 健康检查

# 基础设施（Infrastructure）

- [Kafka](infrastructure/kafka.md) - 消息队列，按会话分区保证严格有序
- [Redis](infrastructure/redis.md) - Session 路由表 + 离线消息 ZSet + 全局递增序列号
- [MySQL](infrastructure/mysql.md) - 消息持久存储，4 分片，按 from/groupId 分库分表
- [ZooKeeper](infrastructure/zookeeper.md) - 服务发现（网关注册）+ 配置管理（地址映射）

# 设计决策（Decisions）

- [Conn 无状态设计](decisions/conn-stateless.md) - Conn 只负责网络 I/O，重试状态由 RetryManager 独立持有
- [分片策略](decisions/sharding-strategy.md) - C2C 按 msgFrom%4 双分片、C2G 按 groupId%4 单分片
- [Kafka 分区策略](decisions/kafka-partition.md) - Murmur2 哈希保证同会话有序，Delivery BatchPush 减少 RPC
- [网关发现设计](decisions/gateway-discovery-design.md) - ZK 临时节点 + HTTP 按需拉取连接数，不写入高频数据到 ZK

# 外部引用（References）

- [helloImCli](references/helloim-cli.md) - Go 客户端 SDK + TUI + MCP 协议支持
- [部署指南](references/deploy.md) - Minikube 本地开发部署 + Rancher K8s 生产部署
