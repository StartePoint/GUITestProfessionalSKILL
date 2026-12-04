---
name: gui-test-professional
description: >-
  Delivers GUI automation and antifragile test governance from a provided source
  repository. Detects Web/Desktop/Hybrid surfaces and existing test stacks,
  then writes/runs/stabilizes UI tests; also performs automation value triage,
  flaky root-cause diagnosis, and self-healing credibility review. Use when the
  user asks for GUI/UI automation, E2E/UI tests, Playwright/Cypress/Selenium/
  Squish/WinAppDriver/Qt Test work, flaky UI failures, locator self-healing
  audits, or UI automation value assessment — especially when a git repo path
  or URL is supplied as the system under test.
license: Apache-2.0
---

# GUI Test Professional

以**被测源码仓库**为准，完成 GUI 自动化交付与抗脆弱治理。无默认被测平台、无默认框架：先探测，再跟随仓库既有栈执行。

## ACTION REQUIRED

1. `NOW`：确认用户已给出被测源码（本地路径或 git URL）。没有则先索取，禁止臆造仓库。
2. `NOW`：探测平台与测试栈（见下方「仓库探测」；细节读 [reference-detection.md](reference-detection.md)）。
3. `NEXT`：按任务分流 — 交付执行 / 价值体检 / flaky 诊断 / 自愈复核。
4. `ACT`：只使用探测到的栈与语言；仓库无测试栈时再提议引入，并征得用户同意。

## 输入要求

| 必需 | 说明 |
|------|------|
| 被测源码 | 本地 clone 路径，或可访问的 git URL（先 clone 再探测） |
| 任务意图 | 写跑用例 / 价值体检 / flaky 诊断 / 自愈复核 / 组合 |

| 可选 | 说明 |
|------|------|
| 环境 | URL、安装包路径、模拟器、设备、账号（密钥勿写入 skill 产出） |
| 范围 | 模块、页面、优先级、CI job 名 |
| 失败证据 | CI 日志、截图、trace、录像、自愈报告 |

缺少必需输入时：一次问清，不要假设平台。

## 仓库探测（强制）

在动手写/改测试前，输出一份简短 **Detection Report**：

```markdown
## Detection Report
- Repo: <path-or-url>
- GUI surface: Web | Desktop | Mobile-webview | Hybrid | Unknown
- Evidence: <关键文件/依赖，逗号分隔>
- Existing test stack: <framework + language + runner> | none
- Convention to follow: <目录/命名/配置文件>
- Gaps: <缺什么；若需引入新栈，待用户确认>
```

探测信号（摘要；完整清单见 [reference-detection.md](reference-detection.md)）：

- **Web**：`package.json` / `playwright.config.*` / `cypress.config.*` / Selenium / WebDriverIO；前端框架线索（React/Vue/Angular 等）
- **Desktop**：Qt/`CMakeLists`/`*.pro`、WPF/WinForms、Electron、`*.spec`+Squish、WinAppDriver、FlaUI
- **已有 UI 测**：`e2e/`、`ui-tests/`、`tests/e2e`、`specs/`、CI 中的 playwright/cypress/selenium job
- **语言**：跟随仓库主语言与现有测试语言；禁止无故换语言

`Unknown` 时：列出已排除项 + 需要用户补充的 1–3 个事实，停止大规模生成。

## 任务分流

| 用户意图 | 走哪条线 |
|----------|----------|
| 写/补/跑 GUI 自动化 | **A 交付执行**（可穿插价值门禁） |
| 哪些不该做 UI 自动化 | **B1 价值体检** |
| CI 挂了重跑又绿 | **B2 Flaky 诊断** |
| 自愈改过 locator | **B3 自愈复核** |
| 组合 | 先 Detection，再按顺序：价值 → 执行 → 诊断/复核 |

治理细则与输出模板见 [reference-governance.md](reference-governance.md)。示例话术见 [examples.md](examples.md)。

---

## A. 交付执行

### A0 价值门禁（轻量）

对拟自动化场景快速打标：`Do UI` / `Prefer API-or-component` / `Manual-only`。  
明显不该上 UI 的（纯样式、第三方黑盒、一次性格局）先告知，勿硬写。

### A1 跟随栈或引入栈

1. **有现成栈**：沿用其目录、fixture、Page Object/fixture 风格、断言库、报告与 CI 命令。
2. **无栈**：根据 Detection 提议最小引入方案（默认优先与仓库生态一致，例如 Node 前端 → Playwright；Python 后端+Web → Playwright Python 或仓库已用的 runner）。**等用户确认后再 scaffold。**
3. 不绑定单一全球默认框架。

### A2 编写原则（抗脆弱）

- Locator：角色/标签/测试 id > 稳定 CSS；禁止依赖易变绝对 xpath、样式类哈希、无语义下标。
- 等待：条件等待（可见/可点/网络闲/UI 状态）；禁止固定长 `sleep` 当主策略。
- 数据：可重置；测试间隔离；不用生产脏数据。
- 断言：断言用户可观察结果；少绑实现细节。
- 失败证据：截图 +（若栈支持）trace/录像；路径写进报告。
- 密钥：用环境变量/密钥库；禁止提交真实口令。

### A3 执行与修复环

```
写/改用例 → 按仓库脚本跑 → 失败则取证
  → 判定产品 bug vs 测试脆 vs 环境
  → 修产品或修测试 → 再跑 → 绿或升级为已知缺陷单
```

交付时附：

- 如何本地/CI 运行（引用仓库真实命令）
- 新增/修改文件列表
- 未覆盖风险与后续建议

---

## B. 抗脆弱治理

### B1 价值体检

输入：用例列表、目录或场景描述。  
输出：每条 `Keep UI` / `Demote` / `Drop` + 一句话理由 + 替代手段。  
优先砍：低风险×高维护、与 API 测重复、纯视觉无行为契约。

### B2 Flaky 根因诊断

输入：失败日志、重跑结果、截图/trace、相关用例代码。  
分类（可多选）：产品竞态 / 测试等待不足 / locator 漂移 / 共享状态污染 / 环境与并行 / 动画与时间 / 真回归。  
结论必须二选一主导：`Likely product` / `Likely test` / `Likely env`，并给出最小复现与修复建议。  
禁止在证据不足时武断「就是 flaky」。

### B3 自愈可信度复核

输入：自愈前后 locator、是否静默通过、同期产品变更。  
对每条自愈：`Accept` / `Tighten` / `Reject-as-masking-regression`。  
静默自愈且无人工 diff 审查的，默认高风险，要求补断言或冻结 locator。

---

## 硬性约束

- 无源码仓库 → 不开始交付。
- 不发明与仓库冲突的第二套并行框架（除非用户明确要求迁移）。
- 不把真实密钥写入仓库或报告。
- 不把「重跑就绿」直接当成可忽略；要诊断。
- 自愈不是成功标准；可维护的显式 locator 与断言才是。
- 本 skill 为通用公开能力，不嵌入任何私有产品内部约定。

## 完成定义

- Detection Report 已给出且与仓库事实一致。
- 执行类：用例可按仓库命令运行，失败有证据路径，脆点已处理或记为债。
- 治理类：每条结论有证据引用（文件/日志行/截图），有可执行下一步。
