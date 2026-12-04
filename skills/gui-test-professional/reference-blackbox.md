# 黑盒模式（无源码：网站 / 二进制 / 安装包）

当用户**没有**被测源码仓，只有可访问的网站、编译好的可执行文件或安装包时，走本模式。  
目标不变：编写并**执行**可重复 GUI 自动化；清单来自**运行时探索**，不是 `src/`。

## 1. 何时启用

满足任一即可（与源码模式互斥或并存说明写在 Detection）：

| 输入 | Mode |
|------|------|
| 本地/git 源码仓 | `source`（默认） |
| 仅 URL（http/https） | `blackbox-web` |
| 仅 `.exe` / `.app` / 安装包 / 绿色目录 | `blackbox-desktop` |
| APK/IPA 等且无工程源码 | `blackbox-mobile`（若任务涉及） |

**禁止**：在既无源码、又无 URL、又无任何可启动产物时硬开干。

## 2. 必需输入（黑盒）

| 必需 | 说明 |
|------|------|
| 可启动入口 | URL，或二进制/安装包路径 + 如何启动 |
| 任务意图 | 同主 skill |
| 测试工程落点 | 用户确认的目录（新建测试仓或工作区）；**不要**假装写进不存在的业务源码仓 |

| 强烈建议 | 说明 |
|----------|------|
| 账号/环境 | 登录方式；密钥用环境变量 |
| 自然语言主路径 | 无源码时 BF 主要靠用户描述 + 运行时探索 |
| 操作系统/浏览器 | 桌面自动化与 Web 驱动选型 |

## 3. Detection（黑盒）

```markdown
## Detection Report
- Mode: blackbox-web | blackbox-desktop | blackbox-mobile
- Entry: <url-or-binary-path>
- Launch: <command or "open URL">
- GUI surface: Web | Desktop | ...
- Evidence: runtime (accessibility tree / DOM / screenshot) — no SUT source
- Existing test stack: none | <if user already has a test project>
- Test project root: <user-confirmed path>
- How to run: <commands in test project>
- Gaps: 
```

### Web（`blackbox-web`）

1. 用 Playwright（或用户指定的栈）打开 URL，确认可达。  
2. 无现成测试工程 → 提议在**确认目录** scaffold 最小 Playwright（或同等）工程，**等确认**后创建。  
3. 清单：爬取可见导航/主要链接/表单（深度与登录墙写入 Gaps）；Evidence=`runtime:DOM` / 角色名。

### Desktop（`blackbox-desktop`）

1. 确认二进制可启动；记录窗口标题、进程名。  
2. 用可得手段取控件树：UI Automation / FlaUI / WinAppDriver / Squish / 无障碍 API；取不到则截图+坐标并标 `Automate-UI-Fragile` 或 Blocked。  
3. 无测试工程 → 提议与平台匹配的最小栈（如 WinAppDriver+Py、FlaUI+C#、Playwright for Electron 若可附加），**等确认**。  
4. Evidence=`runtime:uia` / `runtime:screenshot`。

### 工具选型（无源码时的默认倾向）

| 表面 | 优先提议（仍须用户确认） |
|------|--------------------------|
| Web URL | Playwright |
| Windows exe | FlaUI 或 WinAppDriver；有安装器先约定静默/测试安装目录 |
| Electron 壳且可调试端口 | Playwright attach |
| 无法取控件树 | 声明限制；能自动化的用视觉/坐标并标 Fragile；其余 UNTESTABLE |

## 4. Inventory（运行时）

仍强制三层：**业务流 → 功能点 → 控件**，但：

1. Source evidence 允许 `user-NL`、`runtime:…`、手册 PDF/截图路径。  
2. **诚实范围**：黑盒无法证明「控件全集」。Detection/Inventory 须写：  
   `CoverageBasis: runtime-explored (not source-complete)`  
3. 未探索到的区域 → `Deferred`（下一批探索）或请用户补充 NL/手册；**禁止**宣称源码级全量无遗漏。  
4. Risk §0 仍适用；存疑就高；持久化/登录等仍为 P0。  
5. 每条 BF 仍要 Interaction + 类型化 Verification（见 [reference-verification.md](reference-verification.md)）。

探索顺序建议：用户 NL 主路径 → 主导航/菜单 → 对话框与表单 → 其余。

## 5. 执行与落盘

- 测试代码与配置写在 **Test project root**（用户确认）。  
- 报告仍按主 skill：确认的报告根目录 + 中文 `目录说明.md` + 正文默认英文。  
- `目录说明.md` 必须标明：**模式=黑盒（无 SUT 源码）**。  
- 跑通仓库/测试工程真实命令；Matrix 为执行结果。

## 6. 与源码模式对比

| | 源码模式 | 黑盒模式 |
|--|----------|----------|
| 输入 | clone/path | URL 或二进制+启动 |
| 清单证据 | 源码路径 | 运行时 / 用户 NL |
| 「全量」含义 | 尽量覆盖源码可见 UI | 覆盖**已探索+用户声明**的表面 |
| 测试代码位置 | 跟仓或独立（用户定） | **必须**独立测试工程（除非用户已有） |

## 7. 自检

- [ ] Mode 已声明为 blackbox-*  
- [ ] 有可启动入口且已验证能打开  
- [ ] 测试工程目录已确认；未擅自写入虚构业务仓  
- [ ] Inventory 含 CoverageBasis: runtime-explored  
- [ ] P0 BF 有 E2E + Oracle；未探索项有 Deferred/UNTESTABLE  
- [ ] `目录说明.md` 标明黑盒模式  
