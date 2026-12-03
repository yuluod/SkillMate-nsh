<p align="center">
  <img src="app-icon.png" alt="SkillMate (NSH 版)" width="128" />
</p>

<p align="center">
  <a href="https://github.com/yuluod/SkillMate-nsh/actions/workflows/ci.yml"><img src="https://github.com/yuluod/SkillMate-nsh/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://github.com/yuluod/SkillMate-nsh/releases/latest"><img src="https://img.shields.io/github/v/release/yuluod/SkillMate-nsh?sort=semver" alt="Latest release" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-59636e" alt="Windows, macOS and Linux" />
  <img src="https://img.shields.io/badge/NSH-0.8.0-3f6b9e" alt="NSH 0.8.0" />
</p>

# SkillMate（NSH 版）

[SkillMate](https://github.com/yuluod/SkillMate) 的 **NSH 实现**：一个跨平台的 **AI Skills 管理器**，用于统一盘点、添加、接管、启用和维护散落在不同 AI 编程工具（Claude Code、Codex、Gemini CLI、Cursor 等）中的目录型 Skills。

与主仓库（Tauri 版）的区别只在界面与运行时：业务核心同源（`core/skillmate-core`，与主仓库 v0.1.2 对齐），界面用 [NSH](https://github.com/longbridge/nsh)——Longbridge 的纯 Rust 自绘 UI 框架——重写，**不依赖 WebView**。命令壳层 67/67 对齐主仓库 v0.1.2，功能完整可用。

| | Tauri 版（主仓库） | NSH 版（本仓库） |
|---|---|---|
| 运行时 | 系统 WebView | 纯 Rust 自绘 UI |
| Windows 便携包 | 约 60 MB | **约 18.5 MB** |
| 安装包 | — | **14.7 MB**（Inno Setup） |
| 数据目录 | `skillmate` | `skillmate-nsh`（互不共库，可并存） |

## 功能

- **统一库与显式启用**：一份受管主副本，按平台全局/项目目录显式启用为目录连接；停用不移除主副本
- **添加与接管**：从 Git 仓库、本地目录或 Claude Marketplace 添加；把外部实体 Skill 预览后接管为受管
- **发现**：skills.sh 公共索引与 GitHub 仓库搜索；外部安装内容（如 `npx skills`）只识别归属、不抢管理权
- **更新**：手动检查上游 → 预览文件级差异与风险 → 确认执行；快照回滚；多副本漂移一键收敛
- **结构与安全**：Skill 规范结构检查、静态风险扫描（脚本/软链/异常路径等）、安装策略强度可调
- **组织与迁移**：标签、应用场景、技能集（Profile）快照与一键应用、`skillmate.toml` 清单、库导入/导出、Git 备份
- **其他**：项目核验（推断项目实际可见 Skills）、模板创建、忽略标记、可撤销暂存的移除
- **体验**：中文 / English、三套界面风格（经典/中性现代/复古）与明暗模式、系统托盘、快捷键（Alt+1~5 切视图、Ctrl+K 搜索）
- **应用内更新**：GitHub Releases 上的 Ed25519 签名清单（`latest.json`），校验通过后才安装

## 下载安装

从 [Releases](https://github.com/yuluod/SkillMate-nsh/releases/latest) 下载：

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows | `SkillMate-setup.exe` | 安装包：安装到当前用户目录，含开始菜单与卸载项 |
| Windows | `SkillMate.zip` | 便携包，解压即用 |
| macOS (Apple silicon) | `SkillMate-<版本>-macos-aarch64.tar.gz` | 含 .app（ad-hoc 签名，首次打开需放行 Gatekeeper） |
| Linux (x86_64) | `SkillMate-<版本>-linux-x86_64.tar.gz` | 含可执行文件、`.desktop` 与图标，运行需 GTK 4 与 WebKitGTK 6.0 |

已安装用户会收到应用内更新提示（签名校验通过后自动下载安装）。Windows 与 macOS/Linux 包均由 CI 在对应系统的官方跑机上构建；Windows 实机日常使用，macOS/Linux 尚未实机验证，遇到问题欢迎提 issue。

应用数据保存在独立目录 `skillmate-nsh`，与 Tauri 版不共库，可以并存对比。

## 从源码构建

环境要求：[nsh](https://nsh.dev) CLI（**版本须与 `Cargo.toml` 的 `nsh-*` 依赖一致**，当前 0.8.0）和 Rust stable。Windows 打安装包另需 [Inno Setup 6](https://jrsoftware.org/isinfo.php)；Linux 构建需 GTK 4 与 WebKitGTK 6.0 的开发包。

```sh
nsh run                      # 本机运行；--target ios, android, web, macos, linux, windows
nsh check                    # cargo check + App.tsx 类型检查（含翻译 key 校验）
nsh test                     # cargo test + App.test.tsx 无头运行
nsh package --target windows # 三平台任选；产物在 .nsh/out/
```

## 项目结构

```text
App.tsx / src/          TSX 界面：五视图（概览/技能库/启用位置/应用场景/设置）+ 十余个浮层
src/lib.rs              #[module("skillmate/native")] 命令壳层，67 个命令
core/skillmate-core/    业务核心（纯库，自主仓库 src-tauri 剥离 Tauri 依赖，同步自 v0.1.2）
locales/                界面翻译（zh-CN / en）；翻译 key 有生成类型，nsh check 逐调用校验
src/assets/             图标资源（TSX import 随包发布）
nsh.json                应用配置：版本、窗口、updater、图标
.github/workflows/      CI 与三平台发布流水线
```

NSH 生成的文件都在 `.nsh/`（runner 源码与产物），Cargo 用常规 `target/`。

## CI 与发布

`.github/workflows/ci.yml`：普通提交只跑 `nsh check` + `nsh test`；push `v<版本号>` tag 触发三平台打包，并用仓库 Secret `NSH_UPDATE_KEY`（Ed25519 私钥，对应 `nsh.json` 的 `updater.publicKey`）签出 `latest.json`，自动发布 GitHub Release。所以发版是三步：

```sh
# 1. 改 nsh.json 的 version  2. 在 CHANGELOG.md 加对应版本段落  3.
git tag v0.1.3 && git push origin v0.1.3
```

## 与主仓库的关系

- 业务核心与主仓库同步（剥离 Tauri 后的直译），命令语义一一对应；主仓库发新版本后按既有流程同步
- 界面层完全重写：TSX（QuickJS）+ Rust 命令壳层，遵循 NSH 的组件模型
- 两版可以并存，数据互不可见，方便对照与回退

## License

[AGPL-3.0](https://github.com/yuluod/SkillMate/blob/main/LICENSE)，与主仓库 SkillMate 一致。
