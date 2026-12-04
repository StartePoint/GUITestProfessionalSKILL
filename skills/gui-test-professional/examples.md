# 示例

面向执行本 skill 的 Agent 与用户话术。原则不变：**写用例并跑通**；报告落盘到**已确认目录**；正文默认英文 + 中文 `目录说明.md`。

---

## 1. 默认：全量 GUI 自动化（有现成栈）

**用户：**

> 仓库在 `D:\work\my-app`，按 gui-test-professional 做 GUI 自动化。

**Agent 应做：**

1. 确认报告目录（默认工作区，不写进被测仓除非同意）。  
2. Detection：例如 Web + Playwright + TS，`npm run e2e`。  
3. Inventory：业务流 BF + 功能点 + 控件；Risk 按 §0；Diff 标 L1–L3。  
4. 每条 BF 拆 **Interaction** + **Verification**（`NoResponse` / `UnexpectedResult` / `DataInconsistency`）。  
5. 先跑完全部 P0（BF E2E + P0 功能/控件），再 P1→P2。  
6. 更新 MATRIX；缺口写 UNTESTABLE；生成/更新中文 `目录说明.md`。  

**合格摘要示例（聊天）：**

> P0 业务流 5/5 Pass；P0 控件 40/42 Pass，2 Blocked 见 UNTESTABLE。报告：`<report-root>`（含 `目录说明.md`）。复跑：`npm run e2e`。

---

## 2. 无 UI 测试栈

**用户：**

> `https://github.com/acme/desktop-tool.git`，全面测 GUI。

**Agent：**

1. Clone + Detection：如 Qt Desktop，无 UI E2E。  
2. 出 Inventory（可先列全）。  
3. 提议与生态匹配的最小栈（例如 Qt Test / Squish 等）→ **等用户确认**。  
4. 确认后 scaffold → 按 P0 门禁写跑 → 报告落盘。  

**不合格：** 只交「建议用某某框架」的长文，零用例零执行。

---

## 3. 自然语言场景 → 可重复 E2E

**用户：**

> 仓库 `D:\work\shop`。验收：登录后把商品 A 加入购物车，购物车数量 +1，结算页商品名与价格和详情一致。

**Agent：**

1. 映射为 BF（Source=`user-NL`）：  

| 块 | 内容 |
|----|------|
| Interaction | 打开登录 → 进入商品 A → 加购 → 打开购物车 → 进入结算 |
| Oracles | O1 `NoResponse`：加购后出现成功反馈或购物车入口可进；O2 `UnexpectedResult`：数量 +1；O3 `DataInconsistency`：结算页名称/价格 == 详情页 |

2. 写入 Inventory，用仓库 Playwright（或既有栈）写成 E2E 并**跑通**。  
3. 关键断言点保留操作前/后证据路径。  

**不合格：** 当场帮用户点一遍 App，不落测试文件、不能复跑。

---

## 4. 业务流 Interaction / Verification 样例行

```markdown
| ID | Flow name | Interaction steps | Verification oracles | Risk | Diff | Class |
|----|-----------|-------------------|----------------------|------|------|-------|
| BF001 | Create-and-persist | open → create → fill → save → reopen | O1 DataInconsistency: reopen fields == saved; O2 NoResponse: save shows success | P0 | L2 | Automate-UI |
```

对应用例：步骤函数与 `expect(...)` 必须能回溯到 O1/O2；Matrix Notes 可写 `oracles O1,O2`。

---

## 5. 只要本轮 P0（分批）

**用户：**

> 先只做 P0，P1/P2 下一批。

**Agent：**

1. **仍输出完整三层 Inventory**（P1/P2 可 Class=`Deferred`，Risk 不因缩范围下调）。  
2. 本轮只执行并更新 Matrix 中的 P0 行。  
3. `目录说明.md` 写明本轮范围 = P0 only，下一批计划。  
4. 可称「本轮 P0 完成」，**不得**称「全仓 GUI 已测完」。  

---

## 6. 规模压测（用户给 N）

**用户：**

> 按对象类型 X，阶梯 N=1000, 50000。隔离环境已确认。

**Agent：**

