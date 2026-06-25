---
type: Service
title: Gateway
description: TCP 长连接网关服务，负责帧解析、协议适配、客户端连接管理和下行消息飞行队列重试
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-gateway
tags: [gateway, tcp, conn, service, core]
timestamp: 2026-06-25T00:00:00Z
---

Gateway 是 helloIm 的接入层服务，所有客户端通过 TCP 长连接与 Gateway 通信。它是整个消息链路的第一跳和最后一跳。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 9300 | TCP（私有 ProtoBuf 协议） | 客户端长连接 |
| 8081 | HTTP | Web 管理端点 |
| 28801 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 帧解析

TCP 字节流 → ProtoBuf 反序列化 → 提取 cmdId → 路由到对应 Handler
- 支持的命令：Echo、Auth、Heartbeat、C2cSend、C2gSend、Send

### Conn 无状态设计

Conn 只负责网络 I/O（read/write/close/isOk），**不持有**重试状态。
```
Conn.read() → 帧解析 → UpCmdEvent → gRPC 发给 Dispatch
Conn.write() ← 下行消息 ← gRPC 来自 Delivery
```

### 飞行队列（Retry）

`RetryManager` 持有 `RetryQueue`（基于二叉堆 `InFlightPqueue`），管理待 ACK 的下行消息：
- 消息入队 → Timer 扫描 → 超时重试 → ACK 或 check-on-use 丢弃
- `processRetry()` 时检查 `conn.isOk()`，失效自动丢弃
- 每个 `uid % N` 分片到 N 个 RetryQueue，减少锁竞争

## 关键架构决策

- Conn 无状态：解耦网络 I/O 与重试逻辑，Conn 可被复用
- Check-on-use：不依赖 Conn 注册 callback，而是重试时主动检查连接有效性
- Pod 重启飞行消息丢失可接受：客户端重连后通过离线消息补偿

详见 [Conn 无状态设计](decisions/conn-stateless.md)

## gRPC 接口

### 对外暴露（被 Dispatch 调用）

```protobuf
// api/gateway/v1/msg_up_service.proto
service UpMsgService {
  rpc Auth(AuthRequest) returns (AuthResponse);
  rpc SendMessage(UpMessageRequest) returns (UpMessageResponse);
  rpc Logout(LogoutRequest) returns (LogoutResponse);
}
```

### 被 Delivery 调用

```protobuf
// api/gateway/v1/down_msg_service.proto
service DownMsgService {
  rpc PushMessage(DownMessageRequest) returns (DownMessageResponse);
  rpc BatchPushMessage(BatchDownMessageRequest) returns (BatchDownMessageResponse);
}
```

## 依赖

- [Dispatch](services/dispatch/overview.md) — 上行消息投递目标
- [Delivery](services/delivery/overview.md) — 下行消息来源
- [ZooKeeper](infrastructure/zookeeper.md) — 服务注册与发现

## 引用

[1] [helloIm 项目记忆 - Gateway 无状态设计](https://github.com/xuning888/helloIM)
[2] [网关发现流程](flows/gateway-discovery.md)
