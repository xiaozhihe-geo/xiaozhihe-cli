# 更新日志（Changelog）

本文件记录小纸鹤官方命令行工具 **`xzh`** 与标准技能包 **`xiaozhihe-cli`** 的正式发布历史。

- 线上最新版本清单：[`https://www.xiaozhihe.com/cli/latest.json`](https://www.xiaozhihe.com/cli/latest.json)
- 升级方式：已安装设备可执行 `xzh upgrade --check --json` 检查更新，确认后运行 `xzh upgrade --json` 同步升级程序与技能包（保留原有 OAuth 授权）。

---

## [0.7.9] - 2026-12-31

技能包 `0.7.9`，最低兼容客户端 `0.3.0`。[安装核验指南](docs/verify-installation.md) · [仓内 SHA-256 清单](checksums/0.7.9.txt) · [官网校验文件](https://www.xiaozhihe.com/cli/releases/0.7.9/checksums.txt)

[命令手册](docs/commands.md)新增 5 条，共 212 条，其中 25 条可能消耗会员 Token。

- 新增 `question restore` 与 `question facts`，可恢复历史问题集、调整问题的应提及品牌事实。
- 新增 `monitor history`、`monitor round` 与 `monitor api-sample`，可按日期、轮次查看监测结果与接口监测试题。
- `monitor source-platforms` 新增 `--answers-only`，只查看回答引用的信源、不附带 AI 搜索结果；接口回答须同时指定 `--source api` 和 `--sample-id`。
- 无法确认收费操作是否已提交时，可按回执提示核对进度，避免重复提交。

## [0.7.8] - 2026-12-29

技能包 `0.7.8`，最低兼容客户端 `0.3.0`。[安装核验指南](docs/verify-installation.md) · [仓内 SHA-256 清单](checksums/0.7.8.txt)

[命令手册](docs/commands.md)新增 5 条，共 207 条，其中 25 条可能消耗会员 Token。

- 用 `publish check --full` 查看完整预检。创建发布批次需带预检时的稿件版本，清理记录需带清理预览返回的版本。
- 新增 `monitor summary` 和 `monitor answer expedite`，可查看工作进展、加急指定的排队任务。重判前可先预估费用。
- 新增 `report options`、`report effect-options` 和 `report preview`。可先选诊断轮次，按监测期补出效果报告，分享前预览对方可见的内容。
- 支持按范围导出资料、回看历史 AI 搜索和核对多条搜索依据。

## [0.7.7] - 2026-12-26

技能包 `0.7.7`，最低兼容客户端 `0.3.0`。[安装核验指南](docs/verify-installation.md) · [仓内 SHA-256 清单](checksums/0.7.7.txt)

自上次公开仓同步 0.7.4 以来，[命令手册](docs/commands.md)新增 6 条、移除 1 条，共 202 条。其中 25 条可能消耗会员 Token。

- 网页监测不再绑定采集账号，移除 `monitor account-bind`。新建监测可选速度，续采可调慢。
- 监测与诊断可只补失败项。诊断可按项查看、逐题读取搜索结果，用原提交编号查询回执。
- 优化事项支持分类添加、组合筛选和关联已登记文章。生成前单独预估，并核对本次执行方案的版本。
- 知识库支持 HTML 源码与版本文件，文档改名需核对版本。
- 公开仓新增英文说明、三篇 GEO 实战与选型指南，以及 Claude Code、Codex、Cursor 插件清单。

---

## [0.7.4] - 2026-12-21

技能包 `0.7.4`，最低兼容客户端 `0.3.0`。[安装核验指南](docs/verify-installation.md) · [仓内 SHA-256 清单](checksums/0.7.4.txt)

与上次公开仓版本 0.6.0 相比，[命令手册](docs/commands.md)新增 18 条命令，共 197 条。

- `brand guidelines` 读取品牌规范、指南和已确认事实。`kb lint` 检查本地或已保存的稿件。`kb cover idea` 用 `summary` 接收文章摘要，生成封面需另行确认费用。
- 新增 7 条视频发布命令。支持准备五站清单、查询进度、登记作品链接和管理合集。公众号填稿后由本人在原编辑页保存草稿或发表。
- 可预览执行方式与费用。试点账号可分步领取和提交推理任务，转交云端前单独预估。23 条可能消耗会员 Token 的命令支持费用预览。
- 可生成优化事项、查看诊断关联事项，按数据来源和轮次查询诊断报告。
- 程序和技能包的更新提醒按版本组合去重，同一组合 24 小时内只提醒一次。

---

## [0.6.0] - 2026-12-14

- 技能包 `0.6.0`，最低兼容客户端 `0.3.0`。[仓内 SHA-256 历史清单](checksums/0.6.0.txt)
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
