---
type: Infrastructure
title: ZooKeeper
description: 分布式协调服务，用于网关注册/发现和地址映射配置管理
tags: [zookeeper, infrastructure, discovery, config]
timestamp: 2026-06-25T00:00:00Z
---

ZooKeeper 在 helloIm 中承担两项职责：服务发现（网关注册）和配置管理（地址映射）。

## 用途

### 1. 网关注册与发现

```
节点: /helloim/internal/gateways/{ip:servPort} (临时节点)
内容: GatewayInfo JSON
机制: PathChildrenCache 监听子节点变化
```

临时节点特性：Gateway 宕机 → ZK 自动清理 → 所有监听者收到通知。

### 2. 地址映射配置

```
节点: /helloim/internal/config/address-mapping
内容: 内网 ↔ 外网地址转换规则 JSON
机制: AddressMappingConfigWatcher 监听变化，支持热加载
```

## 部署

```yaml
# deploy-dev/docker-compose.yml
zookeeper:
  image: bitnami/zookeeper:3.8
  ports: [2181]
```

## 引用

[1] [helloIm 项目记忆 - 网关服务发现](https://github.com/xuning888/helloIM)
[2] [网关发现流程](flows/gateway-discovery.md)
[3] [网关发现设计决策](decisions/gateway-discovery-design.md)
