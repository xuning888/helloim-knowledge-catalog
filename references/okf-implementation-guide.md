---
type: Reference
title: OKF 项目实施手册
description: 基于 helloIm 知识库的完整 OKF Bundle 实施模板，包含目录结构、Type 约定、文档模板和命名规范
tags: [meta, guide, okf, template]
timestamp: 2026-06-25T00:00:00Z
---

本手册基于 OKF v0.1 规范，以 helloIm 项目知识库为实例，提供在新项目中实施 OKF 知识库的完整模板。

---

# 一、目录结构

```
<project>-knowledge-catalog/
├── index.md                          # 根索引（无 frontmatter）
├── log.md                            # 变更日志（无 frontmatter）
│
├── domain/                           # 业务知识层
│   ├── index.md                      # 子目录索引
│   ├── entities/                     # 业务实体（名词、有状态）
│   │   ├── index.md
│   │   ├── <entity>.md               # type: BusinessEntity
│   │   └── ...
│   └── concepts/                     # 业务概念（抽象、无状态）
│       ├── index.md
│       ├── <concept>.md              # type: BusinessConcept
│       └── ...
│
├── services/                         # 技术知识层 — 服务
│   ├── index.md
│   └── <service-name>/
│       ├── overview.md               # type: Service（服务唯一概念文档）
│       └── api/                      # （可选）API 端点子文档
│           ├── <endpoint>.md         # type: APIEndpoint
│           └── ...
│
├── flows/                            # 技术知识层 — 交互/流程
│   ├── index.md
│   ├── <flow-name>.md               # type: DataFlow
│   └── ...
│
├── infrastructure/                   # 基础设施
│   ├── index.md
│   ├── <component>.md               # type: Infrastructure
│   └── ...
│
├── decisions/                        # 设计决策
│   ├── index.md
│   ├── <decision-slug>.md           # type: ArchitectureDecision
│   └── ...
│
└── references/                       # 外部引用 / 元文档
    ├── index.md
    ├── type-registry.md             # type: Reference — type 含义声明
    ├── <external-ref>.md            # type: Reference
    └── ...
```

## 目录规则

| 规则 | 说明 |
|------|------|
| 目录命名 | 小写英文，用 `-` 连接（如 `user-service`） |
| 目录语义 | `domain/entities/` 是"是什么"，`concepts/` 是"怎么理解"，`services/` 是"怎么做"，`flows/` 是"怎么走"，`decisions/` 是"为什么"，`infrastructure/` 是"靠什么" |
| 概念文档文件名 | 与概念一致的小写 slug，如 `conn-stateless.md`、`kafka-partition.md` |
| 保留文件名 | `index.md`（目录清单）、`log.md`（变更日志）——**不得**用作概念文档 |

---

# 二、文件类型定义

OKF 中只有三种文件身份：

| 文件类型 | frontmatter | 出现在哪 | 规范章节 |
|---------|------------|---------|---------|
| **概念文档** | 必须有（含 `type`） | 任意目录 | SPEC §4 |
| **`index.md`** | 禁止（根 index.md 仅允许 `okf_version`） | 任意目录 | SPEC §6 |
| **`log.md`** | 禁止 | 任意目录 | SPEC §7 |

---

# 三、自定义 Type 约定

OKF 不注册 type 值，但项目内部应有约定。建议在 `references/type-registry.md` 声明。

## 本 Bundle 使用的 type

| type | 含义 | 适用场景 | frontmatter 特有字段 |
|------|------|---------|-------------------|
| `BusinessEntity` | 业务实体 — 有名词、有状态、有唯一标识 | 领域模型中的核心对象 | — |
| `BusinessConcept` | 业务概念 — 抽象规则、机制、策略 | 跨实体的通用概念 | — |
| `Service` | 微服务 — 独立部署的运行单元 | 项目的每个服务模块 | `resource`（指向代码仓库） |
| `APIEndpoint` | API 端点 — 单个 HTTP/gRPC 接口 | 服务的子文档 | `resource` |
| `DataFlow` | 数据/消息流 — 跨服务的交互链路 | 消息流程、请求链路 | — |
| `Infrastructure` | 基础设施 — 中间件、数据库、配置中心 | 依赖的中间件 | — |
| `ArchitectureDecision` | 架构决策记录 — 为什么这么做 | 重要技术决策 | — |
| `Reference` | 外部引用 — 不直接属于本项目的知识 | 客户端、部署、指南 | `resource`（指向外部 URL） |

