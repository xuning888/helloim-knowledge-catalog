---
type: BusinessEntity
title: Group
description: 群组实体，提供成员管理和群内操作的控制面，被 C2G Chat 引用
tags: [group, c2g, domain]
timestamp: 2026-06-25T00:00:00Z
---

Group 是群聊的控制面实体，管理群成员和群内操作。C2G 类型的 [Chat](chat.md) 以 `chatId=groupId` 的方式引用 Group。

## 核心职责

- **成员管理**：添加/移除群成员、查询成员列表
- **群信息管理**：群名称、群头像、群公告
- **C2G Chat 关联**：当群创建时，自动创建对应的 C2G Chat

## 与 Chat 的关系

```
Group ──(1:1)── Chat (chatType=C2G, chatId=groupId)
```

Chat 负责消息面（发送、接收、存储），Group 负责控制面（成员、权限、设置）。两者通过 `groupId` 关联。

## 当前实现状态

群聊功能部分实现。Proto 中定义了 C2G 协议（`C2GSendRequest` / `C2GPushRequest`），但单聊链路率先完成。

## Proto 定义

```protobuf
// api/common/v1/message.proto
// ChatMessage 中 groupId 字段用于群聊路由
message ChatMessage {
  int64 groupId = 12;
  string groupIdStr = 13;
  ...
}
```

## 引用

[1] [helloIm 项目记忆](https://github.com/xuning888/helloIM)
