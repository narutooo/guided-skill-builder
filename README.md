# guided-skill-builder

> 引导从没写过 skill 的用户，通过点选方式生成可用的 SKILL.md。
>
> Claude Code Skill | 无需了解 SKILL.md 语法 | 10 分钟内产出能跑的成品 | 含 4 个开箱即用模板

---

## 这个仓库是什么

`guided-skill-builder` 是一个 Claude Code Skill，用来帮你把重复性工作流做成可复用的 skill，全程点选，不需要手写 SKILL.md 语法。

它不是一个 skill 语法参考文档，也不是 Claude Code 的使用说明。它只做一件事：**问你几个问题，然后帮你把答案组装成一个完整的、能直接安装的 SKILL.md 文件。**

一句话：**你只需要知道"我想自动化什么"，它负责把这件事做成 skill。**

---

## 适合谁用

特别适合：

- 第一次想写 skill 但不知道从哪里开始的人
- 有重复性工作流（周报、代码 review、文档总结）但不想手写 YAML 的人
- 已经在用 Claude Code，想把自己的常用工作流固化下来的人
- 非技术背景但会用 Claude Code 的产品 / 运营 / 内容从业者

不适合：

- 想要调用外部 API / OAuth / 数据库的复杂集成（那是 MCP，不是 skill）
- 想要一次性完成、不会重复使用的任务（直接让 Claude 做就好）
- 已经熟悉 SKILL.md 语法、想精细控制每个字段的人（直接手写更快）
- 想让 skill 操作生产系统、发邮件、推送消息的人（需要额外工具授权）

---

## 它会产出什么

默认输出：

- 一个完整的 `SKILL.md` 文件，含 frontmatter（name / description）和正文（触发条件、操作步骤、输出格式、边界说明）
- 文件直接落到你当前工作目录下以 skill 名命名的子目录：`./<skill-name>/SKILL.md`
- 安装路径和测试方法的说明

默认不输出：

- MCP 配置 / server 代码
- 复杂的多工具调用链
- 需要外部 API key 的集成
- 在对话结束后自动安装 skill（安装需要你手动 `cp` 到 `~/.claude/skills/`）

---

## 内置模板

如果你的需求和以下任一模板匹配，可以直接用，跳过所有问答步骤：

| 模板 | 触发场景 | 输出格式 |
| --- | --- | --- |
| 周报生成器 | "帮我写周报"、"整理本周工作"、"weekly report" | Markdown，含本周工作 / 下周计划 / 问题风险三节 |
| 代码 Review 助手 | "review 这段代码"、"帮我看看这个 PR"、"check my code" | 结构化 Markdown，Critical 问题排最前 |
| PDF / 文档总结器 | "帮我总结这个文档"、"读一下这个 PDF"、"summarize this" | Markdown，含核心要点 bullet + 分节详情 |
| 邮件草拟助手 | "帮我写封邮件"、"draft an email"、"起草邮件" | 完整邮件（Subject + 正文），中英文按需 |

选模板后直接生成文件，不走后续问答。

---

## 安装

```bash
# 克隆仓库
git clone https://github.com/narutooo/guided-skill-builder.git

# 复制到 Claude Code skills 目录
cp -r guided-skill-builder ~/.claude/skills/

# 重启 Claude Code，或重新打开项目
```

安装后，在 Claude Code 里说：

```
我想写一个 skill
```

或者：

```
帮我做一个周报生成器 skill
```

---

## 怎么用

### 从模板快速开始

```
帮我做一个代码 review skill
```

→ 识别到"代码 Review 助手"模板，直接问你要不要用这个模板，确认后生成文件，完成。

### 从零定制

```
我想做一个 skill，每次我发一段微信聊天记录，它帮我总结出待办事项
```

→ 进入 Step 0，逐步问你 skill 类型、触发时机、需要哪些操作、输出格式、风格约束，最后让你举 3 个真实触发例句，组装成 SKILL.md 后展示预览，确认后生成文件。

### 判断一件事值不值得做成 skill

```
我不确定我的需求适不适合做成 skill，你帮我判断一下
```

→ 描述你的需求，它会判断是 skill / MCP / 直接做，给出建议。

---

## 工作流程

```text
1. 判断是否需要 skill（纯知识问答 / MCP 需求 / 一次性任务 → 直接处理，不进流程）
   ↓
2. Step 0 模板选择（选模板 → 跳到 Step 7；选从零 → 继续）
   ↓
3. Step 1 Skill 类型（文档生成 / 代码处理 / 信息整理 / 工作流引导）
   ↓
4. Step 2 触发时机（主动指令 / 场景描述 / 特定文件类型）
   ↓
5. Step 3 需要哪些能力（多选：读文件 / 写文件 / 网络搜索 / MCP / 纯文本输出）
   ↓
6. Step 4 输出格式（Markdown / 代码文件 / 多文件项目 / 纯对话 / 特定格式）
   ↓
7. Step 5 风格约束（多选，可跳过：简洁 / 中文优先 / 引用来源 / 先问后做 / 一次性产出）
   ↓
8. Step 6 真实触发例句（3 个日常说法，直接用于组装 description 触发词）
   ↓
9. Step 7 命名（给出 2-3 个候选，或用户自定义）
   ↓
10. 组装 SKILL.md → 展示预览 → 用户确认或返回修改某一步
    ↓
11. 生成文件，输出安装路径 + 测试方法
```

---

## description 是这个 skill 最核心的输出

Claude Code 靠 `description` 字段决定"什么时候触发这个 skill"。description 写得不好，skill 就不会在正确的时机出现。

本 skill 在 Step 6 强制要你给出 3 个"真实触发例句"（日常说话方式，不是功能描述），然后用这 3 个例句组装 description 里的触发关键词列表。

**好的 description 长这样：**

```
Summarize documents (PDF, Markdown, Word) into structured digests.
Use when users say: "帮我总结这个文档", "读一下这个文件",
"summarize this", "提取关键信息", or provide a file and ask for a summary.
```

**坏的 description 长这样：**

```
A skill for processing and summarizing documents.
```

区别：好的 description 说"用户说什么时触发"，坏的说"这个 skill 是什么"。

---

## 目录结构

```text
.
├── README.md     本文件
├── SKILL.md      skill 主流程（Claude Code 加载入口）
└── LICENSE       MIT
```

这个 skill 故意保持最简结构，所有逻辑都在 `SKILL.md` 里。

---

## 注意事项

- 生成的 SKILL.md 落到**当前工作目录**下，不是 `~/.claude/skills/`。安装需要你手动 `cp`。
- Step 6 的 3 个触发例句**不能跳过**，它们是 description 触发词的直接来源。
- 如果你选了"调用其他 MCP / 工具"，生成的 skill 会说明需要哪种 MCP，但不会帮你安装或配置 MCP server。
- 生成的 SKILL.md 是起点，不是终点。安装后建议用真实场景测试一次，再按实际表现微调。
- 如果 skill 没有在预期时机触发，最大概率是 description 里的关键词和你实际说的话不匹配，回来重新跑 Step 6。

---

## 相关资源

- [Claude Code 官方文档](https://docs.anthropic.com/claude-code) — skill 语法参考
- [Anthropic Claude Code GitHub](https://github.com/anthropics/claude-code) — 问题和 feature request

---

## License

MIT License. See [LICENSE](LICENSE).

---

## 本仓库不是 Anthropic 的官方项目

"Claude"、"Claude Code" 是 Anthropic 的商标。本仓库与 Anthropic 没有官方关联，仅是个人开源的 skill 工具。
