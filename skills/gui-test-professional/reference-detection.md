# 仓库探测参考

Agent 在写 Detection Report 时按本节扫描。只报告有证据的结论。

**无源码、仅有网站 URL 或二进制/安装包时：** 改走 [reference-blackbox.md](reference-blackbox.md)，本节源码信号不适用；Detection 仍须填写 `Mode` / `Entry` / `CoverageBasis`。

## 1. 获取源码（仅 source 模式）

- 本地路径：直接扫描。
- Git URL：`git clone`（浅克隆可接受）到工作区临时或用户指定目录，再扫描。
- 私有仓：确认凭据可用；失败则停止并说明。
- 用户声明无源码 → 不要空跑本节；切换黑盒模式。

## 2. GUI Surface 信号

### Web

| 信号 | 含义 |
|------|------|
| `package.json` 含 react/vue/angular/svelte/next/nuxt | Web SPA/SSR |
| `index.html` + 前端打包配置 | Web |
| `*.tsx`/`*.vue`/`*.jsx` 量大 | Web |
| Android WebView / Capacitor / Ionic | Hybrid（Web 测为主） |

### Desktop

| 信号 | 含义 |
|------|------|
| `CMakeLists.txt` + Qt (`Qt5`/`Qt6`/`QWidget`/`QML`) | Qt Desktop |
| `*.pro` / `.qmake` | Qt qmake |
| `*.csproj` + WPF/WinUI/WinForms | Windows Desktop |
| `Electron` / `Tauri` 依赖 | 壳 Desktop（UI 仍可能用 Web 测） |
| `Info.plist` + SwiftUI/AppKit | macOS Desktop |

### Mobile（若任务涉及）

| 信号 | 含义 |
|------|------|
| `android/` + Espresso/UIAutomator | Android |
| `ios/` + XCUITest | iOS |
| Appium 配置 | 跨端 |

## 3. 测试栈信号

| 文件/依赖 | 栈 |
|-----------|-----|
| `playwright.config.*`、`@playwright/test` | Playwright |
| `cypress.config.*`、`cypress` | Cypress |
| `wdio.conf.*` | WebDriverIO |
| `selenium`、`pytest-selenium`、`TestNG`+Selenium | Selenium |
| `nightwatch` | Nightwatch |
| Squish `suite_*`、`tst_*` | Squish |
| WinAppDriver、Appium Windows | Windows Driver |
| FlaUI、White | .NET UI |
| `Qt Test`/`QTest`、`test_*.cpp` + Qt | Qt 单测/部分 UI |
| `maestro`、`detox`、`espresso` | 移动 UI |

语言：看测试目录的主后缀与现有 `package.json` scripts / `pytest` / `csproj` Test SDK。

## 4. 约定扫描

优先读取：

- `README*`、`CONTRIBUTING*`、`docs/**/*test*`
- CI：`.github/workflows/*`、`.gitlab-ci.yml`、`Jenkinsfile`、`azure-pipelines*`
- 脚本：`package.json` → `scripts`；`Makefile`；`justfile`；`tox.ini`

记录真实命令，例如 `npm run e2e`、`npx playwright test`、`pytest tests/ui`。

## 5. 决策规则

1. **已有 UI 栈** → 跟随；Detection 写明路径与命令。
2. **有 GUI、无 UI 测** → `Existing test stack: none`；提议与生态匹配的最小栈，**等待确认**。
3. **多栈并存** → 选与目标模块一致的那套；否则问用户以哪套为准。
4. **Electron/Tauri** → 优先沿用仓库已有（Playwright 对 Electron 等）；无则说明选项。
5. **证据冲突** → 在 Gaps 列出，不猜。

## 6. Detection Report 质量条

- 每条平台/栈结论至少 1 个文件或依赖证据。
- Gaps 只写阻塞项。
- 不要把单元测试框架（Jest 仅组件测、JUnit 无 UI）误报为 GUI E2E，除非确有 UI 驱动。
