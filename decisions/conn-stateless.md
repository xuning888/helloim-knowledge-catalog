---
type: ArchitectureDecision
title: Conn 无状态设计
description: Conn 只负责网络 I/O，不持有重试状态。所有重试逻辑由 RetryManager/RetryQueue 独立管理
tags: [architecture, conn, gateway, decision]
timestamp: 2026-06-25T00:00:00Z
---

## 背景

Gateway 需要同时管理数千个 TCP 连接和每个连接上的待 ACK 消息重试。初期设计中考虑让 Conn 持有重试队列，但这导致 Conn 职责过重且不可复用。

## 决策

**Conn 只负责网络 I/O（read/write/close/isOk），不持有任何重试状态。所有重试状态由 RetryManager/RetryQueue 独立持有。**

## 架构

```
Conn                     RetryManager
  │                         │
  ├─ read(buf)              ├─ N × RetryQueue（按 uid % N 分片）
  ├─ write(buf)             │   ├─ InFlightPqueue（二叉堆 O(log n)）
  ├─ close()                │   ├─ HashMap<String, RetryMessage>（O(1) 查找）
  └─ isOk() ────────────────┤   └─ ReentrantLock
                             │
                             └─ SystemTimerReaper（周期性触发扫描）
```

## 消息生命周期

```
1. DownMsgService → Conn.write(frame) 写出
2. 同时 → InFlightPqueue.offer(retryMsg, expireTime)
3. SystemTimerReaper 周期性 → processInFlightQueue()
   ├─ poll 堆顶到期消息 → 检查 conn.isOk()（check-on-use）
   ├─ Conn 有效 → 重试 Conn.write（重新激活消息，更新 expireTime）
   └─ Conn 失效 → 丢弃（客户端重连后通过离线消息补偿）
4. 客户端 ACK → HashMap.remove → 堆中标记为已确认
```

## 理由

- **Conn 可复用**：连接池中 Conn 可以被不同的 RetryQueue 使用
- **关注点分离**：网络 I/O 和重试逻辑是两种完全不同的问题
- **Check-on-use 比 callback 更安全**：每次重试时主动检查连接状态，避免 stale callback 导致的内存泄漏
- **Pod 重启容忍**：飞行消息丢失可接受，客户端通过离线消息补偿

## 后果

- RetryManager 需要独立维护 Conn → User 的映射（通过 session 信息）
- 二叉堆 O(log n) 在当前规模足够，未来可能需要时间轮优化（待 Prometheus 指标后再决定）
- 重试消息的 msgKey 设计（connId + uid + seq + cmdId）需要保证 HashMap 查找唯一性

## 引用

[1] [helloIm 项目记忆 - Conn 无状态设计](https://github.com/xuning888/helloIM)
[2] [helloIm 项目记忆 - RetryQueue 当前架构](https://github.com/xuning888/helloIM)
