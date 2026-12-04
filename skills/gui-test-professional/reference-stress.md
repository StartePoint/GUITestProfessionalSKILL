# GUI 规模 / 压力测试参考

用于「在目标规模下创建/加载大量对象后，UI 与系统表现如何」类验证。

对象与场景**以被测仓库为准**。下文层级仅为通用占位，须替换成产品真实名词（例如：workspace → folder → item；document → page → widget；或其它领域模型）。勿把某一垂直领域的对象链当成 skill 默认。

**量级不由本 skill 写死。** `N`、阶梯个数、对象类型一律以用户指定为准；未指定时先问清或给出**可改的草案**再确认。禁止捏造任何固定默认绝对量级。

### 安全（压测 / 浸泡）

- **仅隔离环境**；禁止生产、正式业务库、不可恢复的共享环境。  
- 开跑前向用户确认：目标 N/时长、造数方式、是否允许高负载、数据是否可丢弃。  
- 使用可丢弃工作区；发现误连生产或主机资源濒临耗尽 → **立即停止**并报告。  
- 总则见 `SKILL.md`「安全」。

## 1. 何时启用

用户提到任一即走 **C 压力/规模线**：

- 压力测试、性能测试、规模测试、大数据量、极限、撑得住吗
- 给出具体 N，或「创建很多 xxx 放到界面/列表/画布上看会怎样」
- 组合任务里要求顺带看规模表现

## 2. 量级阶梯（用户驱动）

| 来源 | Agent 做法 |
|------|------------|
| 用户给出 N 列表或单点 N | **原样采用**（可建议插入一个更小的通路阶梯，但仍须确认） |
| 用户只说「压一下 / 看极限」 | 先问：对象类型、目标 N（可多个）、机器约束、是否允许 bulk 造数 |
| 用户同意「你先出个阶梯草案」 | 按产品线索（文档/配置上限/现有夹具）起草 **可编辑** 的 S0…Sk，每档写清 N 与目的，**确认后再跑** |

阶梯表示例（数值仅为占位，必须替换成用户确认值）：

```markdown
## Scale Ladder (user-confirmed)
| Step | N | Object | Purpose | Seed method |
|------|---|--------|---------|-------------|
| S0 | <user> | <entity> | 通路与度量 | UI or bulk |
| S1 | <user> | <entity> | 基线 | ... |
| S2 | <user> | <entity> | 压力 | bulk required if UI-impractical |
```

禁止：把某一组具体数字写进脚本当全局默认且不再询问。

## 3. 可扩展对象盘点（强制）

在写压测脚本前输出 **Scale Inventory**（写入已确认的报告目录中的 `STRESS.md` 或同目录拆分文件；落盘规则见 [reference-coverage.md](reference-coverage.md)「产出落盘位置」）：

```markdown
## Scale Inventory
| ID | Object | How created in product | Bulk/API seed available? | Deploy / view target | Source evidence | Notes |
|----|--------|------------------------|--------------------------|----------------------|-----------------|-------|
| O1 | <root container> | UI wizard / menu | Y/N / unknown | n/a | src/... | |
| O2 | <child entity> | ... | | list / canvas / scene | | |
```

规则：

1. 从源码/菜单/模型找「可批量增长」的实体，不要只压一个按钮点击。
2. **造数方式按可行性选择，不按写死阈值切换**：若按 UI 逐条创建达到用户目标 N 明显不现实（耗时/不稳定/测的是工具而非产品），则必须改 bulk（导入、批量 API、测试夹具、DB/文件 seed、程序内生成器/debug 命令）；UI 负责打开容器、切换视图、平移缩放或滚动、点选抽检。在 STRESS 中写明判定理由（预估耗时或试跑 S0 外推）。
3. 无批量入口且 UI 无法达到用户 N → 该阶梯标 `Blocked`，给出需产品提供的 bulk 能力；仍可跑用户同意的较小阶梯。

## 4. 场景设计模板

