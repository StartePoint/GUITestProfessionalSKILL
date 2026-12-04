# 示例

## 1. 交付：给仓库做 GUI 自动化

**用户：**

> 仓库在 `D:\work\my-app`，帮我补登录到创建订单的 UI 自动化。

**Agent：**

1. 扫描仓库 → Detection Report（例如：Web + Playwright + TS，`npm run e2e`）。
2. 轻量价值门禁：登录+下单 = Keep UI。
3. 在现有 `e2e/` 风格下新增用例与 locator。
4. 运行仓库脚本；失败则 trace/截图并修到绿或提缺陷。

## 2. 无测试栈时

**用户：**

> `https://github.com/acme/desktop-tool.git`，给主窗口做冒烟 UI 测。

**Agent：**

1. Clone + Detection：Qt Desktop，无 UI E2E。
2. 提议最小引入方案（与生态匹配的工具），**等确认**。
3. 确认后再 scaffold 与首条烟雾用例。

## 3. 价值体检

**用户：**

> 我有一批 UI 自动化用例，帮我做价值体检，指出哪些不该做 UI 自动化。

**Agent：** 走 B1，输出 Keep/Demote/Drop 表（见 reference-governance.md）。

## 4. Flaky 诊断

**用户：**

> 这几条 CI 失败日志重跑就绿，帮我判断是产品 bug 还是测试 flaky。

**Agent：** 收集日志/用例代码/截图 → B2 分类 → Dominant call + 最小修复。

## 5. 自愈复核

**用户：**

> 我们用了自愈工具，帮我复核被静默自愈的 locator 有没有掩盖真回归。

**Agent：** 走 B3；对静默自愈默认高风险，给出 Accept/Tighten/Reject。

## 6. 缺少仓库（应拒绝开干）

**用户：**

> 帮我做个通用 Playwright 登录测试。

**Agent：** 先要被测源码路径或 git URL，并问环境入口；不生成与任何仓库无关的空壳工程充数。
