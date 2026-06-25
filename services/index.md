# 接入层

- [Gateway](gateway/) - TCP 长连接网关，帧解析、协议适配、飞行队列重试

# 路由层

- [Dispatch](dispatch/) - 指令路由服务，clientSeq 去重、Kafka 分区路由

# 逻辑层

- [Chatlist](chatlist/) - 会话列表服务，管理用户聊天列表
- [Session](session/) - 用户路由表服务，记录在线状态和网关位置
- [Message](message/) - 消息逻辑服务，消息持久化与离线存储
- [Delivery](delivery/) - 消息分发服务，查询路由表并投递到目标网关

# 存储层

- [Store](store/) - 消息存储服务，分离存储逻辑与业务逻辑

# 接口层

- [WebApi](webapi/) - HTTP API 服务，向外暴露 IM 功能接口
- [User](user/) - 用户管理服务，管理用户信息和社交关系
