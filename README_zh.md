# GUI Test Professional Skill

<p align="center">
  <a href="./README.md">English</a> | <b>简体中文</b>
</p>

面向被测对象执行 GUI 自动化的 **Agent Skill**——支持**源码仓**，或**黑盒**（网站 URL / 编译二进制 / 安装包）。不是独立的测试框架安装包。

`skills/gui-test-professional/` 下的技能正文以中文为主；本页为中文说明，英文版见 [README.md](./README.md)。

技能运行时会强制生成中文 **`目录说明.md`**（报告目录索引）。其余报告正文**默认英文**，除非用户明确要求中文。

## 安装

```bash
# Cursor（用户级）
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent cursor --scope user

# Claude Code
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent claude-code --scope user

# Codex
gh skill install StartePoint/GUITestProfessionalSKILL gui-test-professional --agent codex --scope user
```

也可克隆本仓库，让 Agent 指向 `skills/gui-test-professional/`。

手动拷贝示例：

- Cursor：`~/.cursor/skills/gui-test-professional/`
- Claude Code：`~/.claude/skills/gui-test-professional/`
- Codex：`~/.agents/skills/gui-test-professional/` 或 `$CODEX_HOME/skills/`

## 能做什么

- 从**被测仓库**或**运行时入口**（URL/二进制）探测 GUI 表面与测试栈（无硬编码默认平台）。
- 盘点**业务流**、功能点与控件（严格 P0/P1/P2；可选 L1–L3）；源码扫描或运行时探索；**编写、运行** E2E / UI 测试；业务流强制 **Interaction / Verification** 分离与类型化 Oracle。
- 可选：把自然语言验收场景映射为可重复自动化（而非一次性点选）。
- 可选套件：负向、角色、恢复、并发、兼容复跑、用户指定的**规模压测**与**浸泡**。
- 记录执行结果与缺口；报告目录须**用户确认**（未经同意不写入被测业务仓）。
- 始终产出中文 `目录说明.md`；报告正文默认英文（用户要求才用中文）。
- 可选：价值体检、flaky 诊断、自愈复核。

## 安全

压测、浸泡、杀进程 / 故障注入、批量造数可能损伤环境或数据。

- **仅使用隔离测试环境**——禁止生产。
- 破坏性 / 高负载动作须先列出风险并获得**明确同意**。
- 优先可丢弃数据；发现误连生产或主机资源濒临耗尽应立即停止。

## 许可证

Copyright 2026 StartePoint  
基于 Apache License 2.0 — 见 [LICENSE](LICENSE)。

## 参与贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。重要变更见 [CHANGELOG.md](CHANGELOG.md)。

## 技能目录

```
skills/gui-test-professional/
├── SKILL.md
├── reference-detection.md
├── reference-coverage.md
├── reference-automation-suites.md
├── reference-stress.md
├── reference-verification.md
├── reference-blackbox.md
├── reference-governance.md
└── examples.md
```
