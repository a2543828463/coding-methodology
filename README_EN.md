# Coding Methodology (编码方法论)

[简体中文](README.md) | English

A rules file that walks an AI coding agent through the full loop — **grill → analyze → plan → execute → self-verify → deliver** — for Cursor and Claude Code.

You only hand off the task and accept the result. Breaking it down, executing, self-verifying, and remembering are all done by the AI — pushing agent orchestration from "needs a human operator" to "one task statement to an acceptable deliverable."

## What it solves

Most AI coding rules are either too long (the model can't follow all of them) or only cover "how to write code" while ignoring "how to drive a task from a fuzzy requirement to a shippable deliverable." This rules file handles the latter: one fixed workflow plus a set of observable pass conditions, so the AI knows what to do next, how far it is from the goal, and when the work is genuinely done.

Core principles:

- **Fixed gates, floating flow** — pin down "what does NOT pass," not "do step 1 then step 2." Phase order and tool choice are the AI's call.
- **Layered authority** — *what* is wanted belongs to the user (in the grilling phase, the AI acts only after the user confirms shared understanding); *how* to do it belongs to the AI (decompose, dispatch subagents, verify — all on its own).
- **Observable acceptance** — pass conditions are written as `WHEN [condition] THE [subject] SHALL [observable behavior]`, spelling out both what passes and what fails; verification checks only against them.
- **Graded claims** — code-exists ≠ build-passes ≠ works-correctly ≠ user-scenario-passes; never dress a lower level as a higher one.

## The nine sections

| Section | Purpose |
|---|---|
| Grilling (追问) | Keep grilling until shared understanding with the user, then act |
| Analyze Request (分析请求) | Investigate the ground truth yourself (files, entry points, versions, constraints) |
| Make a Plan (制定计划) | Three-layer semantics + seven-state machine + three risk tiers |
| Split Subtasks When Needed (必要时拆子任务) | Single-agent by default; dispatch only on bottleneck evidence; verify artifacts on disk yourself |
| Run After Review (审阅方案后运行) | Push through to the end after the user reviews the plan |
| Acceptance (验收) | Split deterministic checks from semantic judgment; five verification levels, three completion levels |
| Memory (记忆) | Cross-session knowledge base: record only decisions/facts/pitfalls, with evidence tiers |
| Tail Anchor (尾锚) | Conflict-resolution order + 16 unbreakable red lines |

## Install

**Cursor**: drop `编码方法论.mdc` into `.cursor/rules/` (project-level) or `~/.cursor/rules/` (global). Its frontmatter already sets `alwaysApply: true`, so it loads automatically.

**Claude Code**: drop `编码方法论.md` (the frontmatter-free version) into `~/.claude/rules/`. It loads by directory convention.

Both files are identical in content — only formatted for their respective platforms.

> **Note on language**: the rules file is written in Chinese. This is intentional and does **not** limit usage — current frontier models (Claude, GPT, Gemini, etc.) follow Chinese instructions and produce output in whatever language you work in. The rules govern the agent's *behavior*, not your conversation language. Feel free to prompt in English against these Chinese rules.

## Credits & sources

- The grilling discipline in the **Grilling** section is adapted from [Matt Pocock's grilling skill](https://github.com/mattpocock/skills) (`skills/productivity/grilling`). Shared understanding, branch-by-branch questioning, a recommended answer per question, and user-owned decision authority all come from his original.
- The "load context" step and the "project constitution" mechanism in **Make a Plan** are borrowed from [GitHub Spec Kit](https://github.com/github/spec-kit)'s constitution design.
- The deterministic-vs-semantic split in **Acceptance** draws on the LLM-as-a-Verifier three-way decomposition (Specification / Output / Errors).

## License

MIT — see [LICENSE](LICENSE). Use, modify, and redistribute freely.

