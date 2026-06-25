---
type: Service
title: WebApi
description: HTTP API 服务，将内部 gRPC 服务暴露为 RESTful 接口，供 Web 前端和外部系统调用
resource: https://github.com/xuning888/helloIM/tree/main/helloIm-WebApi
tags: [webapi, http, rest, service]
timestamp: 2026-06-25T00:00:00Z
---

WebApi 是 helloIm 对外暴露的 HTTP 接口层，封装内部 gRPC 调用为 RESTful API。使用 HTTP 协议的原因：灵活、通用、无需客户端 SDK。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| 8087 | HTTP | Web API |
| 28807 | Dubbo/gRPC | 服务间通信 |

## API 端点

### Chat（会话）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/chat/getAllChat` | 获取用户所有会话列表 |
| GET | `/chat/getChat` | 获取单个会话详情 |
| GET | `/chat/lastMessage` | 获取会话最后一条消息 |

### Message（消息）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/message/pullOfflineMsg` | 拉取离线消息（按 serverSeq 范围） |

### User（用户）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/user/allUser` | 获取所有用户列表 |

### 运维

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/index/iplist` | 获取可用服务 IP 列表 |

## 技术约束

按照项目规范：
- **仅使用 GET/POST 方法**（不使用 PUT/DELETE）
- **参数使用 query params 或 request body**（不使用路径参数）
- **统一返回 `RestResult<T>`**，code=0 为成功
- **请求参数使用 DTO 类**（不使用裸 Map）

## 依赖

- 所有内部 gRPC 服务（通过 RPC client 调用）

## 引用

[1] [helloIm 项目记忆 - 规则](https://github.com/xuning888/helloIM)
