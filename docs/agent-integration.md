# 外部 AI Agent 接入指南

本文面向希望将小纸鹤 GEO 接入本地或桌面 AI Agent 的开发者与进阶用户，说明官方技能包 [`skills/xiaozhihe-cli/`](../skills/xiaozhihe-cli/) 的目录规范、触发机制与协同纪律。

---

## 一、标准 Agent Skills 目录与渐进式披露架构

小纸鹤官方技能严格遵循开放 **Agent Skills** 目录与 Frontmatter 规范（`name`、`description`、`compatibility`、`metadata`），采用**「总路由 + 按需专题」两层渐进式披露结构**，避免在无关对话中挤占 Agent 上下文：

```text
skills/xiaozhihe-cli/
├── SKILL.md                      # 总路由层（约 120 行）：触发条件、静默启动检查、停顿点、退出码表、任务路由表
└── references/                   # 按需专题层（仅命中对应任务时读取）
    ├── auth-and-setup.md         # 安装路径兜底、浏览器授权、401/403/426 排障、xzh upgrade 升级
    ├── kb-workflow.md            # 知识库拉取/改稿/核对/回收站、图文封面、409 三步合并、写作尺度/审稿/预检
    ├── insights-and-geo.md       # 监测概览/原话、问题集、三项诊断、优化事项、历史报告与 P0/P1/P2 口径解读
    ├── publish-and-ops.md        # 文章与视频发布、监测、诊断、分步推理、报告分享、用量和工单
    └── sources-and-brand.md      # 品牌资料与已确认事实、公开文章信源登记、品牌资料包离线导出
```

---

## 二、接入方式

### 1. 自动随 `xzh` 安装（推荐）

执行官方安装脚本或 `xzh upgrade --json` 后，完整技能包会自动校验 SHA-256 并落盘至 `~/.agents/skills/xiaozhihe-cli/`，同时自动挂载至本机已存在的 WorkBuddy、千问办公、Claude Code、Codex、Cursor 技能目录（详见 [安装、授权与升级指南](install-and-auth.md)）。

### 2. 直接从本仓库接入或审阅

如果你在自定义 Agent 框架、自建工作流或其它兼容 Agent Skills 的客户端中集成：

1. 将本仓库的 `skills/xiaozhihe-cli/` 目录完整导入你的 Agent 技能目录（请保留 `references/` 相对路径结构，勿只复制单个 `SKILL.md`）；
2. 确保运行环境已安装官方 `xzh` 二进制程序并完成 `xzh auth login` 授权；
3. 开启新对话，用中文自然语言提及「小纸鹤」或「GEO」相关任务（如“查看品牌最近的品类可见率与三项诊断”“拉取品牌介绍稿件并做发布预检”）即可自动触发技能。

> **保持同步**：线上新版发布时，官方 `xzh upgrade --json` 会自动保持本机程序与技能包版本一致；若采用手动导入方式，建议同时关注 [`CHANGELOG.md`](../CHANGELOG.md) 或 `https://www.xiaozhihe.com/cli/latest.json`。

---

## 三、外部 Agent 协同的核心执行纪律

为了让外部 Agent 在真实品牌运营中“不猜数据、不误覆盖、不打扰业务人员”，`SKILL.md` 内置了 6 条核心约束：

1. **真实数据优先，禁止臆测**：
   - 会话首次运行 `xzh version --json` 与 `xzh auth status --json`；路径缺失时直接回退 `~/.local/bin/xzh`（Windows 为 `%USERPROFILE%\.local\bin\xzh.exe`），禁止全盘扫描。
   - 收到 `meta.update_available` 时，在下一次回复中提醒一次。获得用户授权后再升级。
   - 不确定参数时查询本机 `xzh schema --json`，严禁凭记忆编造命令、UUID 或监测数字。
2. **多品牌显式消歧**：
   - 账号下仅有一个可见品牌时可省略 `--brand`；存在多个品牌且用户未明确指定时，先运行 `xzh brand list --json` 列出名称请用户选择，**禁止默认选取第一项**。
3. **并发只读、串行写入**：
   - 互不依赖的只读查询（例如监测概览、已确认问题集、三项诊断列表）可在同轮并发执行。
   - 拉取 → 编辑 → 推送 → 读回等存在依赖的操作必须严格串行，并保留原始未编辑底稿。
4. **严格保护知识库结构化标记**：
   - 严禁擅改 YAML 头中的 `workspace_id`、`doc_id`、`revision`、`kind`。
   - `kind: pdf` 为提取只读文档，不可原地推送，需用 `kb create` 另存为新文章。
   - 完整保留依据 `[1]`（与文件头 `refs` 对应）、事实空缺占位 `【待补充：…】`（无用户提供新事实时不删除不编造）以及知识库图片标记 `![说明](kbimg:uuid)`。
5. **6 类必须人工确认的停顿点（Human-in-the-Loop）**：
   - 标有 `paid_token: true` 的命令先用 `--estimate --json`。除非 `data.execution_plan.requires_token_confirmation` 明确为 `false`，否则须向用户展示余额、预估及收费说明。仅在用户明确同意本次操作后换用 `--confirm-token-cost`，重试或续跑须重新确认。
   - 首次连接或授权失效需要本机浏览器确认；
   - 多个品牌均可能为目标，需要用户指定；
   - 执行 `kb trash`、`kb review`、`kb guide push` 或大幅改写已核对稿件前；
   - 409 版本冲突涉及同一段落实质内容分歧时；
   - 遇到角色或品牌权限不足（退出码 `4`）时。
6. **面向运营人员的交付表达**：
   - 依据退出码（`0–7`）和 `error.code` 做程序分支，不匹配中文报错文案；
   - 对业务人员汇报时，把内部编号翻成文章名、品牌名、保存后的版本号（如“已保存第 4 版”）及可点击的 `web_url`。

---

## 四、执行方案与分步推理

创作、核查与整理默认由 Agent 读取 `brand guidelines` 后自行处理。用 `kb lint` 检查稿件规范，发布前另用 `publish check`。用户明确要求小纸鹤云端服务时才调用对应命令。`--cloud` 仅对本次支持该选项的命令生效。

| 预估回执中的 `execution_plan.actor` | 操作与费用 |
|---|---|
| `rules` | 执行基础规则检查 |
| `agent` | 由当前连接的 Agent 处理。Agent 的模型或工具可能另行计费 |
| `hybrid` | Agent 负责判断，官方搜索或提问仍需确认费用 |
| `cloud` | 在小纸鹤云端执行，先核对会员 Token 费用 |

试点任务由原连接用 `compute status` 核对进度，用 `compute next` 领取材料，依照返回的结构用 `compute submit` 提交判断。等待采集时保留进度，只有 `all_done` 表示全部完成。用户要求转交云端时，先对剩余工作重新预估并确认。详见[发布与运营专题](../skills/xiaozhihe-cli/references/publish-and-ops.md)。

## 五、机器可读命令契约

如果需要在外部工具、评测脚本或自动化校验中解析 `xzh` 命令签名，可直接读取本仓库的 [`schema/commands.json`](../schema/commands.json)（已剔除内部 HTTP 路由，仅包含公开 CLI 契约），或在运行环境中调用 `xzh schema --json` 读取当前本机二进制的实时定义。
