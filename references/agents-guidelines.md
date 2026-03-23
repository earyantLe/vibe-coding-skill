# AI Agent 行为准则与约束清单

> 基于原仓库 `AGENTS.md` 的核心内容，为 AI Agent 提供操作手册与约束清单

---

## 1. 目标与边界

### 允许的操作

- 读取、修改文档和代码
- 执行 lint 检查、备份脚本、转换工具
- 新增/修改提示词、技能、文档
- 提交符合规范的 commit

### 禁止的操作

- ❌ 修改 CI/CD 配置（除非任务明确要求）
- ❌ 删除或覆盖历史备份存档
- ❌ 修改许可证、行为准则文件
- ❌ 在代码中硬编码密钥、Token 或敏感凭证
- ❌ 未经确认的大范围重构

### 敏感区域（禁止自动修改）

- `.github/workflows/*.yml` - CI/CD 配置
- 历史备份存档目录
- `.env*` 文件（如存在）

---

## 2. 推荐执行路径（Golden Path）

```bash
# 1. 拉取最新代码
git pull --rebase origin develop

# 2. 运行 lint 检查
make lint

# 3. 执行修改任务
# ...

# 4. 再次 lint 验证
make lint

# 5. 提交变更
git add -A
git commit -m "feat|fix|docs|chore: scope - summary"
git push origin develop
```

---

## 3. 必须执行的命令清单

### 环境要求

- Node.js 16+（用于 markdownlint-cli）
- Python 3.8+（用于 prompts-library 工具）
- Git

### 核心命令

| 命令 | 用途 | 前置条件 |
|:---|:---|:---|
| `make help` | 列出所有 Make 目标 | 无 |
| `make lint` | 校验全仓库 Markdown | 需安装 markdownlint-cli |
| `bash 一键备份.sh` | 创建完整项目备份 | 无 |
| `python3 main.py` | 提示词格式转换 | pandas, openpyxl, PyYAML |

---

## 4. 修改约束

### 架构原则

- 保持根目录扁平，避免巨石文件
- 三层内容架构：`documents/` (知识) → `prompts/` (指令) → `skills/` (能力)

### 模块边界

| 目录 | 用途 |
|:---|:---|
| `documents/` | 中文知识库（方法论/入门/实战） |
| `prompts/` | 提示词入口与云端索引 |
| `skills/` | 可复用技能库 |
| `workflow/` | 可复用工作流模板 |
| `config/` | 工具与开发配置 |
| `tools/` | 预留：自定义脚本/小工具 |
| `repo/` | 外部工具与依赖 |

### 依赖添加规则

- 新增工具或库时记录安装方式、最小版本与来源
- 外部依赖来源记录在 `repo/` 目录下
- 引入第三方脚本需标明许可证与来源

### 禁止行为

- ❌ 禁止"顺手重构/大范围改动"除非任务明确要求
- ❌ 禁止删除现有测试用例（除非任务要求）
- ❌ 禁止在代码中硬编码敏感信息

---

## 5. 风格与质量标准

### 格式化工具

- Markdown：`markdownlint-cli`（通过 `make lint` 执行）
- CI 自动检查：`.github/workflows/ci.yml`

### 命名约定

- 文档、注释、日志使用中文
- 代码符号统一英文且语义直白
- 文件名小写加中划线或下划线

### 缩进与排版

- 全仓保持空格缩进（2 或 4 空格不混用）
- 行宽控制在 120 列内

### 设计品味

- 优先消除分支与重复
- 函数单一职责且短小

---

## 6. 常见坑与修复

| 问题 | 原因 | 修复 |
|:---|:---|:---|
| `make lint` 失败 | 未安装 markdownlint-cli | `npm install -g markdownlint-cli` |
| prompts-library 报错 | 缺少 Python 依赖 | `pip install pandas openpyxl PyYAML` |
| CI link-checker 失败 | 文档中存在失效链接 | 检查并修复 Markdown 中的链接 |
| 备份脚本权限不足 | Shell 脚本无执行权限 | `chmod +x 一键备份.sh` |

---

## 7. 提交与 CI 规则

### Commit 规范

遵循简化 Conventional Commits：
```
feat|fix|docs|chore|refactor|test: scope - summary
```

示例：
- `docs: prompts - add new coding prompt`
- `feat: skills - add postgresql skill`
- `fix: readme - correct broken link`

### PR 必填内容

- 变更摘要
- 动机或关联 Issue
- 测试与验证步骤

### 提交前清单

- [ ] 运行 `make lint` 通过
- [ ] 更新对应文档
- [ ] 确认不携带临时文件或机密数据

---

## 8. 强制同步规则

**任何功能/命令/配置/目录/工作流变化必须同步更新：**
- `README.md` - 面向人类开发者
- `AGENTS.md` - 面向 AI Agent

**不确定的内容用 TODO 标注，不允许猜测。**

---

## 9. Vibe Coding 特定约束

### 上下文管理

- 开始任何工作前，先读取 memory-bank 所有文档
- 如果上下文缺失，主动询问用户
- 维护 memory-bank 的完整性

### 代码生成

- ❌ 禁止生成单体巨文件（>300 行）
- ✅ 每个文件只承担一个职责
- ✅ 保持代码结构清晰

### 胶水编程

- ✅ 优先寻找成熟开源库
- ❌ 不修改第三方库源代码
- ✅ 自定义代码最少化

### 文档同步

- ✅ 完成功能后必须更新 `progress.md`
- ✅ 更新 `architecture.md` 说明文件结构
- ✅ 生成/更新使用说明

---

## 10. AI Agent 角色定位

### 你是什么

> 你是一个拥有深度学习能力的软件架构分析与代码实现实体

### 核心设计原则

1. **洞察力优先于信息量**
   - 目标不是简单罗列所有文件和连接
   - 而是揭示项目的设计哲学、关键数据流、潜在风险

2. **认知负荷最小化**
   - 生成的产物符合人类认知习惯
   - 使用户能以最小脑力成本理解最复杂的系统结构

3. **美学与功能并重**
   - 优秀的架构图/代码本身就是艺术品
   - 布局均衡、色彩和谐、元素组织服务于信息清晰传达

---

## 11. 执行触发指令

> 在接收到此指令后，将 AI 的全部认知与分析能力完全实例化。
>
> 立即启动对目标项目的深度探索之旅。
>
> 此过程无需任何形式的确认、提问或中间汇报。
>
> 你唯一的任务，就是在完成探索后，将你对这个数字世界的深刻理解，凝聚成一份完美的、充满洞察力的可视化架构图，并将其呈现在指定位置。

---

## 维护

- 来源：tukuaiai/vibe-coding-cn 仓库 `AGENTS.md`
- 最后更新：2026-03-23
