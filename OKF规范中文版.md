---
translate by ChatGPT
---
# 开放知识格式（OKF）

**版本 0.1 —— 草案**

OKF 是一种开放的、对人和 Agent 友好的格式，用于表示**知识**——围绕数据和系统的元数据、上下文及经过整理洞察。它被设计为：可由人撰写、可由 Agent 生成、可跨组织交换、可被人和 Agent 共同消费。

这个格式刻意做得极简：一个由 Markdown 文件加 YAML frontmatter 构成的目录。没有 schema 注册中心，没有中央权威，没有必需的工具链。只要你能 `cat` 一个文件，你就能读 OKF；只要你能 `git clone` 一个仓库，你就能分发它。

---

## 1. 动机

AI Agent 的知识表示领域正在快速演进，许多互不兼容的约定正在涌现。OKF 的立场是：知识最好用通用的、成熟的、可广泛访问的格式来表示，这种格式应当是：

- **人类可读**，无需工具
- **Agent 可解析**，无需专有 SDK
- **可在版本控制中 diff**
- **可跨工具、跨组织、跨时间移植**

这个格式只做最低限度的约定。它只标准化了让知识语料库**自描述**所需的最少结构约定——其余全部交给生产者决定。

### 目标

1. 定义一种通用格式，让**富化 Agent** 可以向其中写入
2. 为**消费 Agent** 如何读取和遍历提供指引
3. 促进知识**跨系统和组织交换**
4. 标准化少量**必需**字段，确保内容可被有意义地消费

### 非目标

- 定义固定的概念类型分类体系
- 规定存储、服务或查询基础设施
- 替代领域特定 schema（Avro、Protobuf、OpenAPI 等）—— OKF **引用**它们，而非吞并它们

---

## 2. 术语

- **知识包（Knowledge Bundle）**——一个自包含的、分层的知识文档集合。是分发的基本单元。
- **概念（Concept）**——包中的单个知识单元。表示为一个 Markdown 文档。可以描述一个有形资产（一张表、一个 API），一个抽象概念（一个指标、一个业务流程），或介于两者之间的任何东西。
- **概念 ID（Concept ID）**——概念文件在包内的路径，去掉 `.md` 后缀。例如，`tables/users.md` 的概念 ID 为 `tables/users`。
- **Frontmatter**——Markdown 文件顶部由 `---` 界定的 YAML 元数据块。
- **正文（Body）**——文件中 frontmatter 之后的所有内容。
- **链接（Link）**——从一个概念指向另一个概念的标准 Markdown 链接，用于表达超出隐式父子层级的关系。
- **引用（Citation）**——从概念指向外部来源的链接，用于支撑正文中的论断。

---

## 3. 包结构

一个包是一个 Markdown 文件的目录树。目录结构独立于领域——生产者按所捕捉知识的需要自行组织概念。

```
path/to/bundle/
├── index.md                      # Optional. Directory listing for progressive disclosure.
├── log.md                        # Optional. Chronological history of updates.
├── <concept>.md                  # A concept at the bundle root.
└── <subdirectory>/               # Subdirectories organize concepts into groups.
    ├── index.md
    ├── <concept>.md
    └── <subdirectory>/
        └── …
```

包可以以下列形式分发：

- Git 仓库（推荐——提供历史、归属、diff）
- 目录的 tarball 或 zip 归档
- 更大仓库中的一个子目录

### 3.1 保留文件名

以下文件名在层级任意位置具有既定含义，**不得**用于概念文档：

| 文件名 | 用途 |
|--------|------|
| `index.md` | 目录清单。参见 §6。 |
| `log.md` | 更新历史。参见 §7。 |

所有其他 `.md` 文件均为概念文档。

---

## 4. 概念文档

每个概念是一个 UTF-8 编码的 Markdown 文件。它包含两部分：

1. 一个 **YAML frontmatter 块**，在文件开头由独立成行的 `---` 界定开始，由独立成行的 `---` 界定结束。
2. 一个 **Markdown 正文**，包含自由形式的内容。

### 4.1 Frontmatter

```yaml
---
type: <Type name>                  # REQUIRED
title: <Optional display name>
description: <Optional one-line summary>
resource: <Optional canonical URI for the underlying asset>
tags: [<tag>, <tag>, …]            # Optional
timestamp: <ISO 8601 datetime>     # Optional last-modified time
# … other producer-defined key/value pairs
---
```

**必需字段：**

