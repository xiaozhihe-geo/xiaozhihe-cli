# 更新日志（Changelog）

本文件记录小纸鹤官方命令行工具 **`xzh`** 与标准技能包 **`xiaozhihe-cli`** 的正式发布历史。

- 线上最新版本清单：[`https://www.xiaozhihe.com/cli/latest.json`](https://www.xiaozhihe.com/cli/latest.json)
- 升级方式：已安装设备可执行 `xzh upgrade --check --json` 检查更新，确认后运行 `xzh upgrade --json` 同步升级程序与技能包（保留原有 OAuth 授权）。

---

## [0.6.0] - 2026-12-14

- 技能包 `0.6.0`，最低兼容客户端 `0.3.0`。[官网 SHA-256 校验文件](https://www.xiaozhihe.com/cli/releases/0.6.0/checksums.txt)
- [命令手册](docs/commands.md)从 36 条扩展到 179 条，涵盖品牌、知识库、多平台发布、监测、诊断、优化、报告、会员用量与工单。
- 新增发布清理预览 `--dry-run`。20 条收费 AI 命令提供 `--estimate` 和单次确认开关 `--confirm-token-cost`。
- 新增[发布与运营专题](skills/xiaozhihe-cli/references/publish-and-ops.md)，说明如何核对队列、控制监测和管理报告分享。

---

## [0.5.0] - 2026-12-13

- **技能包版本**：`0.5.0` · **最低兼容版本**：`0.3.0`

### 新增与变更

- **三档写作口径**：支持在知识库稿件 YAML 文件头与 `kb create` / `kb push` 命令中指定写作尺度（`--stance full|restrained|strict`），并在 `kb guide get` 返回中提供平台默认规范与尺度说明。
- **对话审稿与按建议改写**：新增 `xzh kb audit` 与 `xzh kb rewrite`（支持 `--history` 多轮追问、原地改写或 `--save-as` 另存新稿；两项能力消耗会员 Token，结果进入待核对）。
- **按平台发布预检**：新增 `xzh publish check`（不消耗 Token），发稿前检查目标平台的风险原句与外链支持策略。

---

## [0.4.0] - 2026-12-10

- **技能包版本**：`0.4.0` · **最低兼容版本**：`0.3.0`（历史版本，当前线上分发已更新至最新正式版）

### 新增与变更

- **品牌资料包离线导出**：新增 `xzh export -o <目录>` 命令（不消耗 Token），支持将已确认事实、AI 写作指南、已生效文档和我方信源导出到本地目录；支持 `--with-geo` 附带近期网页监测指标与诊断摘要、`--include-pending` 包含待核对草稿、`--zip` 生成压缩包。
- **兼容性基线收口**：将最低兼容客户端版本提升至 `0.3.0`。

---

## [0.3.0] - 2026-12-08

- **技能包版本**：`0.3.0` · **最低兼容版本**：`0.3.0`（当前线上最低兼容基线）

### 新增与变更

- **多文件渐进式技能包架构**：按开放 Agent Skills 规范拆分 `SKILL.md` 总路由层与 `references/` 按需专题层，降低外部 Agent 常驻上下文开销。
- **多客户端零副作用挂载**：技能主目录统一落盘于 `~/.agents/skills/xiaozhihe-cli/`，对已存在的 5 家主流客户端根目录（WorkBuddy、千问办公、Claude Code、Codex、Cursor）自动挂载软链或托管副本，保护用户自建同名技能不被覆盖。
- **同步自升级闭环**：新增 `xzh upgrade`（支持 `--check` 仅检查），校验同源 SHA-256，支持仅更新技能包或同步更新二进制与技能包，升级期间保留原 OAuth 连接。

---

## 早期演进（0.1.0 – 0.2.0）

- **0.2.0（2026-12-08）**：新增品牌知识库正文插图、封面上传与复用能力（`kb image upload/list/pull`、`--cover`、`--with-images`、`--image-root`），支持本地图与公开 HTTP(S) 外链图本机安全预检转存。
- **0.1.0（2026-12-08）**：首个 `xzh` 命令行与连接 Agent 能力发布，上线 OAuth 2.1（PKCE S256）本机浏览器授权、品牌知识库 Markdown 双向编辑与 409 乐观锁防覆盖、AI 写作指南、品牌资料与我方信源、监测/问题集/三项诊断/优化事项/报告读取。