```markdown
## Stress Scenario
- ID: ST-001
- Narrative: 按产品真实流程创建容器/父对象 → 批量生成 N 个<对象> → 在主视图呈现 → 观察加载/交互/稳定性
  (example only, replace with SUT nouns: e.g. project→items on canvas; catalog→SKUs in grid)
- Scale ladder: <用户确认的 N 列表，勿填 skill 内置常量>
- Seed method: <bulk API / import / fixture / UI-only>
- UI probes after seed:
  - 打开/切换主容器耗时
  - 主视图首次可交互/首帧完成耗时
  - 平移、缩放、滚动、框选或点选抽检
  - 过滤、搜索、分组/图层类显隐（若产品有）
  - 保存 / 导出 / 重新打开（若产品有）
  - 内存与 CPU 采样（进程级）
- Pass criteria (与用户对齐；未指定则只记录实测作基线，不擅自定 SLA):
  - 无崩溃、无永久卡死（超时阈值 T 若用户未给则记录实际卡住时长）
  - 首渲 / 交互耗时：有门槛用门槛，无则记 p50/p95
  - 内存峰值：有上限用上限，无则记实测
- Abort rules: 进程崩溃、磁盘满、内存打满导致 OS 杀进程 → 记录后是否继续更高阶梯由用户意图或安全默认（停止并报告）决定
```

## 5. 度量与取证

每阶梯至少记录：

| Metric | 如何取（按平台选可得手段） |
|--------|---------------------------|
| Wall time | 脚本计时：seed 完成、首屏/首帧、关键操作 |
| UI responsiveness | 操作发起到可交互/回调完成；卡顿次数 |
| Memory | 进程 Working Set / RSS；有则 GPU 显存 |
| CPU | 采样均值/峰值 |
| Correctness spot-check | 计数器/列表总数是否≈N；随机抽 K 个对象可定位 |
| Stability | 崩溃、异常对话框、日志 ERROR、渲染异常 |

证据落盘建议（目录须为已确认的报告根目录）：

- `stress-results/ST-001-<step>.json`（或 csv）原始指标
- 截图/屏幕录像：首屏、操作后、卡死前最后一帧
- 应用日志与 OS 事件（若可收集）

## 6. 结果报告模板

```markdown
## Stress Report
- Repo / build: 
- Machine: CPU / RAM / GPU / OS
- Scenario: ST-001
- Ladder source: user-specified | user-confirmed draft
- Seed method: 

| Step | N | Object | Seed time | Open/render | Interact p95 | Peak RSS | Spot-check | Result | Evidence |
|------|---|--------|-----------|-------------|--------------|----------|------------|--------|----------|
| S0 | <N> | | | | | | | | |
| S1 | <N> | | | | | | | | |

### Observations
- 何处开始明显变慢 / 卡顿 / 崩溃
- 是否与可见对象数、过滤/聚合、视图类型相关

### Gaps / Blocked
| ID | Item (incl. target N) | Reason | Unblock |
|----|-----------------------|--------|---------|
| | | 无 bulk API / 环境不足 / … | |

### Recommendations
- 产品：虚拟化、聚合、分页、分层加载…
- 测试：固定基线机型、纳入夜间 job、门槛指标
```

## 7. 与功能覆盖线的关系

- 压力线 **不替代** 功能/控件全量覆盖；可并行：先 Inventory，再对「可扩展对象」加 Scale Inventory。
- 功能用例保持小数据；压测数据用隔离工作区/临时目录，测后可清理或标 `keep artifacts`。
- 压测失败（崩溃、数据损坏）记产品缺陷；仅慢但可完成记 `Degraded` 并给实测曲线。

## 8. 自检

- [ ] 阶梯 N 来自用户指定或用户确认的草案（非 skill 写死常量）
- [ ] 对象名词来自被测产品，非照抄某垂直示例
- [ ] 对 UI 不可行的大 N 已改 bulk 或标 Blocked，并写明理由
- [ ] 每阶梯有指标表 + 证据路径
- [ ] 无法执行的阶梯写入 Gaps，而非省略
- [ ] 已确认隔离环境且用户同意本轮压测/浸泡动作  
- [ ] `STRESS.md`（及 results）已落到**用户确认的目录**