---

# 四、每种 Type 的文档模板

## 4.1 BusinessEntity（业务实体）

```markdown
---
type: BusinessEntity
title: <Entity 英文名>
description: <一句话 — 这个实体是什么，在系统中扮演什么角色>
tags: [<核心标签1>, <核心标签2>, domain]
timestamp: <ISO 8601>
---

<Entity> 是 <项目名> 中 <一句话定义>。

## 核心规则

- <关键规则1>
- <关键规则2>

## 关键属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `<field>` | `<type>` | `<说明>` |

## 相关概念

- <Entity> 通过 [<Concept>](路径) 实现 <功能>
- <跨文档链接>

## 数据/代码位置

- 分片策略：<说明>，详见 [<决策>](路径)
- 代码位置：`<类名/文件名>`

## Proto/接口定义

```<语言>
// <文件路径>
<代码>
```

## 引用

[1] [来源标题](URL)
```

**正文章节约定**：
1. 开头一段 prose 定义
2. `## 核心规则` — 不可违背的约束
3. `## 关键属性` — 表格
4. `## 相关概念` — 跨文档链接
5. `## 数据/代码位置` — 实现关联
6. `## Proto/接口定义` — （如适用）契约
7. `## 引用` — 外部来源

## 4.2 BusinessConcept（业务概念）

```markdown
---
type: BusinessConcept
title: <Concept 英文名>
description: <一句话 — 这个概念解决什么问题>
tags: [<标签>, domain]
timestamp: <ISO 8601>
---

<Concept> 是 <项目> 中 <一句话定义>。

## 机制/原理

<解释这个东西怎么运作>

## 用途

| 场景 | 用法 |
|------|------|
| **<场景>** | <怎么用> |

## 关键约束

- <约束1>
- <约束2>

## 与 <相关概念> 的区别

| | <本概念> | <对比概念> |
|------|-----------|-----------|
| **维度1** | ... | ... |

## 引用

[1] [来源](URL)
```

**正文章节约定**：
1. prose 定义
2. `## 机制/原理` / `## 生成方式` — 运作方式
3. `## 用途` — 表格
4. `## 关键约束` — 限制条件
5. `## 与 X 的区别` — 对比表（如有类似概念）
6. `## 引用`

## 4.3 Service（微服务）

```markdown
---
type: Service
title: <Service Name>
description: <一句话 — 服务职责>
resource: <GitHub/代码仓库 URL>
tags: [<服务名>, <分层标签>, service]
timestamp: <ISO 8601>
---

<Service> 是 <项目> 的 <定位描述>。

## 端口

| 端口 | 协议 | 用途 |
|------|------|------|
| `<port>` | `<protocol>` | `<用途>` |

## 核心职责

### <职责1>

<说明 + 关键代码/流程>

### <职责2>

<说明 + 关键代码/流程>

## 关键架构决策

- <关键决策1>
- <关键决策2>

详见 [<决策文档>](路径)

## gRPC/API 接口

```protobuf
// <文件路径>
service <Name> {
  rpc <Method>(<Request>) returns (<Response>);
}
```

## 依赖

- [<依赖服务1>](路径) — <说明>
- [<基础设施1>](路径) — <说明>

## 引用

[1] [来源](URL)
```

**正文章节约定**：
1. prose 定位
2. `## 端口` — 表格
3. `## 核心职责` — 分段详述
4. `## 关键架构决策` — 列表 + 链接到 decisions/
5. `## gRPC/API 接口` — 代码块
6. `## 依赖` — 链接列表
7. `## 引用`

**关于 `resource` 字段**：Service 必须填 `resource`（代码仓库 URL），因为 Service 描述的是有形资产。

## 4.4 DataFlow（数据流/交互）

