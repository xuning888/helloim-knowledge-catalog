---
type: BusinessEntity
title: Chat
description: 会话载体，C2C/C2G 的统一视图，承载消息列表和最后消息等元数据
tags: [chat, session, domain]
timestamp: 2026-06-25T00:00:00Z
---

Chat 是 helloIm 中会话的统一抽象。无论是单聊（C2C）还是群聊（C2G），都通过 Chat 概念对外暴露一致的接口。

## 核心规则

- **C2C（单聊）**：`chatId = toUserId`（对方用户 ID 即为会话 ID）
- **C2G（群聊）**：`chatId = groupId`（群组 ID 即为会话 ID）
- 每个 Chat 维护独立的 `serverSeq` 序列，保证同一会话内消息严格有序

## 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `chatId` | int64 | 会话唯一标识 |
| `chatType` | int32 | 会话类型：C2C 或 C2G |
| `lastMessage` | ChatMessage | 最后一条消息的摘要 |
| `serverSeq` | int64 | 当前会话最大服务端序列号 |

## 相关概念

- Chat 的消息通过 [serverSeq](domain/concepts/server-seq.md) 保持有序
- C2C 和 C2G 的类型差异见 [Chat Type](domain/concepts/chat-type.md)
- Chat 的持久化由 [Chat Store Service](services/store/overview.md) 负责

## 数据分片

- C2C 单聊：按 `msgFrom % 4` 分片，查询时需合并两个分片
- C2G 群聊：按 `groupId % 4` 分片，单分片查询

详见 [分片策略](decisions/sharding-strategy.md)

## Proto 定义

```protobuf
// api/common/v1/chat.proto
message ImChat {
  int64 chatId = 1;
  int32 chatType = 2;
  ChatMessage lastMessage = 3;
  int64 serverSeq = 4;
}
```

## 引用

[1] [helloIm 项目记忆 - 领域模型](https://github.com/xuning888/helloIM)
