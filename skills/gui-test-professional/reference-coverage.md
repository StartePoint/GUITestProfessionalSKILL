# 全量覆盖盘点与缺口文档

交付执行默认走全量覆盖。本节提供强制模板。

## 产出落盘位置（强制先确认）

清单 / 矩阵 / 缺口等**必须落盘为文件**，但**默认不要擅自写入被测业务仓库**。

按以下优先级选择目录，并在 Detection 或开干前向用户确认（用户已指定则从其指定）：

1. 用户明确给出的报告目录  
2. 当前 Agent 工作区或会话产物目录（不污染被测仓）  
3. **仅当用户同意**写入被测仓时：优先其已有测试文档目录，否则可用 `docs/gui-coverage/`

回复中必须给出实际路径。聊天里的「未覆盖」子弹 ≠ 落盘。

### 报告语言

| 文件 | 语言 |
|------|------|
| `目录说明.md` | **始终中文** |
| 其余报告正文（DETECTION / INVENTORY / MATRIX / UNTESTABLE / STRESS / SOAK 等） | **默认英文**；仅当用户明确要求时用中文 |

### 中文目录说明（强制）

每次有报告产出时，在报告根目录写入或更新 `目录说明.md`：

```markdown
# 测试报告目录说明

- 报告根目录：`<path>`
- 生成/更新时间：`<timestamp>`
- 被测仓库：`<sut>`
- 本轮范围：`<scope / batch / Risk focus>`

## 文件说明

| 路径 | 说明 |
|------|------|
| DETECTION.md | 平台与测试栈探测、如何运行 |
| INVENTORY.md | 业务流 / 功能点 / 控件清单与 Risk |
| MATRIX.md | 自动化执行结果（Pass/Fail/Skip） |
| UNTESTABLE.md | 未能自动化项及原因、解除条件 |
| STRESS.md | 规模压测（若本轮执行） |
| stress-results/ | 压测原始指标与证据 |
| SOAK.md | 浸泡测试（若本轮执行） |
| soak-results/ | 浸泡原始指标与证据 |

（只列出**实际存在**的文件；未生成本轮的文件不要列入。）

## 结果摘要

- P0：通过 x / 合计 y（Blocked z）
- P1 / P2：…
- 业务流 E2E：…

## 如何复跑

`<仓库真实命令或脚本>`
```

**反例：** 只在聊天写未测项、无文件 → 不合格。缺 `目录说明.md` → 不合格。

**三层清单均强制：** 业务流（端到端）→ 功能点 → 控件。只点控件、不串业务流 = 不合格。

**清单与执行分离：** 三层清单必须尽量列全；本轮自动化按 Risk **P0→P1→P2 分批执行**。未跑完的项不得删出清单，标 `Deferred`（须有下一批）或 `Blocked`/`UNTESTABLE`。

## 0. Risk 分级标准（强制、从严）

`Risk` 由执行本 skill 的 Agent 在 Inventory 时标注，写入每条 BF/F/C 的 `Risk` 列。  
**用途：** 仅决定执行顺序与本轮门禁，**不表示**可以永久不测。

### 0.1 谁有权改

| 动作 | 规则 |
|------|------|
| Agent 初标 | 必须对照下方硬条件，并在 Notes/证据中写明命中的条件编号（如 `P0-R3`） |
| 上调（P2→P1→P0） | Agent 或用户随时可上调；上调无需额外批准 |
| 下调（P0→P1→P2） | **默认禁止**。仅当用户**明确书面同意**下调，并记录理由与证据后，方可下调 |
| 存疑 | **就高不就低**：无法证明可降级时，标 P0（业务流/写路径）或至少 P1（其余），禁止凭感觉标 P2 |

### 0.2 P0 — 命中任一条即为 P0

以下条件编号供引用。**命中 ≥1 条 → 必须 P0**，不得标 P1/P2。

