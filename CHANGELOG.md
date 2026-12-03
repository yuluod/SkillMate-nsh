# 更新日志

## 0.2.0 - 2026-12-03

- 新增 6 个 Agent 平台，平台总数 11 → 17：Grok Build（`~/.grok/skills`）、Pi（`~/.pi/agent/skills`，兼容共享 `~/.agents/skills`）、Oh My Pi（`~/.omp/agent/skills`）、Hermes Agent（`~/.hermes/skills`，项目级同时发现共享 `.agents/skills`）、CodeBuddy（`~/.codebuddy/skills`，覆盖 WorkBuddy Code）、Antigravity（全局 `~/.gemini/config/skills`，三发行版通用；项目级 `.agents/skills`）。目录约定均经各工具官方文档核实，与主仓库 v0.2.0 同步
- CI 触发拆分：普通提交只跑 `nsh check` / `nsh test`，`v*` tag 才做三平台打包与发布
- README 整体迁移主仓库产品文档（功能概览、核心模型、平台目录表、来源与更新责任、命令行、可靠性与数据边界等），并按 NSH 版实际情况适配

## 0.1.2 - 2026-12-02

- nsh 升级至 0.8.0（CLI 与 `nsh-core` 等依赖同步）；`nsh-core` 显式开启 `svg` feature（SVG 图标渲染依赖它，0.8.0 起资源缺失会在编译期报错）
- 移除未使用的 `nsh-base` 依赖（`nsh init` 模板遗留）：Windows 包 24.27 MB → 18.53 MB
- 适配 0.8.0 新增的翻译 key 类型检查：
  - 修正 5 个语言包缺失的 key（按钮此前显示成 `zh-CN.scenarios.create` 这样的原文）
  - 删除不做类型检查的 `tt(key, fallback)` 兜底：208 处调用里 114 个 key 语言包并不存在，英文界面一直回退显示写死的中文——79 个改用已有 key，13 个自主仓库语言包补入（模板创建、回滚、忽略标记），23 个为 NSH 版特有界面新增文案，两份语言包各 +40 条
  - 其余全部改为类型化的 `t()`；15 处手工替换占位符改为 `t(key, { count })`
- 「项目核验」面板改为按助手分组展示（此前把返回值显示成一长串 JSON）
- 安装弹窗三个模式按钮的无障碍标签改用翻译文案，并带选中状态
- 新增 GitHub Actions（`check-and-test` 与 `windows-installer` 两个 job，后者构建安装包）
- CI 增加 macOS（aarch64，.app 打进 .tar.gz）与 Linux（x86_64，.tar.gz）打包，`latest.json` 更新清单覆盖三平台
- CI 触发拆分：普通提交只跑 check/test，`v*` tag 才做三平台打包与发布
- 打 `v*` tag 触发 `release` job：签名 `latest.json` / `latest.json.sig`（私钥存于仓库 Actions Secret `NSH_UPDATE_KEY`）并自动发布 GitHub Release
- 重写 README（原为 `nsh init` 模板原文）；新增本 CHANGELOG

## 0.1.1 - 2026-11-27

- 版本转正 0.1.1，配置签名 updater（GitHub Releases + 公钥）
- 暴露主仓库 v0.1.2 的 7 个命令（回滚快照×3、模板创建×2、忽略标记×2）；新增模板创建、回滚预览浮层与「应用更新」页签
- 系统托盘（Tray.set）、应用内快捷键（Alt+1~5 切视图、Ctrl+K 跳搜索）
- 依赖升级 nsh 0.7.0 → 0.7.1（Windows 标题栏 accent 色泄漏、HiDPI 滚轮修复）

## 0.1.0 - 2026-11-21

- 首个可用版本：四轮重写完成（浏览优先 → 写路径闭环 → 组织/治理/数据 → v0.1.2 同步与平台项），67/67 命令对齐主仓库 v0.1.2；五视图 + 十余个浮层；数据目录独立为 `skillmate-nsh`
