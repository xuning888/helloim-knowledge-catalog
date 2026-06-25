---
type: BusinessEntity
title: Message
description: IM 系统中传输的最小信息单元，包含消息体、发送方、接收方、序列号、时间戳等元数据
tags: [message, domain, c2c, c2g]
timestamp: 2026-06-25T00:00:00Z
---

Message 是 helloIm 的核心实体，代表一次消息发送操作。从客户端发送到服务端持久化，再到投递给接收方，Message 在不同环节携带不同的上下文信息。

## 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `msgId` | int64 | 全局唯一消息 ID（服务端分配） |
| `msgFrom` | int64 | 发送方用户 ID |
| `msgTo` | int64 | 接收方用户 ID（C2C）或群 ID（C2G） |
| `chatType` | int32 | C2C 或 C2G |
| `msgContent` | string | 消息体内容 |
| `contentType` | int32 | 消息内容类型（文本/图片/语音等） |
| `serverSeq` | int64 | 服务端分配的会话内递增序号 |
| `sendTime` | int64 | 客户端发送时间戳 |
| `cmdId` | int32 | TCP 协议命令 ID |

## 生命周期

```
Client.send() → Gateway(帧解析) → Dispatch(去重+路由) → Kafka
  → Message(持久化+离线) → Kafka → Delivery(查路由+投递) → Gateway(TCP写出) → Client.receive()
```

详见 [C2C 消息流转](flows/c2c-message-flow.md)

## 去重机制

三层去重保证消息不重复投递：
1. **Dispatch 层**：`sendUid + clientSeq` 去重
2. **MySQL 层**：`msgId` 唯一约束
3. **客户端层**：`msgId` 本地去重

## Proto 定义

```protobuf
// api/common/v1/message.proto
message ChatMessage {
  int32 chatType = 1;
  int64 chatId = 2;
  int64 msgId = 4;
  int64 msgFrom = 6;
  int64 msgTo = 9;
  int32 msgSeq = 14;
  string msgContent = 15;
  int32 contentType = 16;
  int32 cmdId = 17;
  int64 sendTime = 18;
  int64 serverSeq = 20;
}
```

## 引用

[1] [helloIm 项目记忆 - 消息链路](https://github.com/xuning888/helloIM)
[2] [Server Sequence 概念](concepts/server-seq.md)
