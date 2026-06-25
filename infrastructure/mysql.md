---
type: Infrastructure
title: MySQL
description: 消息持久存储，4 分片按 from/groupId 分库分表，C2C 双分片查询归并排序
tags: [mysql, infrastructure, persistence, sharding]
timestamp: 2026-06-25T00:00:00Z
---

MySQL 是 helloIm 消息的全量持久化存储。通过手动分片（4 数据源）实现水平扩展，Store 服务封装所有分片逻辑。

## 分片配置

| 分片 | Datasource | C2C 写入条件 | C2G 写入条件 |
|------|-----------|-------------|-------------|
| 0 | ds0 | msgFrom % 4 == 0 | groupId % 4 == 0 |
| 1 | ds1 | msgFrom % 4 == 1 | groupId % 4 == 1 |
| 2 | ds2 | msgFrom % 4 == 2 | groupId % 4 == 2 |
| 3 | ds3 | msgFrom % 4 == 3 | groupId % 4 == 3 |

## 查询策略

- **C2C 写入**：单分片（msgFrom%4）
- **C2C 查询**：双分片（A%4 和 B%4）+ `mergeAndLimitMessages` 归并排序
- **C2G 写入**：单分片（groupId%4）
- **C2G 查询**：单分片（groupId%4）

## 表结构

```sql
-- docs/sql/helloim0.sql (每个分片结构相同)
CREATE TABLE im_message (
  msg_id BIGINT PRIMARY KEY,
  msg_from BIGINT,
  msg_to BIGINT,
  chat_type INT,
  group_id BIGINT,
  msg_content TEXT,
  content_type INT,
  server_seq BIGINT,
  send_time BIGINT,
  ...
  UNIQUE KEY uk_msg_id (msg_id),
  KEY idx_server_seq (server_seq)
);
```

## 部署

```yaml
# deploy-dev/docker-compose.yml
mysql:
  image: mysql:8.0
  ports: [3306]
  environment:
    MYSQL_ROOT_PASSWORD: root
```

## 引用

[1] [helloIm 项目记忆 - 数据分片](https://github.com/xuning888/helloIM)
[2] [分片策略决策](decisions/sharding-strategy.md)
[3] [Store Service](services/store/overview.md)