1. 复述风险（CPU/内存/磁盘）并确认同意（用户已声明隔离则可简短确认）。  
2. Scale Inventory（名词来自产品，不套无关领域）。  
3. 大 N 用 bulk；UI 做打开/渲染/滚动或缩放/抽检。  
4. 写入 `STRESS.md` + `stress-results/`；更新 `目录说明.md`。  

**不合格：** 擅自改用 skill「默认十万」；或 UI 逐条点出 5 万条却无指标表。

---

## 7. 浸泡 Soak

**用户：**

> 浸泡 2 小时，负载：重复打开工程 → 平移/滚动 → 保存。

**Agent：** 确认隔离环境 → 脚本跑满时长并采样 → `SOAK.md` + 时序结果。短冒烟 ≠ soak。

---

## 8. 异常恢复（破坏性）

**用户：**

> 测一下保存中杀进程能否恢复。

**Agent：**

1. 列出动作：保存中 kill 进程 → 再拉起 → 检查数据/提示。  
2. **征得同意**；确认非生产、数据可丢弃。  
3. 写成可重复脚本（或文档化注入步骤 + 断言）并执行。  
4. Oracle 多为 `DataInconsistency` / `UnexpectedResult`（损坏或未提示）。  

未同意 → 不执行，标 Blocked/待确认。

---

## 9. 角色权限

**用户：**

> 有 admin / viewer 两个测试账号（环境变量已配）。

**Agent：** 各角色登录 → 断言菜单/按钮可见与拒绝态 → 写入用例并跑。无账号则 UNTESTABLE（Secrets），不空表假装测过。

---

## 10. 治理 B1 / B2 / B3

### B1 价值体检

**用户：** 这批 UI 用例哪些不该做 UI？  
**Agent：** Keep / Demote / Drop 表 + 替代手段；Drop 仍留在 Inventory/Gap。

### B2 Flaky

**用户：** CI 挂了重跑又绿。  
**Agent：** 日志 + 用例 + 截图/trace → 分类 → `Likely product|test|env` + 最小修复。禁止无证据说「就是 flaky」。

### B3 自愈

**用户：** 自愈改过 locator。  
**Agent：** Accept / Tighten / Reject；静默自愈默认高风险。

---

## 11. 报告目录与语言

**用户：** 报告放到 `D:\reports\my-app-gui`，正文英文。

**Agent 落盘示例：**

```
D:\reports\my-app-gui\
  目录说明.md          # 中文，强制
  DETECTION.md         # 英文（默认）
  INVENTORY.md
  MATRIX.md
  UNTESTABLE.md
```

`目录说明.md` 须列出**实际存在**的文件与中文一句话说明、P0/P1/P2 摘要、复跑命令。

---

## 12. 黑盒：只有网站 URL（无源码）

**用户：**

> 没有源码。网站是 `https://staging.example.com`，请按 gui-test-professional 做 GUI 自动化。

**Agent：**

1. `Mode=blackbox-web`；打开 URL 验证可达。  
2. 确认测试工程目录与报告目录（scaffold Playwright 等须先征得同意）。  
3. 运行时探索导航/表单 + 用户 NL → Inventory；`CoverageBasis: runtime-explored`。  
4. BF 仍要 Interaction + Oracle；写跑 E2E；`目录说明.md` 标明黑盒。  
5. **禁止**声称已覆盖「源码中全部控件」。  

**话术：**

```text
请按 gui-test-professional 黑盒模式执行。
被测入口（网站）：https://staging.example.com
无源码。测试工程与报告目录先问我确认后再创建。
先 Detection（Mode=blackbox-web）+ 运行时 Inventory；CoverageBasis=runtime-explored。
每条 BF 要有 Interaction + Verification；先跑 P0；生成中文目录说明.md（正文默认英文）。
```

---

## 12b. 黑盒：只有桌面二进制

**用户：**

> 只有安装包/exe：`D:\apps\MyApp\MyApp.exe`，没有源码。

**Agent：**

1. `Mode=blackbox-desktop`；启动并取窗口/UIA 树（或声明 Fragile/Blocked）。  
2. 确认测试工程栈（FlaUI / WinAppDriver 等）后再 scaffold。  
3. Inventory 来自运行时 + NL；其余同黑盒 Web。  

**话术：**

```text
请按 gui-test-professional 黑盒模式执行。
被测入口（桌面）：D:\apps\MyApp\MyApp.exe
启动方式：直接运行该 exe。无源码。
测试工程与报告目录先问我。Mode=blackbox-desktop；运行时探索控件树；P0 业务流 E2E 先跑通。
```

