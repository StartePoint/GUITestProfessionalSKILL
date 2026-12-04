---
name: gui-test-professional
description: >-
  Executes GUI test automation against a system under test that is either a
  source repository or a black-box entry (website URL, compiled binary, or
  installer). Detects Web/Desktop/Hybrid surfaces and test stacks; inventories
  business flows, features, and controls from source and/or runtime exploration;
  writes and runs E2E/UI suites with interaction/verification split and typed
  oracles (NoResponse, UnexpectedResult, DataInconsistency); supports optional
  natural-language scenarios mapped to durable automated tests; functional,
  negative, roles, recovery, concurrency, compat, user-specified stress/soak;
  records results and gaps; writes reports to a user-confirmed directory (not
  into the SUT repo unless allowed) with a Chinese directory index while report
  bodies default to English unless the user asks for Chinese. Also supports
  value triage, flaky diagnosis, and self-healing review. Use for GUI/UI/E2E
  work with Playwright, Cypress, Selenium, Squish, WinAppDriver, FlaUI, or Qt
  Test when a repo path, git URL, website URL, or desktop binary is provided.
license: Apache-2.0
---

# GUI Test Professional

**编写并执行** GUI 自动化。被测对象可以是：

| 模式 | 输入 |
|------|------|
| **源码模式** `source` | 本地仓路径或 git URL |
| **黑盒模式** `blackbox-*` | 网站 URL，或编译好的二进制/安装包 + 启动方式 |

无默认平台/框架：先探测，再跟已有栈或（经确认后）scaffold 的测试工程跑起来。黑盒细则见 [reference-blackbox.md](reference-blackbox.md)。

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

1. `NOW`：确认被测入口——**源码仓**，或 **URL**，或 **二进制/安装包+启动方式**。三者皆无则询问，禁止臆造。  
2. `NOW`：判定 `Mode=source|blackbox-web|blackbox-desktop|blackbox-mobile`；输出 Detection Report。  
3. `NOW`（黑盒）：确认**测试工程目录**与报告目录；验证入口可启动/可打开。  
4. `NOW`：Coverage Inventory——**业务流（BF）+ 功能点 + 控件**；源码模式扫仓库，黑盒模式**运行时探索** + 用户 NL/手册；Risk 按 [reference-coverage.md](reference-coverage.md) **§0**（就高不就低）。黑盒须标注 `CoverageBasis: runtime-explored`。  
5. `ACT`：先完成 **全部 P0（业务流 E2E + 功能/控件）** 门禁，再 P1→P2；跟测试工程命令跑；失败取证并修。  
6. `ACT`：用户要的规模/浸泡/角色/恢复等 → 先过「安全」确认 → 写跑（[reference-automation-suites.md](reference-automation-suites.md)、[reference-stress.md](reference-stress.md)）。  
7. `ACT`：跑不了的 → `UNTESTABLE.md`。禁止用空矩阵代替执行。  
8. `NOW/确认`：报告落盘目录——默认不写入被测业务仓；黑盒无业务仓时写入测试工程旁或用户指定目录。  
9. `ACT`：生成中文 **`目录说明.md`**（黑盒须写明模式）。  
10. 无测试栈/无测试工程 → 提议最小方案，**确认后再 scaffold**，然后写跑。

## 输入要求

**下列三选一（至少一项）：**

| 入口 | 说明 |
|------|------|
| 被测源码 | 本地路径或可访问 git URL |
| 网站 | 可访问的 http(s) URL |
| 桌面/安装包 | 二进制或安装包路径 + 如何启动 |

| 另需 | 说明 |
|------|------|
| 任务意图 | 默认：写跑功能自动化；可选规模/浸泡/治理等 |

| 可选 | 说明 |
|------|------|
| 环境 | 账号等（密钥不入库） |
| 范围 | 未指定则尽量全；黑盒以已探索+用户声明为界 |
| 规模/浸泡 | 用户给出的 N、时长；未给先问 |
| 测试工程目录 | 黑盒强烈建议给出；无则提议后确认 |
| 报告语言 | 正文默认英文；**目录说明固定中文** |
| 自然语言场景 | 黑盒尤为重要；映射为 BF + Oracle 后落成 E2E |

