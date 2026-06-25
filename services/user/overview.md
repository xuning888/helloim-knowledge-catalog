---
type: Service
title: User
description: 用户管理服务，管理用户信息、社交关系，也可作为 IM 中台时注册其他业务系统的用户
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-user
tags: [user, service]
timestamp: 2026-06-25T00:00:00Z
---

User 服务管理 IM 系统的用户基础数据。在作为 IM 消息中台集成到其他业务系统时，也负责接收和注册外部用户。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8088 | HTTP | Web 管理端点 |
| 28808 | Dubbo/gRPC | 服务间通信 |

## gRPC 接口

```protobuf
// api/user/v1/user_service.proto
service UserService {
  rpc GetAllUser(GetAllUserRequest) returns (GetAllUserResponse);
}
```

## 当前状态

基础用户管理已实现，社交关系和扩展功能待开发。

## 依赖

- [MySQL](infrastructure/mysql.md) — 用户数据存储

## 引用

[1] [helloIm README](https://github.com/xuning888/helloIM)
[2] [User 实体](domain/entities/user.md)
