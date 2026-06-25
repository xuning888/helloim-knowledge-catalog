---
type: DataFlow
title: 认证流程
description: JWT 签发 → TCP AuthCmd → Gateway/Dispatch/Session 链路校验
tags: [auth, jwt, security, flow]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 的认证链路跨越 Web 和 TCP 两个通道：WebApi 签发 JWT Token，客户端通过 TCP AuthCmd 携带 Token 完成身份验证。

## 认证流程

```
1. WebApi 签发 Token
   [Web 前端] → WebApi /auth/login
     → 验证用户名/密码
     → 签发 JWT（包含 uid, userType, 过期时间）
     → 返回 Token 给客户端

2. TCP 连接认证
   [Client] ──TCP connect──▶ [Gateway]
     → 连接建立（Conn 创建，但未绑定用户）
     → Client 发送 AuthCmd { token, sessionId }
     → Gateway 解析 AuthCmd
     → gRPC 调用 Dispatch.UpMsgService.Auth()
       → Session 服务校验 Token
       → 校验通过 → Redis 写 Session 路由表
       → 校验失败 → 断开连接

3. 后续请求
   每次 UpMessage 携带 GateUser 信息（已认证）
   Dispatch 不再重复校验 Token
```

## 当前状态

⚠️ Token 校验逻辑为占位实现，需要完善：

- 代码位置：`UpMessageServiceImpl.java:51`
- 当前行为：接收任何 Token
- 待实施：JWT 签名验证 + 过期检查 + 吊销列表

## 安全考虑

- JWT 密钥管理：WebApi 签发，Gateway/Dispatch 持有公钥验证
- Token 过期：客户端检测 401 → 断开重连 → 重新获取 Token
- 会话劫持防护：Token 与 TCP 连接绑定，重连需重新认证

## 引用

[1] [helloIm 项目记忆 - Auth 认证](https://github.com/xuning888/helloIM)
[2] [Gateway Service](services/gateway/overview.md)
[3] [Session Service](services/session/overview.md)
