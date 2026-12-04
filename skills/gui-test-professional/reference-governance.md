# 抗脆弱治理参考

## B1 价值体检模板

```markdown
## UI Automation Value Review
- Repo / scope: 
- Reviewed: <N> cases/scenarios

| ID | Scenario | Verdict | Reason | Alternative |
|----|----------|---------|--------|-------------|
| 1 | ... | Keep UI / Demote / Drop | ... | API / component / manual |

### Summary
- Keep: 
- Demote: 
- Drop: 
- Notes: 
```

### 判定启发式

| Verdict | 何时 |
|---------|------|
| Keep UI | 跨层用户旅程、关键钱路径、真实浏览器/桌面集成风险高 |
| Demote | 逻辑可用 API/组件测覆盖；UI 只留一条烟雾 |
| Drop | 无稳定契约、纯装饰、第三方 iframe/黑盒、成本≫风险 |

## B2 Flaky 诊断模板

```markdown
## Flaky / Failure Diagnosis
- Case: 
- Evidence: <log path / CI URL / screenshot / trace>
- Repro: fail-rate / rerun green?

### Classification
- [ ] Product race / bug
- [ ] Insufficient wait / async
- [ ] Locator drift
- [ ] Shared state / order dependency
- [ ] Env / parallel / resource
- [ ] Animation / clock / locale
- [ ] Genuine regression

### Dominant call
Likely product | Likely test | Likely env

### Minimal fix
1. 
2. 

### Follow-up
- Quarantine? Y/N
- Owner suggestion: 
```

### 证据纪律

- 只有截图、无 DOM/控件树时：结论降级为「推测」，列出还需采集的证据。
- 重跑转绿 ≠ 可忽略：至少完成分类与一条稳定化建议。

## B3 自愈复核模板

```markdown
## Self-Healing Credibility Review
| Locator / step | Before | After | Silent? | Product change nearby? | Decision | Why |
|----------------|--------|-------|---------|------------------------|----------|-----|
| ... | ... | ... | Y/N | Y/N/Unk | Accept / Tighten / Reject-as-masking-regression | ... |

### Policy
- Silent heal without assertion upgrade → default Tighten or Reject
- Heal that jumps to unrelated control → Reject
- Heal + stronger assertion + reviewed diff → Accept
```

## 与交付线的衔接

- 价值体检 `Drop`/`Demote` 的场景：执行线可不扩完整 UI 断言，但 **Coverage Inventory 仍保留该行**，并在 Untestable/Gap Report 记录替代手段（见 [reference-coverage.md](reference-coverage.md)）。
- Flaky 诊断为 `Likely test`：执行线先稳等待/locator/隔离，再继续清单中的未覆盖项。
- 自愈 `Reject`：恢复显式 locator，补回归断言，必要时提产品缺陷。
- 全量交付默认优先于「少测」偏好：仅当用户明确要求 B1 或书面缩范围时，才把大量项标为 Deferred/Drop。
