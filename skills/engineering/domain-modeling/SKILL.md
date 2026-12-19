---
name: domain-modeling
description: 构建并打磨项目的领域模型。在讨论代码库术语、编写或编辑 GLOSSARY.md、或记录或编辑 ADR 时使用。

---

# 领域建模

在设计过程中主动构建并打磨项目的领域模型。这是一项*主动*的实践：质疑术语、构想边缘场景、在概念成型的那一刻记录下术语表与决策。（仅仅为了查词而*阅读* `GLOSSARY.md` 不属于这项技能：那是任何技能都能做到的单行习惯。这项技能用于*改变*模型，而非仅消费模型。)

## 文件结构

大多数代码库只有一个[有界上下文](https://martinfowler.com/bliki/BoundedContext.html)，符合 DDD 的定义：

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

如果根目录下存在 `GLOSSARY-MAP.md`，说明该代码库包含多个上下文。该映射文件指向每个上下文所在的位置：

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

按需创建文件：只有在有内容可写时才创建。如果不存在 `GLOSSARY.md`，在第一个术语确定时创建。如果不存在 `docs/adr/`，在需要第一个 ADR 时创建。

## 会话期间

### 对照术语表进行质询

当用户使用的术语与 `GLOSSARY.md` 中的现有语言冲突时，立即指出来。"你的术语表将 'cancellation' 定义为 X，但你似乎是指 Y。到底是哪个？"

### 澄清模糊用语

当用户使用模糊或语义过载的术语时，提出一个精确的规范术语。“你在说 'account'：你是指客户还是用户？这两者是不一样的。”

### 讨论具体场景

在讨论领域关系时，用具体的场景对其进行压力测试。构思能探测边缘情况并迫使用户精确定义概念边界的场景。

### 与代码交叉对照

当用户描述某事物的运作方式时，检查代码是否与之相符。如果你发现矛盾，指出来：“你的代码取消的是整个订单，但你刚刚说可以部分取消。哪个是对的？”

### 就地更新 GLOSSARY.md

当某个术语确定后，立即在原处更新 `GLOSSARY.md`。不要积攒批量更新：随发生随记录。格式请参考 [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md)。

`GLOSSARY.md` 应完全不包含实现细节。不要把 `GLOSSARY.md` 当作规格说明、草稿本或实现决策的仓库。它只是一份术语表，别无他用。

### 谨慎地提供 ADR

只有当以下三点全部成立时，才提供创建 ADR：

1. “难以回撤”：日后改变主意成本很高。
2. “缺乏上下文时的惊讶”：未来的读者会问“他们为什么这么做？”
3. “真实权衡的结果”：存在真正的替代方案，而你出于特定原因选择了其中一个。

如果以上三点有任何一点不成立，则跳过 ADR。使用 [ADR-FORMAT.md](./ADR-FORMAT.md) 中的格式。