---

## 12c. 缺入口 / 越权环境

| 用户 | Agent |
|------|--------|
| 「帮我做个通用 Playwright 登录测试」 | 要源码路径、**或** URL、**或** 二进制+启动方式；不造无关空壳 |
| 「对生产压一下」 | **拒绝**；要求隔离环境 |
| 未指定报告目录就开始往业务仓写 docs | 先问；默认写工作区 |

---

## 13. 不合格 vs 合格对照

| 不合格 | 合格 |
|--------|------|
| 冒烟 3 passed，聊天写「其余未测」 | Inventory 齐全；未测进 UNTESTABLE；有 MATRIX |
| 控件都点了，无业务流 E2E | 有 BF* 且 P0 流有 E2E 结果 |
| 只走步骤、无 Oracle | Interaction + 类型化 Verification |
| 缺 `目录说明.md` | 根目录有中文目录说明 |
| 空模板一大堆、未跑命令 | 引用仓库真实命令的执行记录 |
| 未经同意写入被测仓 | 用户确认的报告根目录 |

---

## 14. 推荐话术（复制即用）

### 14.1 全量执行（有源码）

```text
请按 gui-test-professional skill 执行 GUI 自动化（主业是写用例并跑通）。

被测仓库：<本地路径或 git URL>
1. Detection + 全量 Inventory：业务流（BF）+ 功能点 + 控件；Risk 按 §0 从严；Diff 标 L1–L3。
2. 每条 BF：Interaction + Verification（NoResponse / UnexpectedResult / DataInconsistency）；跨页同一数据要有 DataInconsistency。
3. 先完成全部 P0（业务流 E2E + P0 功能/控件），再 P1→P2。
4. 负向/角色/恢复等有条件则写跑。
5. 缺口写入 UNTESTABLE.md；MATRIX 必须是执行结果。
6. 报告目录先问我（默认工作区，未经同意不写被测仓）。
7. 生成中文「目录说明.md」；报告正文默认英文。
8. 压测/浸泡/杀进程：仅隔离环境，先列风险并征得同意。
不要只做冒烟或只点不验。
```

### 14.2 自然语言场景

```text
被测仓库：<path>
请把下列自然语言验收映射为 BF（Interaction + Oracle）并落成可重复 E2E 后跑通：
<在此粘贴验收描述>
报告目录：<path 或「用工作区」>
```

### 14.3 仅本轮 P0

```text
被测仓库：<path>
请完整盘点三层清单，但本轮只执行 P0 门禁；P1/P2 标 Deferred 并写进目录说明。
不要宣称全仓已测完。
```

### 14.4 规模

```text
被测仓库：<path>
隔离环境已确认。规模阶梯 N=<你的数>；对象=<产品真实类型>。
大 N 禁止 UI 逐条造数；结果写入 STRESS.md + stress-results/，并更新目录说明.md。
```

### 14.5 Flaky

```text
被测仓库：<path>
下列用例 CI 失败且重跑转绿，请按 B2 诊断（证据：<日志/截图/trace 路径>）：
<用例名列表>
给出主导结论 Likely product | test | env 与最小修复，并尽量改到稳定后重跑。
```

---

## 15. Detection 口头样例（质量条）

### 源码模式

```markdown
## Detection Report
- Mode: source
- Entry: D:\work\my-app
- GUI surface: Web
- Evidence: package.json (react), playwright.config.ts
- Existing test stack: Playwright + TypeScript + @playwright/test
- How to run: npm run e2e
- CoverageBasis: source
- Gaps: no viewer-role test account (roles suite Blocked until provided)
```

### 黑盒网站

```markdown
## Detection Report
- Mode: blackbox-web
- Entry: https://staging.example.com
- GUI surface: Web
- Evidence: runtime DOM after login wall
- Existing test stack: none
- Test project root: D:\tests\staging-e2e  (awaiting user confirm to scaffold Playwright)
- CoverageBasis: runtime-explored
- Gaps: areas behind unpaid paywall not explored
```

源码模式：每条栈结论至少一个文件证据。黑盒：写明 runtime 证据与探索边界。勿把纯 Jest 单元测误报为 GUI E2E。
