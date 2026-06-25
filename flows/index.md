# 消息流

- [C2C 消息流转](c2c-message-flow.md) - 单聊消息完整链路：发送→路由→持久化→投递→ACK
- [离线消息拉取](offline-message-flow.md) - Redis ZSet 热数据 + MySQL 冷数据 + serverSeq 补洞策略
- [认证流程](auth-flow.md) - JWT 签发 → TCP AuthCmd → Gateway/Dispatch/Session 链路校验
- [网关发现](gateway-discovery.md) - ZK 临时节点注册 + PathChildrenCache 监听 + HTTP 健康检查