| ID | 条件（有源码/文档/UI 证据） |
|----|---------------------------|
| P0-R1 | 身份认证 / 会话 / 登录登出 / 锁屏 / 凭证变更 |
| P0-R2 | 授权与权限：角色切换、ACL、越权相关可见性或操作 |
| P0-R3 | 创建/修改/删除/归档会**持久化**到磁盘、数据库或远端的数据 |
| P0-R4 | 保存、提交、下发、发布、同步、导入覆盖、恢复备份等**提交类**操作 |
| P0-R5 | 资金、计费、订单、许可证、合规审计、隐私数据导出 |
| P0-R6 | 安全相关：密钥/证书、加密、安全策略、危险权限授予 |
| P0-R7 | 产品主路径：首次运行向导、核心对象「从创建到可用」的主旅程（手册/首页主 CTA/主菜单第一层级核心项） |
| P0-R8 | 失败会导致**不可用或数据损坏**的操作（崩溃恢复、强制解锁、修复库、迁移） |
| P0-R9 | 业务流 BF：步骤中任一关键控件/功能为 P0，或终态依赖持久化正确性 → **整条 BF 必须 P0** |
| P0-R10 | 控件：处于某条 P0 业务流的**关键路径**上（缺它则流走不通）→ 该控件必须 P0 |

### 0.3 P1 — 须同时满足

标 P1 必须**全部**满足：

1. **不命中**任何 P0-R*  
2. 属于常用能力：二级常用菜单、列表过滤/排序/搜索、非破坏性导出预览、常见偏好设置、非主路径但周常使用的编辑  
3. 失败会明显影响效率或正确展示，但**一般不导致**持久化损坏或安全失效（有证据）

不确定是否「常用」→ **标 P0 或向用户确认**，禁止直接 P2。

### 0.4 P2 — 极严；须同时满足

标 P2 必须**全部**满足，并在证据中逐条勾过：

1. **不命中**任何 P0-R*，也**不满足** P1 的「常用」判定  
2. 满足以下至少一类，且有证据：纯关于/版本信息、装饰性主题预览、隐藏 debug 入口（非生产路径）、极少使用的高级专家项且文档标明 optional、只读帮助链接且无状态变更  
3. **不**出现在任何 P0/P1 业务流的关键步骤上  
4. 失败不影响主路径可用性与数据完整性  

凡「可能有人会用到但说不清频次」→ **至少 P1**，禁止 P2。  
Agent 将某条标为 P2 时，Inventory Notes 必须写：`P2 rationale: …` + 排除了哪些 P0/P1。

### 0.5 执行门禁（与分级绑定）

1. 清单可一次列全；执行必须先完成：**全部 P0 业务流 E2E** + **全部 P0 功能/控件**（Pass/Fail/Blocked）。  
2. 在 P0 门禁未完成前，**不得**宣称本轮 GUI 自动化交付完成；P1/P2 可进入下一批。  
3. 用户书面缩范围时：范围外标 `Deferred`，**Risk 级别本身不因缩范围而下调**。  
4. Matrix 须能按 Risk 过滤统计；回复中分别给出 P0 / P1 / P2 通过率。

### 0.6 自检（Risk）

- [ ] 每条 Risk 有条件编号或 P2 rationale  
- [ ] 无「存疑却标 P2」  
- [ ] 无未经用户同意的下调  
- [ ] 含持久化/权限/主路径的项均为 P0  
- [ ] P0 门禁完成前未宣称交付完成  

## 1. 业务流清单（强制）

跨界面/跨模块的用户旅程与业务闭环。来源（按证据）：

1. 产品主路径：向导、手册用例、README 场景、菜单「新建…」链条
2. 路由/窗口跳转图、状态机、关键用例文档
3. 数据闭环：创建 → 编辑 → 保存/下发 → 查询/回显 → 删除或归档
4. 角色差异导致的不同主路径（有则分行）
5. 用户提供的**自然语言验收描述**（可选）：映射为 BF，Source=`user-NL`（见 [reference-verification.md](reference-verification.md)）

每条 BF **必须拆开 Interaction（怎么点）与 Verification（怎么验）**，细节与 Oracle 类型见 [reference-verification.md](reference-verification.md)。

```markdown
## Business Flow Inventory
- Repo: 
- Generated: <date>

| ID | Flow name | Interaction steps (ordered) | Verification oracles (typed) | Involved F/C | Source evidence | Risk | Diff | Class | Case IDs |
|----|-----------|----------------------------|------------------------------|--------------|-----------------|------|------|-------|----------|
| BF001 | Create-and-persist primary entity | open → create → edit → save → reopen | O1 DataInconsistency: fields after reopen == saved input; O2 NoResponse: save shows success UI | F0xx, C0xx | src/... or user-NL | P0 | L2 | Automate-UI | E2E-... |
```

