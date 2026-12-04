---
name: gui-test-professional
description: >-
  Executes GUI test automation against a provided source repository. Detects
  Web/Desktop/Hybrid surfaces and the existing test stack; inventories business
  flows, features, and controls using the SUT domain model;   writes and runs E2E and UI suites with interaction/verification split and typed
  oracles (NoResponse, UnexpectedResult, DataInconsistency); supports optional
  natural-language scenarios mapped to durable automated tests; functional,
  negative, roles, recovery, concurrency, compat, user-specified stress/soak;
  records results and gaps; writes reports to a user-confirmed directory (not
  into the SUT repo unless allowed) with a Chinese directory index while report
  bodies default to English unless the user asks for Chinese. Also supports
  value triage, flaky diagnosis, and self-healing review. Use for GUI/UI/E2E
  work with Playwright, Cypress, Selenium, Squish, WinAppDriver, or Qt Test when
  a repo path or git URL is the system under test.
license: Apache-2.0
---

# GUI Test Professional

以**被测源码仓库**为准，**编写并执行** GUI 自动化。无默认平台/框架：先探测，再跟仓库栈跑起来。

**主业是自动化执行，不是堆砌管理文档。** 默认交付 = 可运行用例 + 真实跑过的结果；文档只服务执行（清单、矩阵结果、跑不动的缺口）。

## 安全（破坏性操作）

规模压测、浸泡、杀进程/断网/磁盘故障注入、并发抢锁、批量造数等可能占用资源、损坏测试数据或拖垮机器。

| 规则 | 要求 |
|------|------|
| 环境 | **仅**在用户确认的隔离环境（本地测试机、专用测试实例、可丢弃数据）。**禁止生产 / 正式业务库 / 共享不可恢复环境** |
| 事先确认 | 首次执行任一破坏性或高负载套件前，列出将做的动作与风险，**得到用户明确同意**后再跑 |
| 数据 | 使用可丢弃工程/账号/目录；禁止指向生产连接串；密钥不入库 |
| 中止 | 出现机器内存打满、磁盘将满、误连生产迹象 → **立即停止**并报告，不继续更高阶梯 |
| 默认 | 用户未要压测/浸泡/故障注入时，**不要主动**做杀进程或大规模造数 |

## ACTION REQUIRED

1. `NOW`：确认被测源码（路径或 git URL）。没有则问，禁止臆造。
2. `NOW`：Detection Report（平台 + 测试栈 + 如何运行）。
3. `NOW`：Coverage Inventory 三层强制——**业务流（BF）+ 功能点 + 控件**；Risk 按 [reference-coverage.md](reference-coverage.md) **§0 从严标准**标注（就高不就低；下调须用户书面同意）。
4. `ACT`：先完成 **全部 P0（业务流 E2E + 功能/控件）** 门禁，再 P1→P2；跟仓库命令；失败取证并修到稳或记缺陷。清单可一次列全，执行可分批。
5. `ACT`：用户要的规模/浸泡/角色/恢复等 → 先过「安全」确认 → 写成**可执行套件并跑**（[reference-automation-suites.md](reference-automation-suites.md)、[reference-stress.md](reference-stress.md)）。
6. `ACT`：跑不了的（含业务流）→ `UNTESTABLE.md`（原因 + 解除条件）。禁止用空矩阵文档代替执行。
7. `NOW/确认`：报告落盘目录——**默认不写入被测业务仓**；用户指定、或工作区产物目录；仅当用户同意才写入被测仓（见 [reference-coverage.md](reference-coverage.md)「产出落盘位置」）。
8. `ACT`：在报告根目录生成中文 **`目录说明.md`**（见下方「报告语言与目录说明」）。
9. 无测试栈 → 提最小引入方案，**确认后再 scaffold**，然后马上写跑。

## 输入要求

| 必需 | 说明 |
|------|------|
| 被测源码 | 本地路径或 git URL |
| 任务意图 | 默认：写跑功能自动化；可选规模/浸泡/治理等 |

