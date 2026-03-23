# Vibe Coding CN Skill - 提交到 Awesome Claude Skills

本目录包含提交到 [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) 的材料。

---

## 提交信息

**Skill 名称：** Vibe Coding CN Skill
**仓库地址：** https://github.com/earyantLe/vibe-coding-skill
**描述：** A comprehensive Chinese-language skill for AI-assisted programming using Vibe Coding methodology

---

## PR 模板

```markdown
## Skill Addition: Vibe Coding CN Skill

### Description
A comprehensive skill for AI-assisted programming using the Vibe Coding methodology. This skill is particularly valuable for Chinese-speaking developers.

### What it does
- Teaches Vibe Coding philosophy ("One-Two-Three-Myriad" approach)
- Glue Coding methodology - reuse mature open-source libraries
- Canvas-driven development using Obsidian Canvas
- AI Swarm collaboration using tmux
- 12-Layer Language Elements for understanding code at different levels

### Use Cases
1. Quick project prototyping with AI assistance
2. Avoiding AI hallucinations by reusing proven libraries
3. Visual architecture understanding with Canvas whiteboards
4. Multi-agent collaboration scenarios
5. Learning to read and understand code at 12 different levels

### Why This Skill
- Fills the gap for Chinese-language Claude Skills
- Provides a complete methodology, not just prompts
- Includes 57 binding constraints for quality code
- Contains a proven 6-step workflow
- Based on the popular tukuaiai/vibe-coding-cn project

### Tested On
- Claude Code (CLI)
- Claude.ai (web interface)

### Links
- Repository: https://github.com/earyantLe/vibe-coding-skill
- Original Project: https://github.com/tukuaiai/vibe-coding-cn

### Checklist
- [x] Skill is based on a real use case
- [x] No duplicate skills exist
- [x] SKILL.md follows the required format
- [x] Documentation is comprehensive
- [x] Includes practical examples
```

---

## 提交步骤

1. **Fork 目标仓库**
   ```bash
   gh repo fork ComposioHQ/awesome-claude-skills
   ```

2. **创建 Skill 目录**
   ```bash
   cd awesome-claude-skills
   mkdir -p vibe-coding-cn
   ```

3. **复制 SKILL.md**
   ```bash
   cp ../vibe-coding-skill/SKILL.md vibe-coding-cn/SKILL.md
   ```

4. **更新 README.md**
   - 在 `README.md` 的 `Development & Code Tools` 或 `International Skills` 部分添加：
   ```markdown
   - [Vibe Coding CN](https://github.com/earyantLe/vibe-coding-skill) - Chinese-language skill for AI-assisted programming using Vibe Coding methodology. Includes Glue Coding, Canvas-driven development, and 12-layer language elements.
   ```

5. **提交 PR**
   ```bash
   git add vibe-coding-cn/ README.md
   git commit -m "Add Vibe Coding CN Skill - Chinese AI programming methodology"
   git push origin main
   gh pr create --title "Add Vibe Coding CN Skill" --body-file PR_TEMPLATE.md
   ```

---

## 检查清单

- [ ] SKILL.md 格式正确
- [ ] 包含完整的使用场景
- [ ] 包含实际示例
- [ ] 链接有效
- [ ] 无重复技能
- [ ] 基于真实用例

---

**最后更新:** 2026-03-23
