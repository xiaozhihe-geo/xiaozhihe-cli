<div align="center">
  <a href="https://www.xiaozhihe.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/xiaozhihe-logo-reverse.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/xiaozhihe-logo.svg" />
      <img alt="小纸鹤 GEO" src="./assets/xiaozhihe-logo.svg" height="42" />
    </picture>
  </a>

  <h1>小纸鹤 GEO 官方 CLI（<code>xzh</code>）与 Agent Skill</h1>

  <p>
    让外部 AI Agent 与命令行终端通过 OAuth 2.1 安全协同操作小纸鹤 GEO 控制台能力。<br />
    <sub>Official CLI docs, public command schema, and standard Agent Skill for <strong>XiaoZhiHe GEO</strong> (v0.7.4).</sub>
  </p>

  <p>
    <a href="https://www.xiaozhihe.com/">官方网站</a> ·
    <a href="https://www.xiaozhihe.com/product">产品介绍</a> ·
    <a href="https://www.xiaozhihe.com/cli/docs">官网命令手册</a> ·
    <a href="https://www.xiaozhihe.com/demo/overview">免注册示例品牌</a> ·
    <a href="https://www.xiaozhihe.com/signup">免费试测</a> ·
    <a href="https://www.xiaozhihe.com/learn">GEO 学习中心</a>
  </p>
</div>

---

## 简介

