---
type: BusinessEntity
title: User
description: IM 系统中最基础的参与主体，拥有唯一 userId 和用户类型
tags: [user, domain]
timestamp: 2026-06-25T00:00:00Z
---

User 是 helloIm 的基础实体，所有消息和会话都以 User 为参与主体。

## 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `userId` | int64 | 全局唯一用户 ID |
| `userType` | int32 | 用户类型（当前仅 NORMAL=0） |
| `userName` | string | 用户显示名称 |
| `icon` | string | 头像 URL |
| `mobile` | string | 手机号 |
| `deviceId` | string | 设备标识 |
| `userStatus` | int32 | 用户状态 |

## Proto 定义

```protobuf
// api/common/v1/common.proto
message ImUser {
  int64 userId = 1;
  int32 userType = 2;
  string userName = 3;
  string icon = 4;
  string mobile = 5;
  string deviceId = 6;
  string extra = 7;
  int32 userStatus = 8;
  google.protobuf.Timestamp createdAt = 9;
  google.protobuf.Timestamp updatedAt = 10;
}
```

## 关联服务

- [User Service](services/user/overview.md) 负责用户 CRUD
- [Session](session.md) 以 userId 为键建立路由表
- [Chat](chat.md) 中的 C2C 模式以 userId 标识会话

## 引用

[1] [helloIm 项目记忆](https://github.com/xuning888/helloIM)