`Diff` = Difficulty `L1`/`L2`/`L3`（交互复杂度；与 Risk 独立，见 verification §6）。  
`Verification oracles` 每条须带类型：`NoResponse` | `UnexpectedResult` | `DataInconsistency`。

示例仅说明表格用法；步骤与实体名**按被测产品**填写，勿把某一垂直领域链条当成全局默认。

硬规则：

1. **每条业务流至少一条可运行的跨界面 E2E 用例**（Class=`Automate-UI` 时必须写跑）。禁止只用单页控件点击冒充该流已测。
2. Interaction 须有序；Verification **至少 1 条**可自动化 Oracle；禁止「只操作不断言」。
3. 涉及多处展示同一数据时，至少 1 条 `DataInconsistency` Oracle。
4. `Involved` 可链到 Feature/Control ID；分支流（成功/校验失败/取消/权限拒绝）单独成行或子行 `BF001a`。
5. 跑不了的业务流 → `UNTESTABLE`，Reason 写清；不得从清单删除。
6. 执行顺序：先跑完所有 **P0 业务流 E2E** 与 P0 功能/控件，再铺 P1→P2（见 §0）。同优先级时可先 L1 后 L3 以加快反馈。
7. 业务流 Risk 按 §0.2–0.4 标注；命中 P0-R9 时整条不得低于 P0。

## 2. 功能点清单

```markdown
## Feature Inventory
- Repo: 
- Generated: <date>
- Scope: full | module=<name>

| ID | Module | Feature | Entry (route/menu/window) | Expected user-visible result | Source evidence | Risk | Class | Case IDs |
|----|--------|---------|---------------------------|------------------------------|-----------------|------|-------|----------|
| F001 | Auth | Login | /login | 进入首页并显示用户名 | src/.../Login.tsx | P0 | Automate-UI | TC-... |
```

`Risk`：严格按 **§0**；Notes 或同表旁注须含条件编号（如 `P0-R3`）或 `P2 rationale`。

`Class` 取值：`Automate-UI` | `Automate-UI-Fragile` | `Prefer-API-or-Component` | `Manual-only` | `Blocked` | `Deferred`。

## 3. 控件清单

每个可交互控件一行。同一控件多状态（禁用/隐藏/校验错误）可用子行 `C012a` 或在 Notes 写明，但**不得省略**。

```markdown
## Control Inventory
| ID | Page / Window | Control | Type | Primary actions | Visibility / enablement rules | Source evidence | Risk | Class | Case IDs |
|----|---------------|---------|------|-----------------|-------------------------------|-----------------|------|-------|----------|
| C001 | Login | Submit | button | click | 表单校验通过后可点 | src/.../LoginForm.tsx:88 | P0 | Automate-UI | TC-... |
| C002 | Login | Password | input | type, clear, reveal | 始终可见 | ... | P0 | Automate-UI | TC-... |
```

### 必须扫描的控件类型（有则入表）

- 导航：链接、菜单、面包屑、tab、步进器
- 输入：text、password、textarea、number、search
- 选择：select/combobox、checkbox、radio、switch、segmented
- 触发：button、icon-button、toolbar、context menu、快捷键绑定的命令
- 容器动作：dialog/modal、drawer、popover、tooltip 触发器
- 数据：table 行内操作、分页、排序、过滤、树节点展开/选择
- 媒体/文件：upload、download、预览打开/关闭
- 图形：canvas/svg 上的可点热区、自定义控件（标 Fragile 亦可）
- 系统壳：托盘、系统菜单、多窗口切换（Desktop）

静态纯展示文本/装饰图：可不建 Control 行，但若绑定点击行为则必须建。

## 4. 覆盖矩阵

```markdown
## Coverage Matrix
| Inventory ID | Title | Class | Automation status | Test file / name | Last run | Evidence | Notes |
|--------------|-------|-------|-------------------|------------------|----------|----------|-------|
| BF001 | Create-and-persist primary entity | Automate-UI | Pass | e2e/flows/create_persist.spec.ts | ... | ... | E2E; oracles O1,O2 |
| F001 | Login | Automate-UI | Pass | e2e/login.spec.ts | ... | trace/... | |
| C015 | Export CSV | Blocked | Skip | — | — | — | see U-003 |
```