```markdown
---
type: DataFlow
title: <流程英文名>
description: <一句话 — 链路从哪到哪、涉及哪些服务>
tags: [<流程类别>, flow]
timestamp: <ISO 8601>
---

<一句话定义这个流程是什么、为什么重要>。

## 完整链路

```
<ASCII 流程图：每个节点 = 服务/组件，用箭头连接>
```

## 各环节职责

| 环节 | 服务 | 关键操作 |
|------|------|---------|
| ① <名称> | <Service> | <做什么> |

## <关键差异维度>

| <类型A> | <值> | <语义> |
|---------|-----|------|

## <其他重要说明>

1. <第一步>
2. <第二步>

## 引用

[1] [来源](URL)
```

**正文章节约定**：
1. prose 定义
2. `## 完整链路` — ASCII 流程图（必须画出来，不可省略）
3. `## 各环节职责` — 表格（每个环节一行）
4. 自定义章节 — 按流程特点补充（投递语义、去重策略等）
5. `## 引用`

## 4.5 Infrastructure（基础设施）

```markdown
---
type: Infrastructure
title: <组件名>
description: <一句话 — 在本项目中承担什么职责>
tags: [<组件名>, infrastructure, <用途标签>]
timestamp: <ISO 8601>
---

<组件名> 在 <项目> 中承担 <职责>。

## 用途

### 1. <用途1>

```
Key:   "<key 模式>"
Value: "<value 格式>"
TTL:   <过期策略>
Ops:   <操作>
```

### 2. <用途2>

| <维度> | <值> |
|------|-----|

## 数据流

```
<哪个服务 → 什么操作 → 什么效果>
```

## 部署

```yaml
# <部署文件路径>
<配置片段>
```

## 引用

[1] [来源](URL)
```

**正文章节约定**：
1. prose 定义
2. `## 用途` — 列出每个用途（key/value/ops 模式）
3. `## 数据流` — 哪些服务如何使用
4. `## 部署` — 配置片段
5. `## 引用`

## 4.6 ArchitectureDecision（架构决策）

```markdown
---
type: ArchitectureDecision
title: <决策标题>
description: <一句话 — 做了什么决策、核心取舍>
tags: [architecture, <领域>, decision]
timestamp: <ISO 8601>
---

## 背景

<为什么需要做这个决策？当时面临什么问题？有什么备选方案？>

## 决策

**<一句话明确陈述决策内容>**

## 架构

```
<ASCII 架构图 — 展示决策后的组件关系>
```

## 理由

- **<理由1>**：<解释>
- **<理由2>**：<解释>

## 后果

- <正面后果>
- <负面后果/代价>
- <未来可能需要做的事>

## 引用

[1] [来源](URL)
```

**正文章节约定**（遵循 ADR 经典结构）：
1. `## 背景` — 为什么
2. `## 决策` — 做了什么（加粗一句话）
3. `## 架构` — （可选）ASCII 图
4. `## 理由` — 为什么选这个
5. `## 后果` — 好处 + 代价 + 待办
6. `## 引用`

## 4.7 Reference（外部引用）

```markdown
---
type: Reference
title: <标题>
description: <一句话>
resource: <外部 URL>
tags: [<标签>, reference]
timestamp: <ISO 8601>
---

<简要描述这个外部资源是什么，和本项目的关系>。

## <相关内容章节>

<自由结构，按需组织>

## 引用

[1] [来源](URL)
```

**正文章节约定**：
- 自由结构，按引用内容的性质决定
- `resource` 字段必填（指向外部资源的规范 URL）
- 末尾应有 `## 引用` 指向原始来源

---

# 五、index.md 模板

## 5.1 根 index.md

```markdown
# <分组标题 1>

- [<Title>](<相对路径>) - <description 摘要>
- [<Title>](<相对路径>) - <description 摘要>

# <分组标题 2>

- [<Title>](<相对路径>) - <description 摘要>

# <分组标题 3>

- [<Subdirectory>](<子目录>/) - <目录简要说明>
```

**规则**：
- 无 frontmatter
- 按 `type` 或逻辑分组组织，用 `# 标题` 分组
- 每个条目格式：`* [Title](link) - description`
- 子目录条目：链接到 `subdir/`（带尾斜杠，可选加 `/index.md`）
- 条目 description 应取自目标文档 frontmatter 的 `description` 字段

