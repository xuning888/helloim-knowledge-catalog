---
type: BusinessEntity
title: Session
description: 用户会话路由表，记录用户当前连接的网关信息，三层含义共存
tags: [session, domain, routing]
timestamp: 2026-06-25T00:00:00Z
---

Session 在 helloIm 中有三层含义，这是经过 [Domain Grilling 审查](decisions/) 后确认的设计，保持现状不拆分。

## 三层含义

| 层次 | 范围 | 存储 | 内容 |
|------|------|------|------|
| **① Gateway 本地** | 单个 Gateway 进程内存 | `ConcurrentMap` | Conn → User 的绑定关系 |
| **② Redis 路由表** | 全局 | Redis，TTL 24h | 用户 → 网关的映射（`SessionServiceImpl`） |
| **③ Proto 结构** | 序列化传输 | 无持久化 | `ImSession` protobuf 消息（gRPC 传输载体） |

## 关键属性（Proto 层）

```protobuf
message ImSession {
  string sessionId = 1;     // 唯一会话 ID
  Endpoint endpoint = 2;    // 网关地址（host + port + gateType）
  GateUser gateUser = 3;    // 用户标识（uid + userType + sessionId）
}
```

## 生命周期

```
1. 客户端 TCP 连接 Gateway
2. Gateway 发送 AuthCmd → Dispatch → Session 服务验证
3. Session 服务写 Redis：key = uid, value = GatewayInfo, TTL = 24h
4. 每次消息交互刷新 TTL
5. 断连 → Gateway 通知 Session 服务移除
```

## TTL 策略

- Redis Session TTL 为 24 小时
- 每次 `saveSession` 刷新 TTL
- 代码位置：`SessionServiceImpl.java:86`

## 引用

[1] [helloIm 项目记忆 - Session TTL](https://github.com/xuning888/helloIM)
[2] [Session Service](services/session/overview.md)
