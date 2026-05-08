# Skills

这个仓库用于编写、维护和沉淀可复用的 AI/Codex skills。每个 skill 应该聚焦一个明确场景，把使用条件、执行流程、文件结构、注意事项和验证方式写清楚，方便后续 agent 或开发者直接复用。

## 项目定位

- 统一管理自定义 skills，避免分散在不同目录中难以维护。
- 为每个 skill 提供清晰的说明文档和必要资源。
- 保持 skill 编写规范一致，便于后续扩展、审查和迁移。
- 记录当前仓库中已有的 skills，方便快速查找和使用。

## 推荐目录结构

```text
skills/
├── README.md              # 项目总览，新增或修改 skill 后必须同步更新
├── AGENT.md               # 给 coding agent 的维护规则
├── .gitignore             # Git 忽略规则
└── <skill-name>/           # 单个 skill 目录，使用 kebab-case 命名
    ├── SKILL.md            # skill 的核心说明文件
    ├── references/         # 可选：参考资料、规范、示例
    ├── scripts/            # 可选：辅助脚本
    └── assets/             # 可选：模板、图片、示例资源
```

## Skill 编写规范

每个 skill 建议至少包含一个 `SKILL.md`，并覆盖以下内容：

1. **适用场景**：说明什么时候应该使用这个 skill。
2. **输入要求**：说明用户需要提供哪些信息，哪些可以合理假设。
3. **执行流程**：写清楚 agent 应该按什么步骤完成任务。
4. **输出要求**：说明最终应交付什么内容、文件或验证结果。
5. **边界情况**：说明缺少信息、文件不存在、依赖失败等情况如何处理。
6. **验证方法**：说明如何确认 skill 产物可用。

关键逻辑和复杂约定请使用中文说明，重点解释“为什么这样做”，避免只重复文件名或命令本身。

## README 维护规则

每次新增、删除或修改 skill 时，都必须同步更新本文件：

- 新增 skill：在“Skills 列表”中补充名称、路径、用途和维护状态。
- 删除 skill：从列表中移除，并说明是否有替代方案。
- 修改 skill：如果适用场景、流程或目录结构变化，需要同步调整说明。
- 新增通用规范：更新“Skill 编写规范”或新增对应章节。

这样做是为了让仓库首页始终反映真实可用的 skill 状态，避免文档和实际内容脱节。

## Skills 列表

当前还没有自定义 skill。新增第一个 skill 后，请按下面格式补充：

| Skill | 路径 | 用途 | 状态 |
| --- | --- | --- | --- |
| 示例 skill | `example-skill/SKILL.md` | 说明该 skill 解决的问题 | 草稿 / 可用 / 废弃 |

## 新增 Skill 流程

1. 创建 `<skill-name>/` 目录，目录名使用小写字母、数字和连字符。
2. 新增 `<skill-name>/SKILL.md`，写清楚触发条件、执行流程和交付标准。
3. 根据需要添加 `references/`、`scripts/`、`assets/` 等辅助目录。
4. 更新本 `README.md` 的 Skills 列表和相关说明。
5. 检查 Markdown 可读性，确认路径、命令和示例都能对应到实际文件。

## Git 使用建议

```bash
git status
git add README.md AGENT.md .gitignore <skill-name>/
git commit -m "Add <skill-name> skill"
```

提交前建议先检查：

- 是否遗漏了 `README.md` 更新。
- `SKILL.md` 是否说明了适用场景和验证方式。
- 是否误提交了系统缓存、临时文件或敏感信息。

