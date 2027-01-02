<div align="center">
  <a href="https://www.xiaozhihe.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/xiaozhihe-logo-reverse.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/xiaozhihe-logo.svg" />
      <img alt="小纸鹤 GEO" src="./assets/xiaozhihe-logo.svg" height="42" />
    </picture>
  </a>

  <h1>小纸鹤 GEO · 官方命令行（<code>xzh</code>）与 Agent Skill</h1>

  <p>
    在 <strong>Claude Code、Codex、Cursor、WorkBuddy、千问办公</strong> 或终端里，查看监测结果并优化品牌内容，了解品牌在 <strong>豆包、DeepSeek、千问、元宝</strong> 中的提及、推荐与信源引用情况。<br />
    <sub>Official CLI (<code>xzh</code>) docs, Agent Skill &amp; plugin manifests for <strong>XiaoZhiHe GEO</strong> (v0.7.9).</sub>
  </p>

  <p>
    <strong>简体中文</strong> ·
    <a href="./README.en.md">English</a>
  </p>

  <p>
    <a href="https://www.xiaozhihe.com/">官方网站</a> ·
    <a href="https://www.xiaozhihe.com/product">产品介绍</a> ·
    <a href="https://www.xiaozhihe.com/demo/overview">免注册示例品牌</a> ·
    <a href="https://www.xiaozhihe.com/signup">免费试测</a> ·
    <a href="https://www.xiaozhihe.com/pricing">套餐与价格</a> ·
    <a href="https://www.xiaozhihe.com/learn">GEO 学习中心</a> ·
    <a href="https://www.xiaozhihe.com/cli/docs">官网命令手册</a>
  </p>
</div>

---

## 它解决什么问题

当用户向 **豆包、DeepSeek、千问、元宝** 提问“XX 行业哪个品牌好”“XX 工具怎么选”时，品牌是否被提及、排在前面还是后面、AI 引用了哪些网页、关于品牌的核心事实有没有说错——这些问题都可以回到具体回答和来源链接逐条核对。

