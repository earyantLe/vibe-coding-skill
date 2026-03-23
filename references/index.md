# Vibe Coding CN Skill - 参考资料索引

> 本目录包含从 [tukuaiai/vibe-coding-cn](https://github.com/tukuaiai/vibe-coding-cn) 仓库提炼的核心方法论参考资料

---

## 目录结构

```
references/
├── index.md                   # 本文件 - 索引
├── philosophy.md              # Vibe Coding 哲学原理
├── glue-coding.md             # 胶水编程方法论
├── canvas-dev.md              # Canvas 白板驱动开发
├── language-layers.md         # 12 层语言要素
├── workflow.md                # 标准工作流
├── quality-checklist.md       # 质量检查清单
└── agents-guidelines.md       # AI Agent 行为准则（完整版）
```

---

## 快速导航

### 🚀 新手入门路径

```
1. philosophy.md（理解核心理念）
       ↓
2. workflow.md（学习标准工作流）
       ↓
3. glue-coding.md（掌握胶水编程）
       ↓
4. language-layers.md（提升代码理解能力）
```

### 🎯 按场景查找

| 场景 | 参考文档 |
|:---|:---|
| 从零开始开发项目 | `workflow.md` |
| 寻找开源库复用 | `glue-coding.md` |
| 理解复杂项目架构 | `canvas-dev.md` |
| 看不懂代码 | `language-layers.md` |
| 确保代码质量 | `quality-checklist.md` |
| 配置 AI 行为 | `agents-guidelines.md` |

---

## 各主题速览

### 1. Vibe Coding 哲学原理

> 道生一，一生二，二生三，三生万物

**核心内容：**
- **一**：安装一个 AI CLI，获得与 AI 对话的能力
- **二**：AI 能读写一切文件，你不再需要手动编辑
- **三**：AI 能配置一切环境，安装依赖、部署项目
- **万物**：一切皆可生成

**适用场景：** 初次接触 Vibe Coding，理解核心理念

→ 详见 [`philosophy.md`](./philosophy.md)

---

### 2. 胶水编程（Glue Coding）

> **能抄不写，能连不造，能复用不原创。**

**核心内容：**

| 痛点 | 解法 |
|:---|:---|
| 🎭 AI 幻觉 | ✅ 零幻觉 - 只使用已验证的成熟代码 |
| 🧩 复杂性爆炸 | ✅ 复杂性归零 - 每个模块都是久经考验的轮子 |
| 🎓 门槛过高 | ✅ 门槛消失 - 你只需要描述"连接方式" |

**5 步标准流程：**
1. 明确需求 → "我要实现 XXX 功能"
2. 寻找轮子 → AI 搜索、评估、推荐成熟库
3. 理解接口 → 阅读官方文档，AI 总结输入/输出
4. 描述连接 → "A 的输出要变成 B 的输入"
5. 验证运行 → 跑通完成，报错继续粘

**适用场景：** 需要快速实现功能，避免重复造轮子

→ 详见 [`glue-coding.md`](./glue-coding.md)

---

### 3. Canvas 白板驱动开发

> **图形是第一公民，代码是白板的序列化形式**

**核心内容：**

```
传统开发：代码 → 口头沟通 → 脑补架构 → 代码失控
Canvas 方式：代码 ⇄ 白板 ⇄ AI ⇄ 人类（白板为单一真相源）
```

| 痛点 | 解法 |
|:---|:---|
| 🤖 AI 看不懂项目结构 | ✅ AI 直接读白板 JSON，秒懂架构 |
| 🧠 人类记不住复杂依赖 | ✅ 连线清晰，牵一发动全身一目了然 |
| 💬 团队协作靠嘴说 | ✅ 指着白板讲，新人 5 分钟看懂 |

**AI 架构总师五阶段：**
1. 全局项目感知与多维特征提取
2. 自适应抽象粒度决策引擎
3. 组件语义分析与关系定性
4. 启发式布局与信息可视化
5. 输出生成与质量优化

**适用场景：** 接手遗留项目、架构重构、Code Review

→ 详见 [`canvas-dev.md`](./canvas-dev.md)

---

### 4. 12 层语言要素

> **真正的"语言高手"，不是某语言语法背得多，而是：同一段代码，他比别人多看 6 层含义**

**12 层总表：**

| 层级 | 名称 | 决定你能不能… |
|:---|:---|:---|
| L1 | 控制语法 | 写出能跑的代码 |
| L2 | 内存模型 | 不写出隐式 bug |
| L3 | 类型系统 | 不靠注释理解代码 |
| L4 | 执行模型 | 不被 async / 并发坑 |
| L5 | 错误模型 | 不漏资源 / 不崩 |
| L6 | 元语法 | 看懂"不像代码的代码" |
| L7 | 范式 | 理解不同风格 |
| L8 | 领域 & 生态 | 看懂真实项目 |
| L9 | 时间模型 | 控制性能与时序 |
| L10 | 资源模型 | 写出高性能系统 |
| L11 | 隐含契约 | 写出可上线代码 |
| L12 | 设计意图 | 成为架构者 |

**自测题：** 看到陌生代码时问自己
1. 我知道它的数据在哪吗？（L2/L10）
2. 我知道它什么时候执行吗？（L4/L9）
3. 我知道失败会发生什么吗？（L5/L11）
4. 我知道作者在防什么吗？（L12）

**适用场景：** 学习新语言、理解复杂代码、提升代码阅读能力

→ 详见 [`language-layers.md`](./language-layers.md)

---

### 5. 标准工作流

> **Vibe Coding = 规划驱动 + 上下文固定 + AI 结对执行**

**6 步完整流程：**

```
第 1 步：游戏设计文档（GDD）
    ↓
第 2 步：技术栈与 Agent 规则
    ↓
第 3 步：实施计划
    ↓
第 4 步：记忆库（Memory Bank）
    ↓
第 5 步：增量式开发
    ↓
第 6 步：添加功能
```

**每步关键点：**
- 第 1 步：给 AI 生成 GDD，审阅完善
- 第 2 步：审查 Agent 规则，强调模块化
- 第 3 步：每步小而具体，包含验证测试
- 第 4 步：创建 memory-bank 目录
- 第 5 步：每步验证后更新文档
- 第 6 步：每个新功能创建 feature-xxx.md

**适用场景：** 从零开始开发任何项目

→ 详见 [`workflow.md`](./workflow.md)

---

### 6. 质量检查清单

> **确保每一次 AI 辅助开发都产出可维护、可复用的代码**

**各阶段检查项：**

| 阶段 | 检查项数量 | 关键内容 |
|:---|:---|:---|
| 需求澄清 | 4 项 | 目标明确、用户故事、验收标准、边界条件 |
| 上下文准备 | 6 项 | memory-bank 完整性检查 |
| 技术栈选择 | 4 项 | 简单优先、社区支持、可维护性 |
| 实施计划 | 4 项 | 步骤小而具体、有验证测试 |
| 代码生成 | 5 项 | 模块化、职责单一、命名清晰 |
| 测试验证 | 4 项 | 测试覆盖、边界测试、异常测试 |
| 文档同步 | 4 项 | progress.md、architecture.md 更新 |
| Git 提交 | 4 项 | 原子提交、提交信息清晰 |
| 功能完成后 | 4 项 | 功能可用、代码整洁、文档完整 |

**适用场景：** 每个开发阶段完成后

→ 详见 [`quality-checklist.md`](./quality-checklist.md)

---

### 7. AI Agent 行为准则

> **为 AI Agent 提供项目操作手册与约束清单，确保 Agent 行为可控、可复现**

**核心内容：**

| 类别 | 内容 |
|:---|:---|
| 允许的操作 | 读取修改文档代码、执行 lint、备份、新增技能/文档 |
| 禁止的操作 | 修改 CI/CD、删除备份、硬编码密钥、大范围重构 |
| 敏感区域 | `.github/workflows/`、历史备份、`.env*` 文件 |

**5 项核心原则：**
1. 规划驱动
2. 上下文优先
3. 模块化第一
4. 胶水编程优先
5. 文档同步

**适用场景：** AI 编程助手配置与行为约束

→ 详见 [`agents-guidelines.md`](./agents-guidelines.md)

---

## 如何使用这些参考资料

### 学习路径

**新手（从 0 到 1）：**
```
philosophy.md → workflow.md → glue-coding.md → language-layers.md
```

**进阶（提升效率）：**
```
glue-coding.md → canvas-dev.md → quality-checklist.md
```

**高级（架构与优化）：**
```
canvas-dev.md → language-layers.md → agents-guidelines.md
```

### 按问题查找

| 问题 | 参考文档 |
|:---|:---|
| "如何开始一个项目？" | `workflow.md` |
| "有没有现成的库可以用？" | `glue-coding.md` |
| "看不懂这个项目架构" | `canvas-dev.md` |
| "这段代码啥意思？" | `language-layers.md` |
| "如何保证代码质量？" | `quality-checklist.md` |
| "AI 不听话怎么办？" | `agents-guidelines.md` |

---

## 相关资源

### 外部资源

| 资源 | 链接 |
|:---|:---|
| Vibe Coding 中文指南 | [GitHub](https://github.com/tukuaiai/vibe-coding-cn) |
| 提示词在线表格 | [Google Sheets](https://docs.google.com/spreadsheets/d/1Ifk_dLF25ULSxcfGem1hXzJsi7_RBUNAki8SBCuvkJA) |
| Claude Code 官方文档 | [Docs](https://docs.claude.com/) |
| Skills.sh | [Skills 大全](https://skills.sh/) |

### 工具推荐

| 类别 | 工具 |
|:---|:---|
| AI CLI | Claude Code、Codex CLI、OpenCode-CLI |
| IDE | VS Code + Local History、Neovim + LazyVim |
| 白板 | Obsidian Canvas |
| 终端复用 | tmux |
| 语音输入 | Superwhisper |

---

## 维护

- **来源**：tukuaiai/vibe-coding-cn 仓库
- **最后更新**：2026-03-23
- **维护者**：Vibe Coding CN Skill