- `type` ——标识概念种类的短字符串。消费者用于路由、过滤和呈现。示例值：`BigQuery Table`、`BigQuery Dataset`、`API Endpoint`、`Metric`、`Playbook`、`Reference`。

  type 值**不做**中央注册。生产者应当选取描述性的、自解释的值；消费者**必须**对未知类型宽容处理（通常将其视为泛型概念）。

**推荐字段（按优先级排列）：**

- `title` ——人类可读的显示名称。如果省略，消费者可以从文件名推导标题。
- `description` ——概括概念的一句话。用于 `index.md` 生成器、搜索摘要和预览。
- `resource` ——唯一标识概念所描述底层资产的 URI。对于描述抽象概念而非物理资源的概念，可不填。
- `tags` ——用于跨领域分类的短字符串 YAML 列表。
- `timestamp` ——最后一次有意义的变更的 ISO 8601 日期时间。

**扩展：** 生产者可以包含任意额外键。消费者在回写时应当保留未知键，且不应当因存在未识别字段而拒收文档。

### 4.2 正文

正文是标准 Markdown。生产者应当倾向结构化 Markdown——标题、列表、表格、围栏代码块——而非自由散写，因为结构有助于人类阅读和 Agent 检索。

没有必填的正文章节。以下章节标题具有**约定俗成**的含义，适用时应当使用：

| 标题 | 用途 |
|------|------|
| `# Schema` | 资产列/字段的结构化描述。 |
| `# Examples` | 具体使用示例，通常为围栏代码块。 |
| `# Citations` | 支撑正文论断的外部来源。参见 §8。 |

### 4.3 示例：绑定到资源的概念

```markdown
---
type: BigQuery Table
title: Customer Orders
description: 每行代表一个跨所有渠道的已完成客户订单。
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, orders, revenue]
timestamp: 2026-05-28T14:30:00Z
---

# Schema

| Column        | Type      | Description                  |
|---------------|-----------|------------------------------|
| `order_id`    | STRING    | 全局唯一订单标识。              |
| `customer_id` | STRING    | 外键，关联 [customers](/tables/customers.md)。 |
| `total_usd`   | NUMERIC   | 订单总金额（美元）。             |
| `placed_at`   | TIMESTAMP | 客户提交订单的时间。             |

# Joins

通过 `customer_id` 与 [customers](/tables/customers.md) 关联。

# Citations

[1] [BigQuery table schema](https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders)
```

### 4.4 示例：不绑定资源的概念

```markdown
---
type: Playbook
title: 应急响应 — 数据新鲜度告警
description: 排查订单流水线新鲜度告警的步骤。
tags: [oncall, incident]
timestamp: 2026-04-12T09:00:00Z
---

# 触发条件

当 `orders` 落后于预期 SLA 超过 30 分钟时触发新鲜度告警。
参见 [订单表](/tables/orders.md)。

# 步骤

1. 检查 [数据接入任务仪表盘](https://example.com/dash)。
2. …
```

---

## 5. 跨文档链接

概念之间可以通过标准 Markdown 链接相互引用。支持两种形式：

### 5.1 绝对（相对于包的）链接

以 `/` 开头，相对于包根解析。

```markdown
参见 [customers 表](/tables/customers.md) 了解关联键。
```

这是**推荐**形式，因为当文档在其子目录内移动时，链接保持稳定。

### 5.2 相对链接

标准 Markdown 相对路径。

```markdown
参见 [相邻概念](./other.md)。
```

### 5.3 链接语义

从概念 A 到概念 B 的链接断言了一种**关系**。关系的具体类型（父子、引用、关联、依赖等）由周围的正文传达，而非由链接本身传达。构建图视图的消费者通常将所有链接视为无类型关系的有向边。

消费者**必须**容忍断链——链接目标在包中不存在并不表示格式错误；它可能仅仅代表尚未编写的知识。

---

## 6. 索引文件

`index.md` 文件可以出现在任意目录中，包括包根。它枚举目录内容以支持**渐进披露**——让人或 Agent 在打开单个文档之前就能看到可用的内容。

索引文件不含 frontmatter。正文使用一个或多个章节，每个章节将概念归组到一个标题下：

```markdown
# 章节 / 分组标题

* [标题 1](相对路径-1) - 条目 1 的简短描述
* [标题 2](相对路径-2) - 条目 2 的简短描述

# 另一个章节

* [子目录](subdir/) - 子目录的简短描述
```

条目应当包含所链接概念 frontmatter 中的 description。生产者可以自动生成 `index.md`；当索引文件不存在时，消费者可以即时合成一个。

---

## 7. 日志文件（可选）

