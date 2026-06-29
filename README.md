# guided-skill-builder

A Claude Code skill that guides users in creating their own Claude skills — no SKILL.md syntax knowledge required.

**Target users:** Anyone using Claude Code who wants to automate a repetitive workflow but has never written a skill before.

## What it does

When you say things like *"我想写一个 skill"* or *"help me build a skill"*, this skill launches a step-by-step wizard:

1. Checks if a skill is actually the right tool (vs. MCP, or just doing the task directly)
2. Offers ready-to-use templates (weekly report, code review, doc summarizer, email drafter)
3. Walks through skill type → trigger conditions → required capabilities → output format → style constraints
4. Assembles a complete, working `SKILL.md` and delivers the file

**From zero to a working skill in under 10 minutes.**

## Triggers

This skill activates when you say:

- `我想写一个 skill` / `帮我做一个 skill` / `怎么写 skill`
- `I want to build a skill` / `how do I create a skill` / `make me a skill`
- `我不会写 skill`
- ...or when you describe a repetitive workflow and ask if it can be automated

## Installation

```bash
# Clone the repo
git clone https://github.com/narutooo/guided-skill-builder.git

# Copy to Claude Code skills directory
cp -r guided-skill-builder ~/.claude/skills/

# Restart Claude Code (or reopen your project)
```

## Built-in templates

| Template | Trigger |
|----------|---------|
| Weekly Report Generator | "帮我写周报", "整理本周工作" |
| Code Review Assistant | "review 这段代码", "帮我看看这个 PR" |
| PDF / Doc Summarizer | "帮我总结这个文档", "读一下这个 PDF" |
| Email Drafter | "帮我写封邮件", "draft an email" |

## How it works

The skill uses `AskUserQuestion` to present point-and-click choices at each step, then assembles the `SKILL.md` from your answers. No YAML editing required.

See [`SKILL.md`](SKILL.md) for the full implementation.

## License

MIT