**[小纸鹤 GEO](https://www.xiaozhihe.com/)** 是面向 GEO 服务商与品牌方的一站式 **GEO（Generative Engine Optimization，生成式引擎优化）** 工具平台，覆盖 **意图挖掘 → 品牌监测 → 问题诊断 → 信源与内容优化 → 效果报告** 五个完整环节。**小纸鹤 GEO 只提供工具，不直接为品牌提供 GEO 服务。**

本仓库提供小纸鹤官方标准 **Agent Skill**（[`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/)）、多客户端插件清单、命令行工具 **`xzh`** 使用与安全文档、脱敏命令契约以及 GEO 实战与选型指南，让你把整套 GEO 工作流直接接入日常使用的 AI Agent。

---

## 谁适合用（四类典型场景）

| 你的情况 | 用小纸鹤 GEO 做什么 | 推荐入口 |
|---|---|---|
| **GEO 服务商 / 代理公司**，同时服务多家品牌客户 | 多品牌工作区与成员权限隔离；固定 20–30 题持续监测四家 AI 平台；一键导出带回答原话和来源链接的可核对报告，向甲方清晰交代变化依据 | [服务商与多品牌协同指南](docs/agency-and-multi-brand.md) |
| **集团与多子品牌团队**，想统一口径做长期监测 | 每个子品牌独立问题集与竞品对照（最多 10 个竞品）；网页与官方接口数据同源统计、绝不混算；通过 `xzh` 批量拉取监测、诊断与优化事项 | [工具选型与指标口径核查](docs/tool-selection-and-metrics.md) |
| **中小企业 / 零经验团队**，预算有限想自己上手 | 无需注册即可浏览[示例品牌控制台](https://www.xiaozhihe.com/demo/overview)，注册后可体验四平台[免费试测](https://www.xiaozhihe.com/signup)，对照[五步实战流程](docs/geo-workflow.md)与官网[学习中心](https://www.xiaozhihe.com/learn)逐步落地 | [GEO 五步实战流程](docs/geo-workflow.md) |
| **常用 AI Agent 的运营与开发者**（Claude Code / Codex / Cursor / WorkBuddy / 千问办公） | 装好 `xzh` 与官方技能后，用自然语言直接查可见率、做三项诊断、按品牌已确认事实改稿、做平台发布预检与信源登记 | 下方「快速开始」 |

---

## 连上 AI Agent 后，可以直接这样说

安装并完成一次浏览器授权后，无需背诵命令，直接在你的 AI Agent 中用日常中文发起任务：

| 常见 GEO 诉求 | 你可以这样对 AI Agent 说 | 底层调用的 `xzh` 能力 |
|---|---|---|
| **查品牌在四家 AI 平台的表现** | “看一下品牌最近在豆包、DeepSeek、千问、元宝的品类可见率、前三率和竞品对比，列出主要引用的信源平台。” | `monitor overview`、`monitor answers`、`diagnosis list` |
| **定位为什么没被推荐或事实说错** | “拉取最近一次 AI 搜索诊断和官网可读性诊断，找出没覆盖的核心事实和优先要补的内容缺口。” | `diagnosis show`、`optimization list`、`brand profile` |
| **按已确认事实写稿或改稿** | “先读品牌写作指南和已确认事实，拉取《品牌介绍》按克制口径修订，检查合规规范后再保存。” | `brand guidelines`、`kb pull`、`kb lint`、`kb push`（409 防覆盖） |
| **发稿前检查平台风险与外链规则** | “发知乎和搜狐号前，帮我预检这篇稿件有没有敏感表述或违规外链。” | `publish check`（免费规则预检） |
| **发表后登记我方信源与沉淀资料** | “这篇文章已在搜狐号公开发表，网址是 ……，帮我登记进我方信源，再导出一份品牌资料包留档。” | `source add-article`、`export --with-geo` |
| **查询阶段性报告与准备发布清单** | “查找并导出最近一份效果报告，再准备这篇视频稿的五站发布清单。” | `report list`、`report export`、`publish video-prepare` |

---

## 快速开始：连接你的 AI Agent

终端与用于确认授权的浏览器需在同一台电脑上，且需拥有小纸鹤 GEO 账号（可先前往[官网注册并体验免费试测](https://www.xiaozhihe.com/signup)，也可免注册直接看[示例品牌](https://www.xiaozhihe.com/demo/overview)）。

如需在运行前独立核对下载文件摘要，请先阅读[安装文件与程序的 SHA-256 校验指南](docs/verify-installation.md)。

### 方式一：直接交给你的 AI Agent 安装并配置（推荐）

将下面这句话发给支持终端执行与技能加载的本机 AI Agent：

```text
请按 https://www.xiaozhihe.com/cli/install.md 的说明，安装并配置小纸鹤官方命令行工具（xzh）与技能包，然后发起登录授权。
```

官方安装器会自动把单文件二进制 `xzh` 放入用户目录、校验官网 SHA-256 摘要，并把标准技能包同步挂载到本机**已存在**的 **Claude Code、Codex、Cursor、腾讯 WorkBuddy、千问办公** 技能目录（不创建多余目录，不覆盖你自建的同名技能）。

### 方式二：通过插件 / 技能生态安装技能包（再按指引装 `xzh`）

如果你习惯通过客户端插件市场或 `skills` CLI 管理技能包，本仓库根目录已提供标准 Agent Skill 与多客户端插件清单：

- **通用 Agent Skills CLI**：`npx skills add xiaozhihe-geo/xiaozhihe-cli`
- **Claude Code**：`/plugin marketplace add xiaozhihe-geo/xiaozhihe-cli` 后执行 `/plugin install xiaozhihe-geo@xiaozhihe-geo`
- **Codex**：执行 `codex plugin marketplace add xiaozhihe-geo/xiaozhihe-cli`，再执行 `codex plugin add xiaozhihe-geo@xiaozhihe-geo`。
- **Cursor**：仓库提供 [插件清单](.cursor-plugin/plugin.json) 和 [技能目录](skills/xiaozhihe-cli/)，也可直接用官方安装器。

> 以上方式加载的是官方技能说明；加载后在对话中让 Agent 按 `https://www.xiaozhihe.com/cli/install.md` 安装并授权本机 `xzh` 客户端即可执行真实业务命令。

### 方式三：在终端手动安装并授权

**macOS / Linux（arm64 & amd64）：**

```sh
xzh_http_code=$(curl -q -fsS 'https://www.xiaozhihe.com/cli/install.sh' -o install-xzh.sh -w '%{http_code}') && [ "$xzh_http_code" = 200 ] && sh install-xzh.sh
```

**Windows（PowerShell，amd64）：**

```powershell
$script = Join-Path $env:TEMP ("install-xzh-" + [guid]::NewGuid() + ".ps1")
try {
    Invoke-WebRequest 'https://www.xiaozhihe.com/cli/install.ps1' -UseBasicParsing -MaximumRedirection 0 -ErrorAction Stop -OutFile $script
    & $script
} finally {
    if (Test-Path -LiteralPath $script) { Remove-Item -LiteralPath $script }
}
```

**发起本机浏览器授权与核验：**

```sh
xzh auth login --json
xzh me --json
xzh brand list --json
```

执行 `xzh auth login --json` 后，终端会生成核对码（如 `XZH-8492`）并打开本机浏览器进入小纸鹤独立授权页，核对设备名称、核对码与所属组织并点击「允许连接」即完成授权。详细说明与升级步骤见 **[安装、授权与升级指南](docs/install-and-auth.md)**。

---

## 核心能力与收费透明边界（v0.7.9）

`xzh` 实时继承当前账号在目标组织中的角色权限与品牌范围（只读成员仅可查询，已归档品牌只读），全部 212 条命令见 **[命令参考手册](docs/commands.md)**。

| 业务领域 | 开放级别 | 代表能力 |
|---|---|---|
| **意图挖掘与问题集** | 按权限读写 | 查询、分类、管理品牌问题集 `question list/classify`（每品牌 20–30 题） |
| **品牌监测与三项诊断** | 按权限查询和操作 | 查看四家 AI 平台监测概览 `monitor overview`、回答原话与引用 `monitor answers`、三项诊断进度与结果 `diagnosis show`、管理优化事项 `optimization action` |
| **品牌知识库与图文** | 读写（只读成员仅读） | 目录树 `kb tree`、搜索 `kb search`、带图拉取 `kb pull --with-images`、带版本号防覆盖保存 `kb push`、规范检查 `kb lint`、图库与封面维护 `kb image`、AI 写作指南 `kb guide` |
| **写作口径、审稿与预检** | 规则检查免费；云端 AI 按量计费 | 三档写作尺度（`full` / `restrained` / `strict`）、对话审稿 `kb audit`、按建议改写 `kb rewrite`、按目标平台规则做发布前预检 `publish check` |
| **品牌资料、我方信源与导出** | 按权限读写 | 读取规范与已确认事实 `brand guidelines`、维护官网与账号 `source save`、登记公开文章 `source add-article`、离线导出品牌资料包 `export --with-geo` |
| **多平台发文与视频清单** | 预检、入队与管理 | 预检后提交任务给在线 Chrome 助手 `publish create`、`publish clean --dry-run` 预览清理；`publish video-prepare` 准备最多五站视频清单（原片由本人在浏览器选择、发表后登记链接） |
| **效果报告、用量与工单** | 按权限操作 | 创建与导出诊断/效果报告 `report create/export`、查套餐与用量 `billing status`、`billing usage`，提交与跟进工单 `support create`、`support list` |

**费用确认红线（先估后花，绝不静默扣费）**：
- 读取品牌规范后由外部 Agent 自行整理写稿、规则检查 `kb lint`、发布预检 `publish check`、离线导出 `export` 与常规数据查询**不消耗小纸鹤会员 Token**。
- 25 条可能消耗会员 Token 的命令均在 [`schema/commands.json`](schema/commands.json) 中标有 `paid_token: true`。执行前必须先带 `--estimate --json` 查看执行方案与预计消耗；仅当 `data.execution_plan.requires_token_confirmation` 明确为 `false` 时可直接执行，其余情况须向用户说明余额与预估、获明确同意后才替换为 `--confirm-token-cost` 执行一次。
- 试点账号可通过当前 Agent 分步处理部分监测、诊断与优化判定任务（详见[外部 AI Agent 接入指南](docs/agent-integration.md)）。现行订阅套餐与额度以[官网价格页](https://www.xiaozhihe.com/pricing)为准。

---

## 仓库目录导航

| 路径 | 用途 |
|---|---|
| [`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/) | 遵循开放 Agent Skills 规范的官方技能包（`SKILL.md` 总路由 + `references/` 5 份按需专题） |
| [`docs/geo-workflow.md`](docs/geo-workflow.md) | **GEO 实战指南**：从意图挖掘到效果报告的五步落地流程与常见误区 |
| [`docs/agency-and-multi-brand.md`](docs/agency-and-multi-brand.md) | **多品牌与服务商指南**：代理公司与集团多子品牌的隔离监测、权限与交付规范 |
| [`docs/tool-selection-and-metrics.md`](docs/tool-selection-and-metrics.md) | **选型与口径核查**：GEO 工具采购避坑、同源统计原则与六项指标核查清单 |
| [`docs/install-and-auth.md`](docs/install-and-auth.md) | 安装校验、5 家客户端自动挂载、OAuth 2.1 授权与 `xzh upgrade` 同步升级 |
| [`docs/commands.md`](docs/commands.md) | 全部公开命令分组清单、全局参数、写作尺度与退出码 `0–7` |
| [`docs/security-and-boundaries.md`](docs/security-and-boundaries.md) | OAuth 2.1（PKCE S256）、本机凭据存储、刷新令牌轮换、409 乐观锁与权限硬隔离说明 |
| [`docs/agent-integration.md`](docs/agent-integration.md) | 外部 AI Agent 集成规范、渐进式披露、6 类人工确认点与分步推理协议 |
| [`docs/verify-installation.md`](docs/verify-installation.md) | 安装脚本、五平台程序与技能归档的独立 SHA-256 校验指南 |
| [`schema/commands.json`](schema/commands.json) | 机器可读的脱敏命令契约（不含内部 HTTP 接口路径） |
| [`examples/`](examples/) | 虚构品牌「清风茶具」的脱敏知识库稿件、协同工作流与 JSON 回执示例 |
| [`CHANGELOG.md`](CHANGELOG.md) | 正式版本更新历史与校验清单入口 |
| [`SECURITY.md`](SECURITY.md) | 安全漏洞私密上报渠道 |

---

## 开放边界、安全与官方链接

- **开放范围说明**：本仓库公开托管小纸鹤 GEO 的标准 Agent Skill、插件清单、接入与实战文档、脱敏命令契约与示例；小纸鹤 GEO SaaS 平台服务、浏览器采集插件及预编译 `xzh` 客户端以闭源商业软件形式由官网提供服务与分发（见 [`LICENSE`](LICENSE) 与 [`NOTICE`](NOTICE)）。
- **高危能力硬隔离**：修改密码、成员权限、会员付款、彻底删除品牌/文档及浏览器配对均在服务端硬隔离，CLI 与外部 Agent 始终无权调用，须在官网控制台完成。
- **同步升级**：已连接设备运行 `xzh upgrade --check --json` 检查更新，确认后运行 `xzh upgrade --json` 同步升级工具与技能包，原有授权不丢失。
- **问题反馈**：文档勘误、CLI 使用问题或 Agent Skill 建议，欢迎在 [Issues](https://github.com/xiaozhihe-geo/xiaozhihe-cli/issues) 提交；涉及账号、付费或安全问题请勿公开发帖，请联系 `hello@xiaozhihe.com`。
- **官方扩展阅读**：
  - [产品介绍：从意图挖掘到效果报告](https://www.xiaozhihe.com/product)
  - [GEO 监测指标与公开口径](https://www.xiaozhihe.com/methodology)
  - [套餐与价格（公开透明，支持按月/按年订阅）](https://www.xiaozhihe.com/pricing)
  - [GEO 学习中心（8 节系统概念课 + 8 节产品使用教程）](https://www.xiaozhihe.com/learn)
  - [常见问题与合规说明](https://www.xiaozhihe.com/faq)
