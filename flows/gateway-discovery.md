---
type: DataFlow
title: 网关发现
description: ZooKeeper 临时节点注册 + PathChildrenCache 监听 + HTTP 按需拉取连接数
tags: [gateway, discovery, zookeeper, flow]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 基于 ZooKeeper 临时节点实现网关注册、发现和健康检查。Gateway 宕机时 ZK 自动清理临时节点，触发 PathChildrenCache 事件通知所有消费者。

## 注册流程

```
[Gateway 启动]
  │
  ├─ 1. 创建 ZK 临时节点
  │     /helloim/internal/gateways/{ip:servPort}
  │     内容: GatewayInfo JSON {
  │       state: "SERVING",
  │       host: "192.168.1.10",
  │       connections: 0,
  │       maxConnections: 10000,
  │       webPort: 8081,
  │       servPort: 9300
  │     }
  │
  ├─ 2. 健康上报（心跳）
  │     持续更新连接数（非写入 ZK，通过 HTTP 暴露）
  │
  └─ 3. ZK 重连 → 自动重新注册
       @PreDestroy → state=OFFLINE → 移除临时节点
```

## 发现流程

```
[GatewayDiscoveryService]
  │
  ├─ PathChildrenCache 监听 /helloim/internal/gateways 子节点变化
  │    ├─ CHILD_ADDED    → 加入本地 ConcurrentMap
  │    ├─ CHILD_REMOVED  → 从 Map 移除
  │    └─ CHILD_UPDATED  → 更新 Map
  │
  └─ 提供可用网关列表：
       filter(state == SERVING) → 返回可用网关
```

## 健康检查

```
[GatewayHealthChecker]
  │
  └─ 定时任务（60s 间隔）：
       for each gateway in 可用列表:
         HTTP GET http://{host}:{webPort}/manage/connections
         成功 → 更新本地连接数缓存
         失败 → 跳过该网关（不影响整体）
```

## 地址映射

```
[AddressMappingConfigWatcher]
  │
  ├─ 监听 ZK /helloim/internal/config/address-mapping
  ├─ 维护内网 ↔ 外网地址转换规则
  └─ 支持热加载（无需重启）
```

## 设计要点

- **临时节点**：Gateway 宕机 → ZK 自动清理 → 无需人工干预
- **连接数不写 ZK**：高频变化数据通过 HTTP 按需拉取，避免 ZK 写压力
- **PathChildrenCache**：本地缓存 + 事件驱动更新，无轮询开销
- **单网关失败不影响整体**：健康检查跳过故障节点，使用方自行 fallback

## 运维 API

```
ops 模块 GatewayController:
  GET  /gateway/list      → 所有网关列表
  GET  /gateway/detail    → 网关详情（连接数、状态）
  POST /gateway/status    → 变更网关状态（SERVING/DRAINING/OFFLINE）
```

## 引用

[1] [helloIm 项目记忆 - 网关服务发现](https://github.com/xuning888/helloIM)
[2] [Gateway Service](services/gateway/overview.md)
[3] [网关发现设计决策](decisions/gateway-discovery-design.md)
