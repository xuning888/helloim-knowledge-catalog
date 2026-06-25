---
type: Reference
title: helloImCli
description: Go 语言客户端 SDK，提供 TUI 终端界面和 MCP 协议支持
resource: https://github.com/xuning888/helloIMClient
tags: [client, cli, go, mcp, reference]
timestamp: 2026-06-25T00:00:00Z
---

helloImCli 是 helloIm 的 Go 语言客户端，提供命令行 TUI 界面和 MCP 协议支持。

## 功能

- TCP 长连接（ProtoBuf 私有协议）
- TUI 终端聊天界面
- MCP 协议封装（可被 AI Agent 调用发送消息）
- 心跳保活、自动重连

## 设计

与 Java 服务端共享协议定义（`.proto` 文件），Go 代码由 `protoc` 生成。

```
helloIMClient/
├── internal/
│   ├── proto/         ← ProtoBuf 生成的 Go 代码
│   ├── client/        ← TCP 连接管理
│   └── tui/           ← 终端 UI
├── cmd/               ← CLI 入口
└── mcp/               ← MCP Server 实现
```

## 启动

```bash
go install github.com/xuning888/helloIMClient/cmd/helloimcli@latest
helloimcli --gateway localhost:9300 --uid 1001
```

## 引用

[1] [helloIm README](https://github.com/xuning888/helloIM)
