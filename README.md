# SkillMate（NSH 版）

SkillMate 的 NSH 实现：界面（TSX）与命令壳层用 [NSH](https://github.com/longbridge/nsh)（Longbridge 的纯 Rust 自绘 UI 框架）重写，业务核心与主仓库 [SkillMate](https://github.com/yuluod/SkillMate)（Tauri 版）同源。

- `core/skillmate-core/` — 从主仓库 `src-tauri` 剥离的业务核心（纯库，无 Tauri 依赖）
- `src/lib.rs` — `#[module("skillmate/native")]` 命令壳层，67 个命令对齐主仓库 v0.1.2
- `App.tsx`、`src/` — 界面（概览/技能库/启用位置/应用场景/设置 + 十余个浮层），图标在 `src/assets/`（TSX import 随包发布）
- `locales/` — 界面翻译；翻译 key 有生成类型，`nsh check` 会校验每一次调用
- `nsh.json` — 应用配置（版本、updater、capabilities、图标）

应用数据目录独立为 `skillmate-nsh`，不与 Tauri 版共库。

## 环境

- [nsh](https://nsh.dev) CLI，**版本须与 `Cargo.toml` 的 `nsh-*` 依赖一致**（当前 0.8.0），Windows 下 PowerShell：

  ```powershell
  irm https://nsh.dev/install.ps1 | iex
  ```

- Rust stable（Cargo）
- 打 Windows 安装包需要 [Inno Setup 6](https://jrsoftware.org/isinfo.php)（只打便携 zip 则不需要）

## 常用命令

```sh
nsh run                      # 本机运行；--target ios, android, web, macos, linux, windows
nsh check                    # cargo check + App.tsx 类型检查（含翻译 key 校验）
nsh test                     # cargo test + App.test.tsx 无头运行
nsh package --target windows # 打包便携 zip 与更新 zip；装了 Inno Setup 再出安装包
```

产物在 `.nsh/out/`：`SkillMate.zip`、`SkillMate-<版本>-windows-x86_64.zip`、`SkillMate-setup.exe`。

NSH 生成的文件都在 `.nsh/`（runner 源码 `.nsh/rust/`，产物 `.nsh/out/`）；Cargo 用常规 `target/`，尊重 `CARGO_TARGET_DIR`。开发机可选装 [huacnlee/cargo](https://github.com/huacnlee/cargo) 控制构建目录的体积。

## CI

`.github/workflows/ci.yml`：push `master`、push `v*` tag、PR 或手动触发。跑 `nsh check` 与 `nsh test`（Windows），并构建三个平台的包：Windows（含 Inno Setup 安装包）、macOS aarch64（`.tar.gz`，内含 .app）、Linux x86_64（`.tar.gz`，运行需 GTK 4 与 WebKitGTK 6.0），产物上传为 workflow artifact。nsh CLI 版本钉在 workflow 的 `NSH_VERSION`，升级依赖时一并更新。

## 版本与发布

版本与 build 号在 `nsh.json`，变更记录见 [CHANGELOG.md](CHANGELOG.md)。发布 = 改版本 → 更新 CHANGELOG → 打 `v<版本号>` 的 tag 并推送：

```sh
git tag v0.1.2 && git push origin v0.1.2
```

CI 会跑 check/test、构建三平台的包，然后用仓库 Secret `NSH_UPDATE_KEY`（`nsh keygen` 的 `.secret`，对应 nsh.json 里的 `updater.publicKey`；本地私钥在 `C:\Users\luosh\.nsh-keys\SkillMate-nsh\`）签出 `latest.json` 与 `latest.json.sig`（更新清单覆盖 Windows/macOS/Linux 三平台），把各平台安装包/便携包/更新包和这两个更新清单文件一起发布成 GitHub Release，应用内更新即可收到。tag 必须与 nsh.json 的版本一致，CHANGELOG 里要有对应版本的段落（作为发布说明）。