| 可选 | 说明 |
|------|------|
| 环境 | 启动方式、账号（密钥不入库） |
| 范围 | 未指定 = 全仓清单；执行仍按 P0→P2 |
| 规模/浸泡 | **用户给的** N、时长、负载；未给先问 |
| 兼容/角色 | 目标环境、测试账号 |
| 报告语言 | 未指定时：正文默认英文；**目录说明固定中文** |
| 自然语言场景 | 可选；拆成 BF 的 Interaction + Verification 后落成可重复 E2E |

未限范围时：全量清单（含**全部业务流**）+ 自动化执行，禁止只交冒烟或只测散点控件。  
禁止用 skill 内置固定量级/时长替换用户未给出的参数。  
业务流必须 **Interaction / Verification 分离**，Oracle 类型见 [reference-verification.md](reference-verification.md)。

## 仓库探测

```markdown
## Detection Report
- Repo: 
- GUI surface: Web | Desktop | Mobile-webview | Hybrid | Unknown
- Evidence: 
- Existing test stack: <framework + language + runner> | none
- How to run: <仓库真实命令>
- Gaps: 
```

细节：[reference-detection.md](reference-detection.md)。

## 覆盖盘点 → 为了跑全

模板：[reference-coverage.md](reference-coverage.md)。

1. **Business Flow Inventory**：每条端到端业务流一行；含 Interaction 步骤 + 带类型的 Verification Oracle；`Automate-UI` 必须有跨界面 E2E 并跑通。  
2. **Feature / Control Inventory**：功能点与控件；防漏测与深度覆盖。  
3. 执行顺序与门禁：**P0 业务流 E2E → 全部其余 P0 → P1 → P2**（Risk 见 coverage §0）；同档可按 Difficulty L1→L3 安排。  

大仓：清单一次列全；执行分批。禁止「控件都点了、业务流没串」或「只点不验」。禁止 P0 未完成即宣称交付完成。

## 任务分流

| 意图 | 做什么 |
|------|--------|
| GUI 自动化 / 全量 / 未说明 | **A 写跑：业务流 E2E + 功能/控件** |
| 价值 / flaky / 自愈 | **B** |
| 压力/规模 | **C** 造数 + 探针 + 跑指标 |
| 浸泡 soak | **C** 的 soak 套件，跑满用户时长 |
| 负向/角色/恢复/并发/兼容/键盘… | 并入 A，按 [reference-automation-suites.md](reference-automation-suites.md) **写跑** |
| 「完整」自动化 | A 全量执行 + 用户点名的 C/附加套件；**不**为每个主题强制产制度文档 |

---

## A. 写用例并执行

1. 分类：`Automate-UI` 必须写跑；`Blocked`/`Manual-only` 进 UNTESTABLE。  
2. **业务流**：每条 BF 用 E2E 贯穿 **Interaction**；**Verification** 用类型化 Oracle 断言（含跨页 `DataInconsistency` 若适用）；单页用例不能替代该 BF。详见 [reference-verification.md](reference-verification.md)。  
3. 跟栈：目录、fixture、断言、报告命令一致。  
4. 原则：稳定 locator；条件等待；隔离数据；可观察断言；关键步骤前后取证（截图/trace）。  
5. 环：`写 → 按仓库命令跑 → 失败取证 → 归类 Oracle 类型与产品/测试/环境 → 修 → 再跑`。  
6. 附加套件（负向、角色、恢复…）能自动化就写进同一测试工程并执行。  
7. 用户若给自然语言场景：映射为 BF + Oracle 后落成可重复自动化，而非一次性点选。

### 强制落盘（精简）

在**已确认的报告根目录**下写入（文件名可固定；根目录勿默认等于被测仓）：

| 文件 | 作用 |
|------|------|
| `目录说明.md` | **中文**目录索引：每个文件/子目录是什么、何时查看（强制） |
| `DETECTION.md` | 探测与如何跑 |
| `INVENTORY.md` | **业务流 + 功能点 + 控件** + Risk |
| `MATRIX.md` | BF/F/C 对应用例与 **Pass/Fail/Skip（已执行）** |
| `UNTESTABLE.md` | 未自动化（含业务流）：原因/证据/解除条件 |
| `STRESS.md` + `stress-results/` | 仅跑过规模时 |
| `SOAK.md` + `soak-results/` | 仅跑过浸泡时 |

