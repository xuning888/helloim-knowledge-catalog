---
type: Service
title: Store
description: 消息存储服务，分离存储逻辑与业务逻辑，支持分库分表和未来替换底层 DB
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-store
tags: [store, mysql, sharding, persistence, service]
timestamp: 2026-06-25T00:00:00Z
---

Store 服务将消息存储与业务逻辑完全分离。Message 服务不关心消息如何存储、如何分片——只调用 Store 提供的 gRPC 接口。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8086 | HTTP | Web 管理端点 |
| 28806 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 消息 CRUD

```protobuf
service MsgStoreService {
  rpc SaveMessage(SaveMessageRequest) returns (SaveMessageResponse);
  rpc MaxServerSeq(MaxServerSeqRequest) returns (MaxServerSeqResponse);
  rpc LastMessage(LastMessageRequest) returns (LastMessageResponse);
  rpc SelectMessageByServerSeqs(...) returns (...);
  rpc GetRecentMessages(GetRecentMessagesRequest) returns (GetRecentMessagesResponse);
}
```

### 分片执行

Store 是分片逻辑的唯一执行点：
- C2C：按 `msgFrom % 4` → 对应 datasource 写入
- C2G：按 `groupId % 4` → 对应 datasource 写入
- C2C 查询：双分片查询 + `mergeAndLimitMessages` 归并排序

### 设计意图

业务层（Message）不需要知道：
- 有几个分片
- 分片键是什么
- 如何归并排序

这使得未来替换 MySQL 为其他数据库时，只需修改 Store 服务内部实现。

## 依赖

- [MySQL](infrastructure/mysql.md) — 消息持久化存储

## 引用

[1] [helloIm 项目记忆 - 数据分片](https://github.com/xuning888/helloIM)
[2] [分片策略](decisions/sharding-strategy.md)
