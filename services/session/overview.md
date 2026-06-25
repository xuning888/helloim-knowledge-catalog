---
type: Service
title: Session
description: 用户路由表服务，管理用户在线状态、网关位置映射、Session TTL
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-session
tags: [session, routing, redis, service]
timestamp: 2026-06-25T00:00:00Z
---

Session 服务维护"用户当前连接到哪个 Gateway"的全局路由表。Delivery 服务通过查询此路由表确定消息投递目标。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8083 | HTTP | Web 管理端点 |
| 28804 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 路由表管理

```
SaveSession:   用户上线 → 写 Redis：key=uid, value=GatewayInfo(host,port,gateType), TTL=24h
MultiGetSession: Delivery 批量查询 → 返回 ImSession 列表 → 定位目标网关
RemoveImSession: 用户断连 → 删除 Redis key
```

### TTL 策略

- Session 默认 TTL = 24 小时
- 每次 `saveSession` 刷新 TTL
- 代码位置：`SessionServiceImpl.java:86`
  ```java
  redisTemplate.opsForValue().set(key, jsonStr, sessionTTL, TimeUnit.SECONDS);
  ```

### 存储选型

- **Redis**：全局路由表，写频繁但数据量 = 在线用户数
- **连接数不写 ZK**：非高频数据，通过 HTTP 按需从各 Gateway 拉取

## gRPC 接口

```protobuf
// api/session/v1/session_service.proto
service SessionService {
  rpc SaveSession(SaveSessionRequest) returns (SaveSessionResponse);
  rpc MultiGetSession(MultiGetImSessionRequest) returns (MultiGetImSessionResponse);
  rpc RemoveImSession(RemoveImSessionRequest) returns (RemoveImSessionResponse);
}
```

## 依赖

- [Redis](infrastructure/redis.md) — Session 路由表存储
- [Gateway](services/gateway/overview.md) — 认证/断连事件来源
- [Delivery](services/delivery/overview.md) — 路由查询的消费方

## 引用

[1] [helloIm 项目记忆 - Session TTL](https://github.com/xuning888/helloIM)
[2] [Session 实体](domain/entities/session.md)
