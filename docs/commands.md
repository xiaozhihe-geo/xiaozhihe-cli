# 命令参考手册（xzh v0.5.0）

本文列出小纸鹤官方命令行工具 **`xzh 0.5.0`** 全部 **36 条公开命令**、全局参数、选项说明与退出码规范。

- 机器可读契约文件：[`schema/commands.json`](../schema/commands.json)
- 官网在线手册：[`https://www.xiaozhihe.com/cli/docs`](https://www.xiaozhihe.com/cli/docs)
- 本机实时清单：执行 `xzh schema --json` 可读取当前已安装二进制实际支持的命令与参数（如文档与本机版本存在差异，以本机 `schema` 为准，并可通过 `xzh upgrade` 同步更新）。

---

## 一、全局参数与通用规则

| 参数 | 简写 | 说明 |
|---|---|---|
| `--json` | — | 以机器可读 JSON 格式输出（成功返回 `data` + `meta`，失败返回 `error` + `meta`）。推荐所有脚本与 AI Agent 统一携带 |
| `--brand <品牌UUID>` | — | 指定目标品牌编号。**账号在当前组织仅有一个可见品牌时可省略**；有多个可见品牌时建议显式指定 |
| `--file <路径>` | `-f` | 指定输入 Markdown 文件路径 |
| `--output <路径>` | `-o` | 指定本地输出文件或目录路径 |

**开关型参数**（直接书写参数名，无需加 `=true`）：`--check`、`--with-images`、`--with-geo`、`--include-pending`、`--zip`。

**分页参数**：支持列表分页的命令接受 `--offset <非负整数>` 与 `--limit <1–100>`。

**写作尺度（`--stance`）**：
- `full`（宽松）：适合品牌完整介绍类稿件；
- `restrained`（标准）：适合行业方法与客观评测类稿件；
- `strict`（严格）：适合专业实操与严审平台稿件。

---

## 二、全部 36 条命令分类清单

### 1. 环境、版本与授权（7 条，不限定品牌）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh schema` | — | 本地 | 查看本机程序支持的全部命令、选项与退出码 |
| `xzh version` | — | 本地 | 查看当前客户端版本号 |
| `xzh upgrade` | `[--check]` | 本地/升级 | 检查并同步升级命令行工具与技能包（加 `--check` 仅检查） |
| `xzh auth login` | `[--device <名称>]` | OAuth | 打开本机浏览器确认设备与组织，完成 OAuth 2.1 授权 |
| `xzh auth status` | — | 只读 | 核验当前本机连接是否有效 |
| `xzh auth logout` | — | 写入 | 撤销本机连接并清理本地授权凭据 |
| `xzh me` | — | 只读 | 查看当前登录账号、所属组织与角色 |

### 2. 品牌资料与离线导出（3 条）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh brand list` | — | 只读（组织级） | 列出当前组织下可见的全部品牌 |
| `xzh brand profile` | `[--brand <UUID>]` | 只读 | 查看目标品牌的资料与已确认品牌事实 |
| `xzh export` | `-o <路径>`（必填） `[--with-geo] [--include-pending] [--zip]` | 只读导出（免费） | 将品牌资料包导出到本地目录或压缩包（含已确认事实、写作指南、生效文档与我方信源） |

### 3. 我方信源管理（2 条）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh source list` | `[--brand <UUID>]` | 只读 | 查看品牌已登记的官网、账号与公开文章信源 |
| `xzh source add-article` | `--url <公开网址>`（必填） `[--platform <平台>] [--title <标题>]` | 写入 | 登记已公开可读的文章网址进入我方信源（不代用户发稿） |

### 4. 品牌知识库文档与 AI 写作指南（10 条）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh kb tree` | `[--brand <UUID>]` | 只读 | 查看品牌知识库文件夹目录与文档清单 |
| `xzh kb search <关键词>` | `[--brand <UUID>]` | 只读 | 按关键词搜索品牌知识库文档 |
| `xzh kb pull <文档编号>` | `[-o <文件>] [--with-images] [--images-dir <目录>]` | 只读 | 拉取带 YAML 文件头的 Markdown（可选同步下载正文插图与封面） |
| `xzh kb create` | `-f <文件>`（必填） `[--folder <UUID>] [--cover <图>] [--image-root <目录>] [--stance <尺度>] [--note <说明>] [--request-id <UUID>]` | 写入 | 在指定文件夹新建知识库文档（默认进入「待核对」） |
| `xzh kb push <文件>` | `[--cover <图>] [--image-root <目录>] [--stance <尺度>] [--note <说明>] [--request-id <UUID>]` | 写入 | 按文件头 `revision` 校验版本后保存改稿（冲突返回退出码 `5`） |
| `xzh kb review <文档编号>` | `[--revision <正整数>]` | 写入 | 将指定版本的文档标记为「已核对」 |
| `xzh kb move <文档编号>` | `--folder <UUID>`（必填） | 写入 | 将文档移动到目标文件夹 |
| `xzh kb trash <文档编号>` | `[--brand <UUID>]` | 写入 | 将文档移入 30 天回收站（不提供彻底删除） |
| `xzh kb guide get` | `[-o <文件>]` | 只读 | 读取带版本号的 JSON 格式 AI 写作指南及平台默认尺度 |
| `xzh kb guide push <文件>` | `[--request-id <UUID>]` | 写入 | 按版本号保存已修改的 JSON 格式 AI 写作指南 |

### 5. 品牌图库与插图维护（3 条）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh kb image upload <图片文件>` | `[--kind inline\|cover] [--label <说明>]` | 写入 | 上传图片到当前品牌图库（相同内容自动去重复用，单张上限 5 MB） |
| `xzh kb image list` | `[--brand <UUID>]` | 只读 | 查看当前品牌图库最近 40 张图片 |
| `xzh kb image pull <图片编号>` | `-o <输出文件>`（必填） | 只读 | 使用品牌凭据将单张私有图库图片下载到本地 |

### 6. 口径审稿、改写与发布预检（3 条）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh kb audit <文档编号>` | `[--stance <尺度>] [--prompt <要求>] [--history <JSON文件>] [--request-id <UUID>]` | 审稿（**消耗会员 Token**） | 按目标口径对话审稿，返回主问题覆盖、修改建议、建议标题与风险原句 |
| `xzh kb rewrite <文档编号>` | `--stance <尺度>`（必填） `[--prompt <要求>] [--history <JSON文件>] [--save-as <新标题>] [--revision <版本>] [--request-id <UUID>]` | 写入（**消耗会员 Token**） | 按审稿建议原地改写本篇，或通过 `--save-as` 在原文件夹另存新稿（均进入待核对） |
| `xzh publish check <文档编号>` | `[--sites <平台列表>]` | 只读（**不消耗 Token**） | 预检目标平台的风险原句与外链支持策略（省略 `--sites` 返回全部平台） |

### 7. GEO 监测、诊断、优化与报告（8 条，全部只读）

| 命令 | 参数与选项 | 类型 | 用途 |
|---|---|---|---|
| `xzh monitor overview` | `[--brand <UUID>]` | 只读 | 查看品牌监测概览与核心指标 |
| `xzh monitor answers` | `[--offset <整数>] [--limit <1–100>]` | 只读 | 分页读取 AI 回答原话、平台、时间与引用链接 |
| `xzh question list` | `[--brand <UUID>]` | 只读 | 查看已确认问题集 |
| `xzh diagnosis list` | `[--brand <UUID>]` | 只读 | 查看官网、AI 搜索、AI 回答三项诊断状态列表 |
| `xzh diagnosis show <site\|search\|answer>` | `[--brand <UUID>]` | 只读 | 查看单项诊断详情（`site` 官网 / `search` AI 搜索 / `answer` AI 回答） |
| `xzh optimization list` | `[--brand <UUID>]` | 只读 | 查看当前优化事项清单与关联依据 |
| `xzh report list` | `[--offset <整数>] [--limit <1–100>]` | 只读 | 分页查看历史效果报告列表 |
| `xzh report show <报告编号>` | `[--brand <UUID>]` | 只读 | 读取指定历史报告详情 |

---

## 三、结构化输出与退出码规范

启用 `--json` 时，所有命令统一向 `stdout` 输出 JSON，供脚本和外部 AI Agent 精确分支：

- **成功回执**：包含 `data`（业务载荷）与 `meta`（含 `request_id`、`server_time`、版本信息及可选 `update_available`）。
- **失败回执**：包含 `error`（含 `code`、`message`，以及视场景返回的 `retry_after`、`expected_revision`、`current_revision`、`next_action`）与可选 `meta`。

| 退出码 | 含义 | 推荐程序/Agent 处置方式 |
|---|---|---|
| `0` | 成功 | 读取 `data`，核对对象编号、版本号或 `web_url` |
| `1` | 其他错误或网络异常 | 检查 `error.code`；写操作网络中断时先读回对象最新状态，确认是否已落库再决定重试 |
| `2` | 参数或输入文件错误 | 检查必填项、文件头 YAML 或参数格式；不确定时调用 `xzh schema --json` |
| `3` | 未登录或授权失效 | 提示用户执行 `xzh auth login --json` 重新完成本机浏览器授权 |
| `4` | 权限不足或只读状态 | 停止写入并说明所需权限，保留用户本地改稿 |
| `5` | 版本冲突（409）或重复提交编号冲突 | 版本冲突时按「保留本地改稿 → `kb pull` 拉取最新版到另一文件 → 三方合并 → 新版头重推」处理 |
| `6` | 触发限频（429） | 严格等待 `error.retry_after` 指定的秒数后重试，保留原提交内容与 `--request-id` |
| `7` | 客户端低于最低兼容版本（426） | 经用户同意后执行 `xzh upgrade --json` 完成升级，再继续原任务 |
