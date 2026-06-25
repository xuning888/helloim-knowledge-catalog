---
type: Service
title: Chatlist
description: 会话列表服务，管理用户的聊天列表、创建或激活 Chat、获取会话最后消息
resource: https://github.com/xuning888/helloIM/tree/main/helloim-chatlist
tags: [chatlist, chat, service]
timestamp: 2026-06-25T00:00:00Z
---

Chatlist 是会话管理服务，维护每个用户的聊天列表。当前仅完整实现了单聊（C2C）逻辑。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8082 | HTTP | Web 管理端点 |
| 28803 | Dubbo/gRPC | 服务间通信 |

## 核心职责

### 会话创建/激活

```
用户 A 首次给 B 发消息
  → Dispatch 检查 → message 服务处理
  → Chatlist 创建 Chat（如不存在）
  → 返回 Chat 信息（chatId, chatType, serverSeq...）
```

### 会话列表查询

返回用户的所有 Chat，按最后消息时间排序。

### 最后消息维护

每次新消息到达时更新 Chat 的 `lastMessage` 字段，用于会话列表的预览展示。

## gRPC 接口

```protobuf
// api/chat/v1/chat_service.proto
service ChatService {
  rpc serverSeq(ServerSeqRequest) returns (ServerSeqResponse);
  rpc createOrActivateChat(...) returns (...);
  rpc getAllChat(GetAllChatRequest) returns (GetAllChatResponse);
  rpc lastMessage(LastMessageRequest) returns (LastMessageResponse);
  rpc getChat(GetChatRequest) returns (GetChatResponse);
}
```

## 依赖

- [Store](services/store/overview.md) — Chat 持久化
- [Message](services/message/overview.md) — 消息到达时更新最后消息

## 引用

[1] [helloIm README](https://github.com/xuning888/helloIM)
[2] [Chat 实体](domain/entities/chat.md)