**[小纸鹤 GEO](https://www.xiaozhihe.com/)** 是面向 GEO 服务商与品牌方的一站式 **GEO（Generative Engine Optimization，生成式引擎优化）** 工具平台，覆盖 **豆包、DeepSeek、千问、元宝** 四家 AI 平台电脑网页版监测，串联意图挖掘、品牌监测、问题诊断、信源与内容优化、效果报告五个环节。

本仓库是小纸鹤 GEO 的**官方公开文档与 Agent 技能仓库**，用于托管：

- 标准化的多文件 Agent Skill（[`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/)，当前版本 **`0.7.4`**）；
- 官方命令行工具 **`xzh`** 的安装、OAuth 2.1 授权、197 条命令参考与安全边界说明（[`docs/`](docs/)）；
- 机器可读的脱敏命令清单（[`schema/commands.json`](schema/commands.json)）与虚构品牌协同示例（[`examples/`](examples/)）。

> **English Summary**: `xiaozhihe-cli` is the official public documentation and Agent Skill repository for **XiaoZhiHe GEO** (`xzh` CLI). It enables external AI agents and terminal users to securely connect to an authorized XiaoZhiHe GEO workspace via **OAuth 2.1 (PKCE S256)**—reading monitoring & diagnostic insights, editing brand knowledge-base articles with optimistic locking, running pre-publish risk checks, exporting brand packs, and registering public citation sources. Precompiled binaries and installation scripts are distributed exclusively from `https://www.xiaozhihe.com/cli/install.md` (and `latest.json`).

> **开放边界说明**：小纸鹤 GEO SaaS 平台服务与 `xzh` 预编译二进制客户端以闭源形式由官网提供服务；本仓库仅公开技能说明、接入文档、脱敏命令清单与示例，不包含平台源码。所有业务访问均以用户本人在小纸鹤账号下的实时角色与品牌权限为准。

---

## 快速开始：两步连接你的 AI Agent

终端与授权浏览器需在同一台电脑上，且需拥有小纸鹤 GEO 账号（可先前往 [官网注册并体验免费试测](https://www.xiaozhihe.com/signup)）。

如需在运行前核对下载文件，请查看[安装文件与程序的 SHA-256 校验指南](docs/verify-installation.md)。

### 方式一：直接交给你的 AI Agent 执行（推荐）

将下面这句话发给支持终端执行与技能加载的本机 AI Agent：

```text
请按 https://www.xiaozhihe.com/cli/install.md 的说明，安装并配置小纸鹤官方命令行工具（xzh）与技能包，然后发起登录授权。
```

### 方式二：在终端手动安装并授权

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

执行 `xzh auth login --json` 后，终端会生成核对码（如 `XZH-8492`）并自动打开本机浏览器进入小纸鹤独立授权页，核对设备名称、核对码与所属组织并点击「允许连接」即完成授权。详细安装路径、客户端自动挂载清单与升级方式见 **[安装、授权与升级指南](docs/install-and-auth.md)**。

---

## 已开放能力与严守边界（v0.7.4）

`xzh` 实时继承当前账号在目标组织中的角色权限与品牌访问范围（只读成员仅可查询，已归档品牌只读）。

| 业务领域 | 开放级别 | 核心能力与代表命令 |
|---|---|---|
| **品牌知识库与图文** | 读写（只读成员仅读） | 目录树 `kb tree`、搜索 `kb search`、带图拉取 `kb pull --with-images`、新建 `kb create`、带版本号改稿 `kb push`、核对 `kb review`、移动 `kb move`、移入 30 天回收站 `kb trash`、图库维护 `kb image`、AI 写作指南 `kb guide get/push` |
| **写作口径、审稿与预检** | 云端审稿、改写按量计费，规则检查免费 | 按品牌规范检查 `kb lint`、三档写作尺度（`full` / `restrained` / `strict`）、对话审稿 `kb audit`、原地改写或另存 `kb rewrite`、按平台发布预检 `publish check` |
| **品牌资料、导出与信源** | 按权限读写 | 读取品牌资料 `brand profile`、保存官网与账号 `source save`、批量登记文章 `source add-articles`、导出资料包 `export` |
| **多平台发布** | 预检、入队和管理 | `publish create` 提交任务给在线 Chrome 助手。先用 `publish show` 核对回执，清理前用 `publish clean` 加 `--dry-run` 预览。公众号由本人保存草稿或发表 |
| **视频发布** | 准备清单与管理记录 | `publish video-prepare` 最多准备五站清单。本人在浏览器选择原片并确认上传，在各站发表后凭作品链接登记 |
| **监测、诊断与优化** | 按权限查询和操作 | 查看问题集 `question list`、监测状态 `monitor state` 和诊断进度 `diagnosis progress`，查看和处理优化事项 `optimization action` |
| **报告、用量与工单** | 按权限操作 | 创建报告 `report create`、导出 `report export`、查看用量 `billing usage`、查询工单 `support list` |

**先看谁执行、是否收费。** Agent 可用 `brand guidelines` 读取规范和已确认事实，自行整理、写稿和核查。23 条可能消耗会员 Token 的命令标有 `paid_token: true`。先加 `--estimate --json`，只有 `data.execution_plan.requires_token_confirmation` 明确为 `false` 时，才可按授权直接执行。其他情况先说明余额、预估和费用，用户同意后将预估开关换成 `--confirm-token-cost` 执行一次。收费任务重试或续跑须重新确认。

试点账号可由当前 Agent 分步处理部分监测、诊断和优化任务。官方搜索或提问仍可能收费，Agent 自身的模型或工具也可能另计费。详见[执行方案与分步推理](docs/agent-integration.md)。修改密码、成员权限、会员付款和浏览器配对仍在网页完成。

---

## 典型协同场景

完成连接后，你可以直接在常用 AI Agent 中用自然语言驱动以下闭环：

1. **监测复盘与缺口定位**：并发读取品牌监测概览、三项诊断与优化事项，对照 AI 回答原话和已确认品牌事实，快速定位待优化主题。
2. **知识库安全改稿与插图维护**：拉取带 YAML 文件头与版本号的 Markdown 稿件，按已确认事实修订并附带插图/封面，推送时自动校验版本（遇冲突走三方合并，绝不静默覆盖网页修改）。
3. **发布前风险预检与公开信源登记**：执行 `publish check` 提前识别目标平台的风险表述与外链规则；本人公开发表文章后，再通过 `source add-article` 登记公开网址进入我方信源。
4. **品牌资料包离线导出**：执行 `xzh export -o ./brand-pack --with-geo` 将品牌已确认事实、写作指南、生效文档、我方信源与近期监测摘要整理为本地目录或 ZIP 留档。

完整命令清单见 **[197 条命令参考](docs/commands.md)**，端到端示例与脱敏回执见 **[示例目录](examples/)**。

---

## 仓库目录导航

| 路径 | 用途 |
|---|---|
| [`skills/xiaozhihe-cli/`](skills/xiaozhihe-cli/) | 遵循开放 Agent Skills 规范的官方技能包（`SKILL.md` 总路由 + `references/` 5 份按需专题） |
| [`docs/install-and-auth.md`](docs/install-and-auth.md) | 安装脚本校验、5 家客户端自动挂载、私有沙箱兜底、OAuth 授权与 `xzh upgrade` 同步升级 |
| [`docs/commands.md`](docs/commands.md) | 全部 197 条命令的分组说明、全局参数、分页规则、写作尺度与退出码 `0–7` |
| [`docs/security-and-boundaries.md`](docs/security-and-boundaries.md) | OAuth 2.1（PKCE S256）、系统钥匙串、刷新令牌轮换、乐观锁、外链图校验与权限隔离说明 |
| [`docs/agent-integration.md`](docs/agent-integration.md) | 面向外部 AI Agent 与开发者的接入规范、渐进式披露、6 类人工确认点与并发/串行纪律 |
| [`schema/commands.json`](schema/commands.json) | 机器可读的脱敏命令契约（不含内部接口路径） |
| [`examples/`](examples/) | 虚构品牌「清风茶具」的脱敏知识库稿件、协同工作流与 JSON 回执示例 |
| [`CHANGELOG.md`](CHANGELOG.md) | 版本更新历史与官网 SHA-256 校验入口 |
| [`SECURITY.md`](SECURITY.md) | 支持版本与安全漏洞私密上报渠道 |

---

## 更新、反馈与官方链接

- **同步升级**：已连接设备运行 `xzh upgrade --check --json` 查看新版，确认后执行 `xzh upgrade --json` 同步升级工具与技能包，原有授权不丢失。
- **问题与建议**：CLI 使用问题、文档勘误或 Agent Skill 改进建议，欢迎在 [Issues](https://github.com/xiaozhihe-geo/xiaozhihe-cli/issues) 提交；涉及账号、付费或安全漏洞请勿在公开 Issue 贴出隐私信息，请联系 `hello@xiaozhihe.com`。
- **官网扩展阅读**：
  - [产品介绍：从意图挖掘到效果报告](https://www.xiaozhihe.com/product)
  - [GEO 监测指标与公开口径](https://www.xiaozhihe.com/methodology)
  - [套餐与价格（按月/按年订阅，以官网实时方案为准）](https://www.xiaozhihe.com/pricing)
  - [GEO 学习中心（8 节系统概念课 + 8 节产品使用教程）](https://www.xiaozhihe.com/learn)
  - [常见问题与合规说明](https://www.xiaozhihe.com/faq)
