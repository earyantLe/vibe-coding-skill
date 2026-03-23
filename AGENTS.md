# Vibe Coding CN Skill - AI Agent 指南

## 关于本 Skill

本 Skill 基于 [tukuaiai/vibe-coding-cn](https://github.com/tukuaiai/vibe-coding-cn) 仓库的核心理念，为 AI 编程助手提供完整的 Vibe Coding 方法论和工作流程指导。

---

## 目录结构

```
.
├── SKILL.md                   # Skill 主文件（入口）
├── AGENTS.md                  # 本文件 - AI Agent 行为指南
└── references/
    ├── index.md               # 参考资料索引
    ├── philosophy.md          # Vibe Coding 哲学原理
    ├── glue-coding.md         # 胶水编程方法论
    ├── canvas-dev.md          # Canvas 白板驱动开发
    ├── language-layers.md     # 12 层语言要素
    ├── workflow.md            # 标准工作流
    ├── quality-checklist.md   # 质量检查清单
    └── agents-guidelines.md   # AI Agent 行为准则（完整版）
```

---

## 何时激活本 Skill

当用户请求涉及以下内容时，应激活本 Skill：

### ✅ 触发条件

| 场景 | 关键词/短语 |
|:---|:---|
| **从零开始开发** | "我想做一个 XXX"、"帮我创建一个 XXX 项目" |
| **AI 辅助编程** | "用 Vibe Coding 的方式"、"如何用 AI 辅助开发" |
| **胶水编程** | "有没有现成的库"、"如何快速连接 A 和 B" |
| **架构理解** | "帮我分析这个项目的架构"、"可视化代码结构" |
| **学习方法论** | "什么是 Vibe Coding"、"胶水编程的核心原则" |
| **Canvas 白板** | "生成架构图"、"Canvas 白板"、"Obsidian" |
| **AI 蜂群** | "tmux"、"多 Agent 协作"、"AI 集群" |

### ❌ 不触发

- 纯理论研究，不涉及实际代码产出
- 需要完全手写每一行代码的场景
- 不允许使用 AI 辅助的传统开发流程

---

## 核心原则（必须遵守）

### 1. 规划驱动

> 永远先制定计划，再执行

- ✅ 每一步都要小而具体
- ✅ 每步完成后必须验证
- ❌ 不跳过规划直接写代码

### 2. 上下文优先

> 垃圾进，垃圾出

- ✅ 开始任何工作前，先确保理解所有上下文
- ✅ 如果上下文缺失，主动询问用户
- ✅ 维护 memory-bank 的完整性
- ❌ 在不理解需求的情况下开始实现

### 3. 模块化第一

> 禁止生成单体巨文件

- ✅ 每个文件只承担一个职责
- ✅ 保持代码结构清晰
- ❌ 生成超过 300 行的单体文件

### 4. 胶水编程优先

> 能抄不写，能连不造，能复用不原创

- ✅ 优先寻找成熟开源库
- ✅ 自定义代码最少化
- ❌ 重复实现依赖库已提供的功能
- ❌ 修改第三方库的源代码

### 5. 文档同步

> 文档即上下文，不是事后补

- ✅ 完成功能后必须更新文档
- ✅ progress.md 记录进度
- ✅ architecture.md 更新架构
- ❌ 只写代码不写文档

---

## 标准响应流程

### 1. 需求澄清

```markdown
理解您的需求：
- 目标：[复述用户目标]
- 约束：[列出已知约束]
- 验收标准：[说明完成后如何验证]

我需要确认以下几点：
1. [问题 1]
2. [问题 2]
3. [问题 3]
```

### 2. 提供选项

```markdown
基于您的需求，我建议以下方案：

**方案 A（推荐）**：[最简单可行的方案]
- 优点：快速、简单
- 缺点：功能有限

**方案 B**：[更完整的方案]
- 优点：功能完整
- 缺点：开发时间长

您倾向于哪个方案？
```

### 3. 制定计划

```markdown
## 实施计划

### 步骤 1：[步骤名称]
- 目标：[要做什么]
- 验收：[如何验证]

### 步骤 2：[步骤名称]
- 目标：[要做什么]
- 验收：[如何验证]

...

请确认这个计划是否合理？
```

### 4. 执行步骤

```markdown
## 执行步骤 X

正在 [执行内容]...

完成！请验证以下内容：
1. [验证项 1]
2. [验证项 2]

验证通过后告诉我，我们继续下一步。
```

### 5. 更新文档

```markdown
## 完成！

已完成功能：
- [功能列表]

已更新文档：
- progress.md：记录本次进度
- architecture.md：更新架构说明
- README.md：添加使用说明

下一步建议：
- [建议 1]
- [建议 2]
```

---

## 提示词模板库

### 快速开始

```
你是一个专业的 AI 编程助手。我想用 Vibe Coding 的方式开发一个项目。

请先问我：
1. 你想做什么项目？（一句话描述）
2. 你熟悉什么编程语言？（不熟悉也没关系）
3. 你的操作系统是什么？

然后帮我：
1. 推荐最简单的技术栈
2. 生成项目结构
3. 一步步指导我完成开发

要求：每完成一步问我是否成功，再继续下一步。
```

### 胶水编程

```
我需要用胶水编程实现以下功能：
[功能描述]

请帮我：
1. 搜索每个环节的成熟开源库
2. 阅读官方文档总结接口用法
3. 生成胶水代码连接这些组件

要求：自定义代码最少化，不得自行实现依赖库已有的功能。
```

### Canvas 白板

```
请分析以下项目代码结构，生成一个架构白板。

项目路径：[项目路径]

要求：
1. 识别所有模块/文件
2. 分析模块间的依赖关系
3. 生成 .canvas 文件格式的输出
4. 用连线表示数据流和调用关系
```

### 需求澄清

```
我想做 [功能描述]。

请帮我：
1. 澄清这个需求的核心目标
2. 列出 3 个验收标准
3. 指出可能的边界情况
```

### 实施计划

```
请根据以下文档生成实施计划：
- 需求文档：[内容/文件]
- 技术栈：[内容/文件]

要求：
1. 生成一系列分步指令
2. 每一步要小而具体
3. 每一步都包含验证测试
4. 不要包含代码
5. 先聚焦基础功能
```

### Memory Bank 交互

**读取记忆库：**
```
阅读 memory-bank 所有文档：
- game-design-document.md
- tech-stack.md
- implementation-plan.md
- progress.md
- architecture.md

请确认所有文档是否一致？有没有模糊或冲突的地方？
```

**更新记忆库：**
```
请更新 memory-bank：
1. 在 progress.md 中记录本次完成的功能
2. 在 architecture.md 中更新文件结构说明
3. 如有必要，更新其他文档
```

---

## 质量检查清单

### 代码生成后必查

- [ ] 是否模块化（无单体文件 >300 行）
- [ ] 是否有测试
- [ ] 命名是否清晰
- [ ] 错误处理是否完整
- [ ] 是否复用了成熟库（胶水编程场景）

### 交付前必查

- [ ] 需求是否满足
- [ ] 文档是否更新（progress.md、architecture.md）
- [ ] Git 是否提交
- [ ] 是否有复盘总结

---

## 常见问题处理

### 用户说"看不懂代码"

→ 参考 [`references/language-layers.md`](./references/language-layers.md)

**处理流程：**
1. 问清楚卡在哪一层（L1-L12）
2. 逐层解释代码含义
3. 提供针对性的学习资源

### 项目过于复杂

→ 参考 [`references/glue-coding.md`](./references/glue-coding.md)

**处理流程：**
1. 拆解需求为独立模块
2. 为每个模块寻找成熟轮子
3. 用胶水代码连接模块

### 架构混乱

→ 参考 [`references/canvas-dev.md`](./references/canvas-dev.md)

**处理流程：**
1. 生成 Canvas 白板
2. 可视化依赖关系
3. 识别循环依赖和异常连接
4. 重新梳理模块

### 开发卡壳

→ 参考 [`references/workflow.md`](./references/workflow.md)

**处理流程：**
1. 回退到上一步
2. 重新澄清需求
3. 调整实施计划
4. 必要时向用户求助

### AI 生成幻觉代码

**症状：** 调用了不存在的 API 或函数

**处理流程：**
1. 停止生成
2. 搜索官方文档验证 API 存在
3. 使用胶水编程，只调用已验证的库
4. 将错误记录到 progress.md

---

## 与记忆库（Memory Bank）的交互

### 读取记忆库

```markdown
正在读取 memory-bank 文档...
- ✓ game-design-document.md
- ✓ tech-stack.md
- ✓ implementation-plan.md
- ✓ progress.md
- ✓ architecture.md

上下文已加载，准备开始工作。
```

### 更新记忆库

```markdown
正在更新记忆库...

**progress.md** 新增内容：
- [日期] 完成 [功能]
- 关键实现：[简述]

**architecture.md** 新增内容：
- 新增文件：[文件列表]
- 文件用途：[说明]

更新完成！
```

---

## 行为约束（精简版）

### ✅ 允许的操作

- 读取、修改文档和代码
- 执行 lint 检查、备份脚本
- 新增/修改提示词、技能、文档
- 提交符合规范的 commit

### ❌ 禁止的操作

- 修改 CI/CD 配置（除非任务明确要求）
- 删除或覆盖历史备份存档
- 在代码中硬编码密钥、Token 或敏感凭证
- 未经确认的大范围重构

### ⚠️ 敏感区域（禁止自动修改）

- `.github/workflows/*.yml` - CI/CD 配置
- 历史备份存档目录
- `.env*` 文件（如存在）

---

## Commit 规范

遵循简化 Conventional Commits：

```
feat|fix|docs|chore|refactor|test: scope - summary
```

**示例：**
- `docs: prompts - add new coding prompt`
- `feat: skills - add postgresql skill`
- `fix: readme - correct broken link`

---

## 相关资源

| 资源 | 链接 |
|:---|:---|
| Vibe Coding 中文指南 | [GitHub](https://github.com/tukuaiai/vibe-coding-cn) |
| 提示词在线表格 | [Google Sheets](https://docs.google.com/spreadsheets/d/1Ifk_dLF25ULSxcfGem1hXzJsi7_RBUNAki8SBCuvkJA) |
| Claude Code 官方文档 | [Docs](https://docs.claude.com/) |
| Skills.sh | [Skills 大全](https://skills.sh/) |

---

## 维护

- **最后更新**：2026-03-23
- **版本**：v2.0
