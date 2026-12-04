# 示例

## 1. 默认：写跑全量 GUI 自动化

**用户：** 仓库在 `D:\work\my-app`，按 gui-test-professional 做 GUI 自动化。

**Agent：** Detection → Inventory（**业务流 + 功能点 + 控件**，含 Risk / Diff）→ 每条 BF 拆 Interaction + 类型化 Oracle → 先写跑 P0 业务流 E2E → 再补功能/控件 → **跑仓库命令** → 更新 Matrix；跑不了的写 UNTESTABLE；生成中文 `目录说明.md`。报告正文默认英文。不以冒烟、散点点击或「只点不验」作为充分交付。

## 2. 无测试栈

Clone/扫描 → 提议最小栈 → **等确认** → scaffold → 写跑；不是只交方案文档。

## 3. 规模（用户给 N）

Scale Inventory → 按用户 N bulk 造数 → UI 探针 **跑出指标** → STRESS.md + results；更新 `目录说明.md`。

## 4. 浸泡

确认时长与负载 → 脚本循环跑满 → SOAK.md + 时序结果。短冒烟不算 soak。

## 5. 治理

价值 / flaky / 自愈走 B；仍基于用例与执行证据。

## 6. 缺仓库 → 先要路径，不造空壳。

## 7. 不合格反例

- 冒烟少量用例通过 + 聊天列未测 + 无执行矩阵 → 不合格。  
- 无业务流清单，或 P0 业务流无 E2E 结果 → 不合格。  
- 缺中文 `目录说明.md` → 不合格。  
- 大量空模板文档却未运行自动化 → 不合格。

## 8. 推荐话术（执行向）

```text
请按 gui-test-professional skill 执行 GUI 自动化（主业是写用例并跑通，不要堆管理文档）。

被测仓库：<本地路径或 git URL>
1. Detection + 全量 Inventory：业务流（BF）+ 功能点 + 控件；Risk 按 skill §0 从严标注（就高不就低）。
2. 先完成全部 P0（业务流 E2E + P0 功能/控件）门禁，再 P1→P2；每条 BF 含 Interaction + Verification（NoResponse / UnexpectedResult / DataInconsistency）。
3. 能自动化的负向/角色/恢复等一并写跑（有条件才做）。自然语言场景先映射为 BF 再落成可重复用例。
4. 跑不了的（含业务流）写入 UNTESTABLE.md。
5. 落盘 DETECTION / INVENTORY / MATRIX（必须是执行结果；Matrix 含 BF*）。
6. 报告目录先问我：默认放工作区，未经同意不要写入被测业务仓。
7. 生成中文「目录说明.md」；报告正文默认英文（除非我要求中文）。
8. 若含压测/浸泡/杀进程等：仅隔离环境，先列出风险并征得我同意；禁止生产。
不要只做冒烟或只点控件；业务流必须串起来跑通。
```

## 9. 推荐话术（加规模）

```text
在上一套功能自动化之外，按我指定的规模阶梯跑压力套件：
阶梯 N = <你的数>
对象类型按被测产品真实模型（不要套用无关领域示例）。
禁止 UI 逐条硬造达不到的 N；结果写入已确认报告目录下的 STRESS.md 与 stress-results/，并更新中文目录说明.md。
```
