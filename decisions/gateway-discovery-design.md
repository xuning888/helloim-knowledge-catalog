---
type: ArchitectureDecision
title: 网关发现设计
description: ZK 临时节点注册 + PathChildrenCache 本地缓存 + HTTP 按需拉取连接数
tags: [architecture, gateway, discovery, zookeeper, decision]
timestamp: 2026-06-25T00:00:00Z
---

## 背景

Gateway 需要被 Delivery 服务发现，以便投递下行消息。需要一个可靠的、实时的服务发现机制。

## 决策

**使用 ZooKeeper 临时节点注册 Gateway，PathChildrenCache 本地缓存，HTTP 按需拉取连接数（而非写入 ZK）。**

## 设计要点

### 1. 临时节点而非持久节点

```
临时节点: Gateway 宕机 → ZK 自动删除 → 消费者立即感知
持久节点: Gateway 宕机 → 节点残留 → 需要外部清理机制
```

### 2. PathChildrenCache 而非轮询

```
PathChildrenCache: ZK 事件驱动推送变更 → O(1) 感知
轮询: 定时 GET /gateways → 有延迟 + 无效请求
```

### 3. 连接数走 HTTP 而非 ZK

```
连接数: 高频变化（每秒数百次） → HTTP 按需拉取 → 不增加 ZK 写压
GatewayInfo(host,port,state): 低频变化（启动/停止时） → ZK 持久化
```

### 4. 单网关失败不影响整体

```java
for (Gateway gw : availableGateways) {
    try {
        int conns = httpGet(gw, "/manage/connections");
        updateCache(gw, conns);
    } catch (Exception e) {
        log.warn("Failed to check {}", gw.host());
        // 跳过，不抛异常
    }
}
```

## 地址映射

ZK 同时管理内网↔外网地址转换，支持热加载：

```
ZK: /helloim/internal/config/address-mapping
内容: {"internal": "192.168.1.10:9300", "external": "gw.example.com:9300"}
Delivery 查询时: internal host → external host 映射 → 返回给外部客户端
```

## 引用

[1] [helloIm 项目记忆 - 网关服务发现](https://github.com/xuning888/helloIM)
[2] [网关发现流程](flows/gateway-discovery.md)
[3] [ZooKeeper](infrastructure/zookeeper.md)
