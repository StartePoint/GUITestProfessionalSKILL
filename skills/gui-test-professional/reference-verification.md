# Interaction vs Verification（借鉴思路，落地为可执行断言）

本 skill **不**改为纯多模态点屏 Agent。借鉴的是：把「怎么点」和「怎么验」拆开，并把失败类型说清楚，再**写进仓库测试栈里的稳定自动化**。

灵感来源（概念层）：自然语言驱动 GUI 测试中常见的 interaction / verification 解耦与 oracle 分类（如开源项目 AUITestAgent 的公开论述）。实现仍必须跟随被测仓既有框架（Playwright / Qt Test / …）。

## 1. 强制拆分

每条业务流 E2E 用例在设计与报告中必须分开两块：

| 块 | 内容 | 禁止 |
|----|------|------|
| **Interaction** | 有序 UI 步骤（打开、输入、点击、导航） | 只有步骤、没有任何可观察断言 |
| **Verification** | 可检查的 Oracle 列表（期望 UI/数据状态） | 用「看起来没问题」代替断言 |

Inventory 的 BF 行应能指向：Steps（交互）+ Oracles（校验）。用例代码中断言必须对应 Oracle ID。

## 2. Oracle 类型（失败分类）

每条 Oracle 标注一类（可多选时取最贴切的主类）：

| Type | 含义 | 典型断言 |
|------|------|----------|
| `NoResponse` | 操作后界面/状态无预期变化 | 点击后出现目标页/对话框；按钮进入 loading 后达终态；超时失败 |
| `UnexpectedResult` | 有响应但结果错误 | 文案/主题/选中态/导航目标不符合需求 |
| `DataInconsistency` | 同一事实在不同页面/步骤前后不一致 | 列表字段 vs 详情；输入值 vs 保存后回显；操作前计数 vs 操作后计数 |

Matrix / 缺陷单建议写：`OracleType=DataInconsistency` 等，便于统计与修产品。

## 3. 跨界面一致性（优先写入 P0 流）

凡业务流涉及「展示同一业务数据的多处 UI」，至少一条 `DataInconsistency` Oracle，例如：

- 列表项关键字段 ↔ 详情页同字段  
- 表单提交值 ↔ 成功页/再次打开后的回显  
- 操作前可观测计数 ↔ 操作后计数（点赞 +1、购物车数量等，以产品为准）

## 4. 多维取证（服务 Verification）

关键交互步骤（尤其断言点）保留：

- 操作前快照（截图或控件树/可访问文本摘要，视栈能力）  
- 操作后快照  
- 若栈支持：trace / 录像路径写入 Matrix Evidence  

禁止仅凭「步骤跑完无异常抛出」判定 Pass。

## 5. 自然语言需求（可选输入）

若用户给出自然语言验收描述（中/英均可）：

1. 拆成一条或多条 BF（Interaction 步骤 + Verification oracles）  
2. 并入 Business Flow Inventory，补 Source=`user-NL` 与映射说明  
3. **落成**被测仓测试栈中的可重复 E2E（不是每次只靠即时 Agent 点一点）  
4. 模糊表述先澄清或按 coverage §1.1 标 Difficulty，并拆成可执行步骤  

## 6. Difficulty L1–L3（与 Risk 并列）

| 字段 | 作用 |
|------|------|
| **Risk (P0/P1/P2)** | 业务重要性 / 安全与数据后果（§0） |
| **Difficulty (L1/L2/L3)** | 交互复杂度与需求含糊度（排期、估时） |

启发式（须写依据；可按产品调整）：

| Level | 参考 |
|-------|------|
| L1 | 理想步数少（约 1–2）、需求步骤基本显式 |
| L2 | 中等步数或多界面；需求基本可跟 |
| L3 | 步数多，或需求高度概括（「开启某模式」「清空全部…」需自行发现路径） |

粗算可参考：`Score ≈ Step_ideal + Step_ideal / max(显式指令数, 1)`；Score 升高则 Difficulty 倾向升高。  
**不得**因 L3 就降低 Risk；也不得因 P2 就跳过 Verification。

## 7. 自检

- [ ] 每条 Automate-UI 的 BF 都有 Interaction + 至少 1 条 Verification Oracle  
- [ ] Oracle 均标注类型；涉及多处展示同一数据时含 DataInconsistency  
- [ ] 失败能归到 NoResponse / UnexpectedResult / DataInconsistency  
- [ ] 关键断言点有前后证据路径  
- [ ] 用户 NL 需求已映射进 Inventory 并落成可重复用例（若有）  