`log.md` 文件可以出现在层级任意位置，用于记录该范围的变更历史。格式是一个按日期分组的扁平列表，最新在前：

```markdown
# 目录更新日志

## 2026-05-22
* **Update**：为 [客户指标](/tables/customer-metrics.md) 新增 BigQuery 表引用。
* **Creation**：建立了 [Dataplex Playbook](/playbooks/dataplex.md)。

## 2026-05-15
* **Initialization**：创建了基础目录结构。
* **Update**：为根 [index](/index.md) 添加了渐进披露指南。
```

日期标题必须使用 ISO 8601 `YYYY-MM-DD` 格式。日志条目为自由文本；开头的加粗词（`**Update**`、`**Creation**`、`**Deprecation**` 等）是约定，不是要求。

---

## 8. 引用

当概念正文中引用了来自外部材料的论断时，这些来源应当列在文档底部的 `# Citations` 章节下，并按编号排列：

```markdown
# Citations

[1] [BigQuery 公共数据集公告](https://cloud.google.com/blog/products/data-analytics/...)
[2] [内部数据质量操作手册](https://wiki.acme.internal/data/quality)
```

引用链接可以是绝对 URL、相对于包的路径，或指向 `references/` 子目录中将外部材料作为一等 OKF 概念的路径。

---

## 9. 合规性

一个包**符合** OKF v0.1，当且仅当：

1. 目录树中每个非保留 `.md` 文件包含一个可解析的 YAML frontmatter 块。
2. 每个 frontmatter 块包含一个非空的 `type` 字段。
3. 每个保留文件名（`index.md`、`log.md`）如果存在，分别遵循 §6 和 §7 所述结构。

消费者应当将所有其他约束视为软性指引。具体而言，消费者**不得**因以下原因拒收一个包：

- 缺少可选 frontmatter 字段
- 未知的 `type` 值
- 未知的额外 frontmatter 键
- 断开的跨文档链接
- 缺少 `index.md` 文件

这种宽容消费模型是刻意设计的：OKF 旨在随着包的成长、重构以及被 Agent 部分生成的过程中始终保持可用。

---

## 10. 与其他格式的关系

OKF 刻意贴近几种已有模式：

- **LLM "Wiki" 仓库**——使用 Markdown + frontmatter 作为 Agent 可读知识库
- **个人知识工具**（如 Obsidian 和 Notion）——使用分层 Markdown 加跨文档链接
- **"元数据即代码"** 方法——将目录元数据与源代码存放在一起，而非存放在独立注册中心

OKF 的区别主要在于它被**规范化**了——将互操作所需的最少规则确定下来，而不规定工具。

---

## 11. 版本管理

本文档指定 OKF 版本 **0.1**。未来修订将采用 `<主版本>.<次版本>` 形式：

- **次版本**升级引入向后兼容的新增内容（新的可选字段、新的约定章节标题）
- **主版本**升级可能做出破坏性变更（重命名必填字段、修改保留文件名）

包可以在包根 `index.md` 的 frontmatter 块中包含 `okf_version: "0.1"` 来声明其目标 OKF 版本（这是 `index.md` 中唯一允许出现 frontmatter 的位置）。不理解所声明版本的消费者应当尝试尽力消费，而非拒绝该包。

---

## 附录 A —— 最小示例包

```
my_bundle/
├── index.md
├── datasets/
│   ├── index.md
│   └── sales.md
└── tables/
    ├── index.md
    ├── orders.md
    └── customers.md
```

`datasets/sales.md`：

```markdown
---
type: BigQuery Dataset
title: Sales
description: 零售业务的所有销售相关表。
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales
tags: [sales]
timestamp: 2026-05-28T00:00:00Z
---

Sales 数据集包含事务表，包括 [orders](/tables/orders.md) 和 [customers](/tables/customers.md)。
```

`tables/orders.md`：

```markdown
---
type: BigQuery Table
title: Orders
description: 每行代表一个已完成的客户订单。
resource: https://console.cloud.google.com/bigquery?p=acme&d=sales&t=orders
tags: [sales, orders]
timestamp: 2026-05-28T00:00:00Z
---

# Schema

| Column        | Type      | Description                  |
|---------------|-----------|------------------------------|
| `order_id`    | STRING    | 唯一订单标识。                  |
| `customer_id` | STRING    | 外键，关联 [customers](/tables/customers.md)。 |
| `total_usd`   | NUMERIC   | 订单总金额（美元）。             |

属于 [sales 数据集](/datasets/sales.md)。
```