禁止用 skill 内置固定量级/时长顶替用户参数。  
业务流必须 **Interaction / Verification 分离**（[reference-verification.md](reference-verification.md)）。

## 探测

```markdown
## Detection Report
- Mode: source | blackbox-web | blackbox-desktop | blackbox-mobile
- Entry: <repo | url | binary>
- GUI surface: Web | Desktop | Mobile-webview | Hybrid | Unknown
- Evidence: <files or runtime>
- Existing test stack: <framework + language + runner> | none
- Test project root: <path>   # required for blackbox when scaffolding
- How to run: <commands>
- CoverageBasis: source | runtime-explored
- Gaps: 
```

源码信号：[reference-detection.md](reference-detection.md)。黑盒：[reference-blackbox.md](reference-blackbox.md)。

## 覆盖盘点

1. **Business Flow Inventory**：Interaction + 类型化 Oracle；E2E 必跑（Automate-UI）。  
2. **Feature / Control Inventory**：源码或运行时；黑盒不假装源码级无遗漏。  
3. 门禁：**P0 业务流 E2E → 其余 P0 → P1 → P2**；同档可 L1→L3。  

## 任务分流

| 意图 | 做什么 |
|------|--------|
| GUI 自动化 / 全量 / 未说明 | **A**（源码或黑盒） |
| 仅 URL / 仅 exe | **A + 黑盒**（[reference-blackbox.md](reference-blackbox.md)） |
| 价值 / flaky / 自愈 | **B** |
| 压力/规模 / 浸泡 | **C** |
| 「完整」自动化 | A + 用户点名的 C/附加套件 |

---

## A. 写用例并执行

1. `Automate-UI` 必须写跑；`Blocked`/`Manual-only` 进 UNTESTABLE。  
2. 业务流：E2E = Interaction + 类型化 Verification；详见 verification 参考。  
3. **源码模式**：跟随被测仓栈。**黑盒模式**：跟随/创建**测试工程**栈。  
4. 稳定 locator（黑盒优先 a11y/UIA 名）；条件等待；隔离数据；前后取证。  
5. 环：`写 → 跑 → 取证 → 归类 Oracle/产品/测试/环境 → 修 → 再跑`。  
6. 用户 NL → BF + Oracle → 可重复自动化（黑盒主路径尤依赖此）。

### 强制落盘

在**已确认的报告根目录**：

| 文件 | 作用 |
|------|------|
| `目录说明.md` | **中文**索引（强制；黑盒注明模式） |
| `DETECTION.md` | 含 Mode / Entry / CoverageBasis |
| `INVENTORY.md` | BF + 功能 + 控件 + Risk |
| `MATRIX.md` | 执行结果 |
| `UNTESTABLE.md` | 缺口 |
| `STRESS.md` / `SOAK.md` + results | 若执行 |

报告正文默认英文；`目录说明.md` 始终中文。

不合格：冒烟充数；无 BF/Oracle；缺 `目录说明.md`；黑盒却宣称源码级无遗漏全覆盖；未经同意写入业务仓。

---

## B. 治理（按需）

见 [reference-governance.md](reference-governance.md)。

---

## C. 规模与浸泡（执行）

用户指定 N/时长；大 N 用 bulk；见 [reference-stress.md](reference-stress.md)。黑盒无 bulk API 时高阶梯常为 Blocked 并写解除条件。

---

## 硬性约束

- 无源码且无 URL 且无任何可启动产物 → 不开始。  
- 黑盒必须有可验证的启动入口与确认的测试工程/报告目录。  
- 禁止对生产做压测/浸泡/故障注入；破坏性动作须事先同意。  
- 禁止冒烟冒充全量；禁止只点不验；禁止缺口只在聊天。  
- 禁止黑盒模式下声称「已覆盖源码中全部控件」。  
- 禁止违反 Risk §0；禁止缺中文 `目录说明.md`。  
- 禁止用 skill 内置固定量级顶替用户参数。

## 完成定义

- Mode 正确；入口可启动；Inventory + Matrix 为执行结果。  
- 黑盒：`CoverageBasis: runtime-explored`；未探索项 Deferred/UNTESTABLE。  
- P0 门禁完成方可称本轮 P0 完成。  
- 报告含中文 `目录说明.md`；回复含报告路径与复跑命令。