`Automation status`：`Pass` | `Fail` | `Skip` | `Not-written`。  
完成定义：范围内 **BF / F / C** 均不得长期残留 `Not-written`；结束时要么 Pass/Fail，要么 Skip 并链到 Untestable ID。  
**所有 `Automate-UI` 的 BF\* 必须有 E2E 运行结果**，否则整体不合格。

## 5. 无法测试 / 缺口报告（强制）

凡未纳入可运行 UI 自动化的**业务流**、功能点或控件，必须入表。文件名建议 `UNTESTABLE.md`，目录见上文「产出落盘位置」。

```markdown
## Untestable / Gap Report
- Repo: 
- Inventory totals: flows=<N> features=<N> controls=<N>
- Automated (Pass): 
- Failed (open): 
- Documented gaps: 

| Gap ID | Inventory ID | Item | Reason code | Why (evidence) | Unblock / alternative | Manual steps? | Owner / next |
|--------|--------------|------|-------------|----------------|-----------------------|---------------|--------------|
| U-001 | BF010 | 支付闭环 | Third-party | 无沙箱商户号 | 申请沙箱后 E2E | Yes | |
| U-002 | C020 | Webcam capture | Env | 无 CI 摄像头 | 本地手工；或 mock 设备 | Yes | |
```

### Reason code

| Code | 何时用 |
|------|--------|
| `No-locator` | 无法稳定定位 |
| `Env` | 缺浏览器/OS/设备/服务 |
| `Secrets` | 缺账号、密钥、证书 |
| `Third-party` | 第三方黑盒/验证码/支付真机 |
| `Visual-only` | 纯视觉/审美，无行为契约 |
| `Destructive` | 会破坏生产/不可逆，无隔离环境 |
| `Permission` | 角色/企业策略拦不住自动化身份 |
| `Tech-limit` | 栈无法驱动（如底层 OS 安全桌面） |
| `User-deferred` | 用户明确本批不做 |
| `Prefer-lower-layer` | 用户同意以下层测为主；须写替代用例指针 |

每条必须有 **Why（证据）** 与 **Unblock / alternative**；禁止只写「不好测」。

## 6. 批次与大型仓库

若规模很大，允许分批，但：

1. **第一批开始执行前**：完整 Business Flow + Feature + Control Inventory（可先 Class=`Deferred`，**Risk 仍按 §0 从严标满**）
2. **可宣称「本轮 P0 完成」前**：全部 P0 业务流 E2E + 全部 P0 功能/控件均有 Pass/Fail/Blocked
3. P1/P2 可后续批次；每批结束更新 Matrix + Untestable
4. 禁止用「先跑点 P2 好看」打乱门禁

```markdown
## Coverage Batches
| Batch | Focus | Inventory IDs | Status |
|-------|-------|---------------|--------|
| 1 | 全部 P0 业务流 E2E | BF* Risk=P0 | |
| 2 | 全部 P0 功能/控件 | F*/C* Risk=P0 | |
| 3 | P1 | ... | |
| 4 | P2 | ... | |
```

## 7. 质量门禁（Agent 自检）

- [ ] §0 Risk 自检全部通过  
- [ ] 是否已有 **Business Flow Inventory**，且主数据闭环/向导链未漏？  
- [ ] 每个 `Automate-UI` 的 BF 是否都有 **跨界面 E2E**、Interaction+Verification 拆分、Oracle 类型与运行结果？  
- [ ] 是否完成 [reference-verification.md](reference-verification.md) 自检？  
- [ ] 路由/菜单/窗体入口是否都进了 Feature 表？  
- [ ] 源码中的 button/input/select/menu 等是否抽检后无系统性漏列？  
- [ ] 每个 Automate-UI（BF/F/C）是否都有 Case ID 与运行结果？（本轮范围内）  
- [ ] P0 门禁未完成前是否避免宣称交付完成？  
- [ ] 每个 Skip/Not-written 是否都有 Gap ID？  
- [ ] Untestable 是否已落到确认目录？  
- [ ] 是否已有中文 `目录说明.md`，且与实际文件一致？  
- [ ] 报告正文语言是否符合约定（默认英文，除非用户要求中文）？
