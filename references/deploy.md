---
type: Reference
title: 部署指南
description: Minikube 本地开发部署和 Rancher K8s 生产部署方案
tags: [deploy, minikube, k8s, rancher, reference]
timestamp: 2026-06-25T00:00:00Z
---

helloIm 目前运行在 Minikube 本地集群，生产环境计划迁移至 Rancher K8s。

## 本地开发（Minikube）

所有 helloIm 服务 + ZK + Kafka + Redis + MySQL 运行在单节点 Minikube 中。

### 启动

```bash
cd deploy-dev && sh start.sh   # 启动中间件（docker-compose）
# 在 IDEA 中逐个启动 9 个 Spring Boot 服务
```

### 中间件

```yaml
# deploy-dev/docker-compose.yml
zookeeper: bitnami/zookeeper:3.8 → port 2181
kafka:     bitnami/kafka:2.8.0  → port 9092
mysql:     mysql:8.0             → port 3306 (root/root)
redis:     redis:7               → port 6379
```

## 生产环境（Rancher K8s 计划中）

```
Windows 64GB → VirtualBox → Ubuntu 24.04 VM (8C16G/100G) → Docker → Rancher → K8s → helloIm
```

资源预估：
- Rancher: ~1.5 GB
- K8s 系统组件: ~2 GB
- helloIm 服务: ~8 GB
- 总计: ~14 GB / 16 GB

## 引用

[1] [helloIm 项目记忆 - Minikube / `Rancher`](https://github.com/xuning888/helloIM)
[2] [helloIm README](https://github.com/xuning888/helloIM)