## 5.2 子目录 index.md（叶子目录）

```markdown
# <TypeName>

- [<Title>](<file>.md) - <description>
- [<Title>](<file>.md) - <description>
```

**规则**：
- 标题用该目录的 type 名称（如 `# BusinessEntity`）
- 条目链接到同目录下的概念文档
- 无子目录时不需要 `Subdirectories` 分组

## 5.3 子目录 index.md（非叶子目录）

```markdown
# <分组 1>

- [<Subdirectory>](<subdir>/) - <简要说明>

# <分组 2>

- [<Subdirectory>](<subdir>/) - <简要说明>
```

---

# 六、log.md 模板

```markdown
# 知识库更新日志

## YYYY-MM-DD
- **Initialization**: <创建初始结构>
- **Creation**: <新增文档描述>
- **Update**: <更新文档描述>
- **Deprecation**: <废弃文档描述>

## YYYY-MM-DD
- **Update**: <描述>
```

**规则**：
- 无 frontmatter
- 日期标题：ISO 8601 `YYYY-MM-DD`
- 日志条目：`**操作类型**：描述 [链接](路径)`
- 操作类型约定：`Initialization`、`Creation`、`Update`、`Deprecation`
- 最新日期在最前

---

# 七、链接规范

| 场景 | 格式 | 示例 |
|------|------|------|
| **Bundle 内绝对链接（推荐）** | `/目录/文件.md` | `[Gateway](/services/gateway/overview.md)` |
| **Bundle 内相对链接** | `./file.md` 或 `../dir/file.md` | `[Chat](chat.md)` |
| **外部 URL** | 完整 URL | `[GitHub](https://github.com/...)` |
| **子目录链接** | 结尾加 `/` | `[Entities](entities/)` |

**规则**：
- 优先使用 bundle 内绝对链接（以 `/` 开头），因为文档移动时链接更稳定
- 只链接 `list_concepts()` 能发现的概念（不编造链接目标）
- 每个概念每段最多链接一次（不过度链接）
- 不在标题、代码块中放链接

---

# 八、命名规范

| 对象 | 规范 | 示例 |
|------|------|------|
| Bundle 目录 | `<project>-knowledge-catalog` | `helloim-knowledge-catalog` |
| 概念文档文件名 | 小写英文，`-` 连接，语义化 | `conn-stateless.md`、`c2c-message-flow.md` |
| 概念 ID | `目录/文件名`（无 `.md` 后缀） | `services/gateway/overview` |
| 目录 | 小写英文，`-` 连接 | `user-service/`、`domain/entities/` |
| Title（frontmatter） | 英文，大小写按语义 | `Server Sequence`、`Conn 无状态设计` |
| description（frontmatter） | 一句话，中文，含关键信息 | 见各模板 |

---

# 九、新项目实施步骤

1. **创建目录骨架** — 拷贝上述目录结构（空目录 + 根 index.md + log.md）
2. **定义 type 体系** — 写 `references/type-registry.md`，声明本项目使用的 type
3. **写业务实体** — 先写最核心的 3-5 个 entity
4. **写业务概念** — 补充分片、序列号等跨实体抽象
5. **写服务概述** — 每个微服务写一篇 overview
6. **写消息流** — 画出关键链路
7. **写基础设施** — 列出依赖的中间件
8. **写架构决策** — 记录重要的 trade-off
9. **写引用** — 外部资源链接
10. **交叉链接** — 回顾所有文档，在正文中添加跨文档链接

---

# 十、规范合规性检查清单

- [ ] 每个非保留 `.md` 文件有 YAML frontmatter（`---` 起始和结束）
- [ ] 每个 frontmatter 有非空 `type` 字段
- [ ] 根 `index.md` 无 frontmatter（或仅含 `okf_version`）
- [ ] 非根 `index.md` 无 frontmatter
- [ ] `log.md` 无 frontmatter
- [ ] 跨文档链接使用推荐形式（bundle-relative `/path`）
- [ ] description 保持一句话（用于 index.md 生成）
- [ ] timestamp 为 ISO 8601 格式