可选：用户明确要求时，再补兼容单元格结果表等——**必须带本次执行记录**，禁止空模板。

### 报告语言与目录说明

| 产出 | 默认语言 | 说明 |
|------|----------|------|
| `目录说明.md` | **始终中文** | 给人快速看懂报告目录；随本次实际生成的文件更新 |
| `DETECTION` / `INVENTORY` / `MATRIX` / `UNTESTABLE` / `STRESS` / `SOAK` 等 | **默认英文** | 除非用户明确要求中文正文 |
| 聊天回复摘要 | 跟随用户语言 | 可中文摘要 + 指向报告路径 |

`目录说明.md` 最低内容：报告根路径、生成时间、本次范围、文件列表（中文一句话说明）、如何打开/跑测试的命令指针、P0/P1/P2 结果摘要。模板见 [reference-coverage.md](reference-coverage.md)。

不合格：只有 `*_smoke` + 聊天「后续未测」；或大量文档却无真实执行；或**无业务流清单 / P0 业务流无 E2E 结果**；或**未经同意写入被测业务仓**；或**缺少中文 `目录说明.md`**。

---

## B. 治理（按需）

B1 价值、B2 Flaky、B3 自愈——见 [reference-governance.md](reference-governance.md)。服务稳定执行，不替代跑套件。

---

## C. 规模与浸泡（执行）

- 规模：用户指定的 N；大 N 用 bulk；UI 探针；跑出指标。  
- 浸泡：用户指定的时长 + 负载循环；采样内存/CPU/稳定性。  
- 详见 [reference-stress.md](reference-stress.md) 与 suites 中规模/浸泡节。  
- 禁止捏造任何固定默认绝对量级。

---

## 硬性约束

- 无仓库不开始；不另起冲突框架；密钥不入库。  
- **先跑起来**：本回合应以用例执行结果为主；文档服务于结果。  
- **禁止对生产或未确认环境**做压测、浸泡、杀进程、故障注入、批量破坏性写。  
- 禁止在用户未同意时主动执行破坏性/高负载套件。  
- 禁止冒烟冒充全量；禁止漏列业务流/控件；禁止缺口只在聊天。  
- 禁止用单页控件用例冒充业务流已覆盖；每个 `Automate-UI` 的 BF 必须有 E2E 执行结果。  
- 禁止业务流只有 Interaction、没有可自动化 Verification Oracle；禁止断言点零取证。  
- 禁止未经用户同意，把报告/清单默认提交进被测业务仓库。  
- 禁止把某一垂直领域对象链（或示例叙事）当成所有仓库的默认模型。  
- 禁止违反 Risk §0：存疑标低、擅自下调 P0、P0 门禁未完即宣称交付完成。  
- 禁止用探索式记录、干系人一页纸、CI 政策说明书等**非执行产出**充当交付主体。  
- 禁止用 skill 内置固定量级/时长顶替用户参数；UI 造数不可行则 bulk 或 UNTESTABLE。  
- 禁止缺少中文 `目录说明.md`；禁止在用户未要求时把报告正文强制改成中文（目录说明除外）。

## 完成定义

- 业务流 / 功能点 / 控件三层清单完整；`Automate-UI` 已写入并**已运行**；Matrix 为执行结果。  
- Risk 标注符合 §0；回复含 P0/P1/P2 分别通过率。  
- **P0 门禁**：全部 P0 业务流 E2E + 全部 P0 功能/控件为 Pass/Fail/Blocked（Blocked 须在 UNTESTABLE）后，方可称本轮 P0 完成。  
- 覆盖率 = 通过数/清单数（含 BF）；未跑批次保留在清单（Deferred），不得静默消失。  
- 用户要求的规模/浸泡/附加套件已执行或进 UNTESTABLE。  
- 报告根目录含最新中文 **`目录说明.md`**；正文语言符合约定（默认英文）。  
- 回复给出：运行命令、结果摘要（突出业务流 E2E）、**报告根目录路径**、新增测试文件列表。
