# 命令参考手册（xzh v0.6.0）

本文列出小纸鹤官方命令行工具 **`xzh 0.6.0`** 全部 **179 条公开命令**、全局参数、选项说明与退出码规范。

- 机器可读契约文件：[`schema/commands.json`](../schema/commands.json)
- 官网在线手册：[`https://www.xiaozhihe.com/cli/docs`](https://www.xiaozhihe.com/cli/docs)
- 本机实时清单：执行 `xzh schema --json` 可读取当前已安装二进制实际支持的命令与参数（如文档与本机版本存在差异，以本机 `schema` 为准，并可通过 `xzh upgrade` 同步更新）。

---

## 一、全局参数与通用规则

| 参数 | 简写 | 说明 |
|---|---|---|
| `--json` | — | 以机器可读 JSON 格式输出（成功返回 `data` + `meta`，失败返回 `error` + `meta`）。推荐所有脚本与 AI Agent 统一携带 |
| `--brand <品牌UUID>` | — | 指定目标品牌编号。**账号在当前组织仅有一个可见品牌时可省略**；有多个可见品牌时建议显式指定 |
| `--file <路径>` | `-f` | 指定输入 JSON、Markdown 或上传文件路径 |
| `--output <路径>` | `-o` | 指定本地输出文件或目录路径 |

**先核对范围。** 标为「品牌」的命令可用 `--brand` 指定品牌。下表用尖括号表示要替换的位置参数，粗体表示清单列出的必填选项。部分操作还需要按业务填写文件内容或满足组合条件，详见[官方技能](../skills/xiaozhihe-cli/SKILL.md)。

**先核对费用。** 20 条收费命令列出各自的费用说明。先加 `--estimate --json` 展示余额与预估，缺少预估时说明按实际用量计费。只有用户明确同意本次任务后，才将 `--estimate` 替换成 `--confirm-token-cost` 执行一次。重试和续跑须重新确认。清理发布记录先加 `--dry-run` 预览。

## 二、179 条命令分类清单

### 1. 安装、授权与设备（8 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh schema` | — | 本机 | 查看全部命令与参数 |
| `xzh version` | — | 本机 | 查看客户端版本 |
| `xzh upgrade` | `--check` | 本机 | 检查并同步升级命令行与技能包 |
| `xzh auth login` | `--device` | 授权 | 打开浏览器确认设备和组织 |
| `xzh auth status` | — | 查询 | 核验当前连接 |
| `xzh auth logout` | — | 写入 | 撤销本机连接 |
| `xzh auth devices` | — | 查询 | 查看本组织授权设备 |
| `xzh auth device-revoke <grant_id>` | — | 写入 | 撤销设备授权 |

### 2. 账号资料（2 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh me` | — | 查询 | 查看账号与组织 |
| `xzh me update` | `--file` | 写入 | 更新账号资料 |

### 3. 品牌与事实（12 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh brand list` | — | 查询 | 列出可见品牌 |
| `xzh brand profile` | — | 品牌 · 查询 | 查看品牌资料与已确认事实 |
| `xzh brand create` | `--file` `--request-id` `--name` `--industry` `--category` | 写入 | 创建品牌 |
| `xzh brand show` | — | 品牌 · 查询 | 查看品牌 |
| `xzh brand rename` | `--file` `--name` | 品牌 · 写入 | 重命名品牌 |
| `xzh brand status` | `--file` `--status` | 品牌 · 写入 | 归档或恢复品牌 |
| `xzh brand update` | `--file` | 品牌 · 写入 | 更新品牌资料 |
| `xzh brand log` | — | 品牌 · 查询 | 查看品牌变更记录 |
| `xzh brand facts push` | `--file` `--request-id` | 品牌 · 写入 | 保存品牌事实 |
| `xzh brand material upload` | **`--file`** | 品牌 · 写入 | 上传品牌资料并提取文字 |
| `xzh brand facts organize-status` | — | 品牌 · 查询 | 查看品牌事实整理进度 |
| `xzh brand facts organize` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI整理品牌事实。AI整理品牌事实会消耗会员 Token，按实际用量计费。 |

### 4. 资料包导出（2 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh export` | **`--output`** `--with-geo` `--include-pending` `--zip` | 品牌 · 导出 | 将当前品牌资料包导出到本地目录 |
| `xzh export preview` | — | 品牌 · 查询 | 预览品牌资料包 |

### 5. 我方信源（7 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh source list` | — | 品牌 · 查询 | 查看官网、账号与公开文章 |
| `xzh source add-article` | **`--url`** `--platform` `--title` | 品牌 · 写入 | 登记已公开的文章网址 |
| `xzh source save` | `--file` `--request-id` | 品牌 · 写入 | 保存我方信源 |
| `xzh source articles` | `--site` `--q` | 品牌 · 查询 | 查询登记文章 |
| `xzh source add-articles` | `--file` | 品牌 · 写入 | 批量登记文章 |
| `xzh source remove-article <content_id>` | — | 品牌 · 写入 | 移除登记文章 |
| `xzh source restore-article` | `--file` `--url` | 品牌 · 写入 | 恢复登记文章 |

### 6. 知识库与写作（44 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh kb tree` | — | 品牌 · 查询 | 查看文件夹与文档 |
| `xzh kb search <关键词>` | — | 品牌 · 查询 | 搜索知识库 |
| `xzh kb pull <文档编号>` | `--output` `--with-images` `--images-dir` | 品牌 · 查询 | 拉取带 YAML 文件头的 Markdown |
| `xzh kb create` | `--folder` **`--file`** `--cover` `--image-root` `--stance` `--note` `--request-id` | 品牌 · 写入 | 在指定文件夹创建待核对文档 |
| `xzh kb push <文件>` | `--cover` `--image-root` `--stance` `--note` `--request-id` | 品牌 · 写入 | 按文件版本保存改稿 |
| `xzh kb image upload <图片文件>` | `--kind` `--label` | 品牌 · 写入 | 上传并复用品牌正文图或封面 |
| `xzh kb image list` | — | 品牌 · 查询 | 查看品牌最近 40 张图库图片 |
| `xzh kb image pull <图片编号>` | **`--output`** | 品牌 · 查询 | 下载一张私有图片到指定文件 |
| `xzh kb audit <文档编号>` | `--stance` `--prompt` `--history` `--request-id` `--file` `--confirm-token-cost` `--estimate` | 品牌 · 收费查询 | 按口径审稿、回答追问并给出修改建议。按口径审稿、回答追问并给出修改建议会消耗会员 Token，按实际用量计费。 |
| `xzh kb rewrite <文档编号>` | **`--stance`** `--prompt` `--history` `--save-as` `--revision` `--request-id` `--file` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 按审稿建议修改本篇或另存新稿，进入待核对。按审稿建议修改本篇或另存新稿，进入待核对会消耗会员 Token，按实际用量计费。 |
| `xzh kb review <文档编号>` | `--revision` | 品牌 · 写入 | 确认指定版本 |
| `xzh kb move <文档编号>` | **`--folder`** | 品牌 · 写入 | 移动到指定文件夹 |
| `xzh kb trash <文档编号>` | — | 品牌 · 写入 | 移至三十天回收站 |
| `xzh kb guide get` | `--output` | 品牌 · 查询 | 读取带版本的 JSON 写作指南 |
| `xzh kb guide push <文件>` | `--request-id` | 品牌 · 写入 | 保存已编辑的 JSON 写作指南 |
| `xzh kb folder create` | `--file` `--name` `--parent-id` | 品牌 · 写入 | 创建文件夹 |
| `xzh kb folder rename <folder_id>` | `--file` `--name` `--parent-id` `--move` | 品牌 · 写入 | 重命名或移动文件夹 |
| `xzh kb folder delete <folder_id>` | — | 品牌 · 写入 | 将文件夹移入回收站 |
| `xzh kb rename <doc_id>` | `--file` `--title` `--stance` | 品牌 · 写入 | 修改文档标题或口径 |
| `xzh kb versions <doc_id>` | — | 品牌 · 查询 | 查看历史版本列表 |
| `xzh kb version <doc_id> <version_id>` | — | 品牌 · 查询 | 查看指定版本 |
| `xzh kb restore <doc_id>` | `--file` `--revision` `--version-id` | 品牌 · 写入 | 恢复文档版本 |
| `xzh kb download <doc_id>` | `--inline` **`--output`** | 品牌 · 查询 | 下载文档 |
| `xzh kb upload <folder_id>` | **`--file`** | 品牌 · 写入 | 上传知识库文件 |
| `xzh kb raw list` | — | 品牌 · 查询 | 查看资料原件列表 |
| `xzh kb raw show <raw_id>` | — | 品牌 · 查询 | 查看原件详情 |
| `xzh kb raw download <raw_id>` | `--inline` **`--output`** | 品牌 · 查询 | 下载原件 |
| `xzh kb raw trash <raw_id>` | — | 品牌 · 写入 | 将原件移入回收站 |
| `xzh kb trash list` | — | 品牌 · 查询 | 查看回收站 |
| `xzh kb trash restore <trash_id>` | — | 品牌 · 写入 | 恢复回收站内容 |
| `xzh kb guide log` | — | 品牌 · 查询 | 查看指南变更记录 |
| `xzh kb guide restore` | `--file` `--request-id` `--expected-revision` `--revision` | 品牌 · 写入 | 恢复指南版本 |
| `xzh kb guide organize` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI整理写作指南。AI整理写作指南会消耗会员 Token，按实际用量计费。 |
| `xzh kb guide try` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI试写。AI试写会消耗会员 Token，按实际用量计费。 |
| `xzh kb polish <doc_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI润色改写。AI润色改写会消耗会员 Token，按实际用量计费。 |
| `xzh kb check-facts <doc_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI检查全文。AI检查全文会消耗会员 Token，按实际用量计费。 |
| `xzh kb cover generate` | `--file` `--request-id` `--prompt` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI生成封面。AI生成封面会消耗会员 Token，按实际用量计费。 |
| `xzh kb meta suggest <doc_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI补齐发布素材。AI补齐发布素材会消耗会员 Token，按实际用量计费。 |
| `xzh kb write status` | — | 品牌 · 查询 | 查看写作状态 |
| `xzh kb write related` | `--topic` | 品牌 · 查询 | 查询相关资料 |
| `xzh kb write platforms` | `--file` | 品牌 · 写入 | 保存写作平台 |
| `xzh kb write plan` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI规划选题。AI规划选题会消耗会员 Token，按实际用量计费。 |
| `xzh kb write run` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI批量写稿。AI批量写稿会消耗会员 Token，按实际用量计费。 |
| `xzh kb write again <doc_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI重新写稿。AI重新写稿会消耗会员 Token，按实际用量计费。 |

### 7. 多平台发布（20 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh publish check <文档编号>` | `--sites` | 品牌 · 查询 | 查看目标平台的风险原句和外链状态 |
| `xzh publish list` | — | 品牌 · 查询 | 查看发布记录 |
| `xzh publish badge` | — | 品牌 · 查询 | 查看待处理数 |
| `xzh publish sources` | — | 品牌 · 查询 | 查看发布平台 |
| `xzh publish docs` | `--item-id` | 品牌 · 查询 | 查询可发布文档 |
| `xzh publish show <doc_id>` | — | 品牌 · 查询 | 查看文章发布详情 |
| `xzh publish citations <doc_id>` | `--task-id` | 品牌 · 查询 | 查看文章引用 |
| `xzh publish search-results <doc_id>` | `--task-id` | 品牌 · 查询 | 查看文章搜索结果 |
| `xzh publish create <doc_id>` | `--file` `--request-id` `--sites` `--revision` `--item-id` | 品牌 · 写入 | 创建发布批次 |
| `xzh publish add-link <doc_id>` | `--file` `--request-id` `--url` | 品牌 · 写入 | 登记已发布链接 |
| `xzh publish edit-link <task_id>` | `--file` `--url` `--action` `--expected-at` `--doc-id` | 品牌 · 写入 | 更正或补充链接 |
| `xzh publish mark-rejected <task_id>` | `--file` `--reason` `--expected-at` `--doc-id` | 品牌 · 写入 | 标记审核退回 |
| `xzh publish remove-task <task_id>` | `--expected-at` `--remove-own-source` `--doc-id` | 品牌 · 写入 | 移除单条发布记录 |
| `xzh publish restore-task <task_id>` | `--file` `--removed-at` | 品牌 · 写入 | 撤销单条移除 |
| `xzh publish clean <doc_id>` | `--file` `--status` `--dry-run` | 品牌 · 写入 | 清理未成功发布记录 |
| `xzh publish remove-article <doc_id>` | `--version` `--remove-own-source` | 品牌 · 写入 | 移除整篇发布记录 |
| `xzh publish stop <task_id>` | `--file` `--round` `--doc-id` | 品牌 · 写入 | 停止发布 |
| `xzh publish retry <task_id>` | `--file` `--refresh` `--omit-images` `--expected-at` | 品牌 · 写入 | 重试发布 |
| `xzh publish account-queued` | `--site` | 品牌 · 查询 | 查看账号排队数量 |
| `xzh publish account-disconnect` | `--file` `--site` | 品牌 · 写入 | 断开发布账号 |

**清理前先看范围。** `xzh publish clean <doc_id> --dry-run --json` 默认只预览缺少公开链接的失败记录（`failed`）和审核退回记录（`rejected`）。核对涉及的平台（`sites`）、预计移除条数（`removed`）和保留条数（`kept`），确认后再去掉 `--dry-run`。记录有变化时重新预览。

用 `--status` 指定状态会替换默认范围。多个状态用逗号分隔。`pending` 覆盖所有待处理记录，包括审核退回。`queued` 表示排队中。

`publish clean` 会保留已有公开链接、正在发布和已标记发布成功的记录。网页的「清理全部缺链接记录」范围更大，缺少链接的记录即使正在发布或已标记成功，也会被清理。

### 8. 网页监测（16 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh monitor overview` | `--end` `--intent` `--curve` | 品牌 · 查询 | 查看监测概览 |
| `xzh monitor answers` | `--offset` `--limit` `--review-only` | 品牌 · 查询 | 分页读取监测原话 |
| `xzh monitor source-platforms` | `--scope` `--comparable` | 品牌 · 查询 | 查看信源平台分布 |
| `xzh monitor state` | — | 品牌 · 查询 | 查看监测状态 |
| `xzh monitor account-bind` | `--file` | 品牌 · 写入 | 绑定监测账号 |
| `xzh monitor run` | `--file` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 发起网页监测并由AI判定。发起网页监测并由AI判定会消耗会员 Token，按实际用量计费。 |
| `xzh monitor pause <round_id>` | — | 品牌 · 写入 | 暂停监测 |
| `xzh monitor resume <round_id>` | — | 品牌 · 写入 | 恢复监测 |
| `xzh monitor jobs <round_id>` | — | 品牌 · 查询 | 查看轮次任务 |
| `xzh monitor job-answer <job_id>` | — | 品牌 · 查询 | 查看任务回答 |
| `xzh monitor answer show <answer_id>` | — | 品牌 · 查询 | 查看回答详情 |
| `xzh monitor answer archive <answer_id>` | **`--output`** | 品牌 · 查询 | 下载回答存档 |
| `xzh monitor answer image-ticket <answer_id>` | — | 品牌 · 查询 | 获取回答图片凭据 |
| `xzh monitor image-usage` | — | 品牌 · 查询 | 查看图片用量 |
| `xzh monitor schedule` | `--file` | 品牌 · 写入 | 设置监测计划 |
| `xzh monitor answer rejudge <answer_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI重新判定回答。AI重新判定回答会消耗会员 Token，按实际用量计费。 |

### 9. 问题集（9 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh question list` | `--include-draft` | 品牌 · 查询 | 查看已确认问题集 |
| `xzh question draft-save` | `--file` | 品牌 · 写入 | 保存问题草稿 |
| `xzh question confirm` | `--file` `--request-id` | 品牌 · 写入 | 确认问题集 |
| `xzh question change` | `--file` `--request-id` | 品牌 · 写入 | 调整问题 |
| `xzh question history` | `--before` | 品牌 · 查询 | 查看问题历史 |
| `xzh question classify` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI分类问题。AI分类问题会消耗会员 Token，按实际用量计费。 |
| `xzh question generate-status` | `--kind` | 品牌 · 查询 | 查看问题生成进度 |
| `xzh question generate` | `--file` `--request-id` `--kind` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | AI联网生成问题。AI联网生成问题会消耗会员 Token，按实际用量计费。 |
| `xzh question generate-apply <job_id>` | — | 品牌 · 写入 | 应用问题草稿 |

### 10. 诊断（11 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh diagnosis list` | — | 品牌 · 查询 | 查看三项诊断 |
| `xzh diagnosis show <site\|search\|answer>` | — | 品牌 · 查询 | 查看单项诊断 |
| `xzh diagnosis progress` | — | 品牌 · 查询 | 查看诊断进度 |
| `xzh diagnosis estimate` | `--kind` `--mode` `--scope` `--checks` `--question-ids` `--providers` `--run-id` | 品牌 · 查询 | 预估诊断用量 |
| `xzh diagnosis answer-estimate` | — | 品牌 · 查询 | 预估接口回答用量 |
| `xzh diagnosis run` | `--file` `--request-id` `--kind` `--mode` `--scope` `--checks` `--question-ids` `--providers` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 发起AI诊断。发起AI诊断会消耗会员 Token，按实际用量计费。 |
| `xzh diagnosis resume <run_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 续跑官网诊断。续跑官网诊断会消耗会员 Token，按实际用量计费。 |
| `xzh diagnosis run-detail <run_id>` | — | 品牌 · 查询 | 查看诊断任务 |
| `xzh diagnosis run-answers <run_id>` | `--question-id` `--ids` | 品牌 · 查询 | 查看诊断回答 |
| `xzh diagnosis misjudge <run_id>` | `--file` `--request-id` | 品牌 · 写入 | 标记误判 |
| `xzh diagnosis correct <run_id>` | `--file` `--request-id` | 品牌 · 写入 | 提交诊断更正 |

### 11. 优化事项（7 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh optimization list` | — | 品牌 · 查询 | 查看优化事项 |
| `xzh optimization show <item_id>` | — | 品牌 · 查询 | 查看优化事项详情 |
| `xzh optimization create` | `--file` `--request-id` `--title` | 品牌 · 写入 | 新增优化事项 |
| `xzh optimization action <item_id>` | `--file` `--action` | 品牌 · 写入 | 更新优化状态 |
| `xzh optimization links <item_id>` | `--file` | 品牌 · 写入 | 更新关联链接 |
| `xzh optimization offsite <item_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 发起站外分析。发起站外分析会消耗会员 Token，按实际用量计费。 |
| `xzh optimization recheck <item_id>` | `--file` `--request-id` `--confirm-token-cost` `--estimate` | 品牌 · 收费写入 | 发起官网复检。发起官网复检会消耗会员 Token，按实际用量计费。 |

### 12. 报告与分享（10 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh report list` | `--offset` `--limit` `--kind` | 品牌 · 查询 | 查看历史报告 |
| `xzh report show <报告编号>` | — | 品牌 · 查询 | 读取报告详情 |
| `xzh report answer <report_id> <answer_id>` | — | 品牌 · 查询 | 查看报告原话 |
| `xzh report create` | `--file` `--request-id` `--kind` `--report-day` | 品牌 · 写入 | 生成报告 |
| `xzh report revise <report_id>` | `--file` `--request-id` | 品牌 · 写入 | 修订报告 |
| `xzh report finish-archives <report_id>` | — | 品牌 · 写入 | 完成归档 |
| `xzh report export <report_id>` | **`--output`** | 品牌 · 查询 | 导出报告 |
| `xzh report share status <report_id>` | — | 品牌 · 查询 | 查看分享状态 |
| `xzh report share set <report_id>` | `--file` `--days` `--password` `--show-source` | 品牌 · 写入 | 设置报告分享 |
| `xzh report share stop <report_id>` | — | 品牌 · 写入 | 停止报告分享 |

### 13. 会员与用量（3 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh billing status` | — | 查询 | 查看会员状态和Token余额 |
| `xzh billing plans` | — | 查询 | 查看会员方案 |
| `xzh billing usage` | `--period` | 查询 | 查看Token用量 |

### 14. 团队（2 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh team list` | — | 查询 | 查看团队成员 |
| `xzh team audit` | `--page` `--member` `--brand` | 查询 | 查看团队操作记录 |

### 15. 邀请（1 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh invite status` | — | 查询 | 查看邀请记录 |

### 16. 竞品（2 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh competitor find` | `--file` `--request-id` `--name` | 写入 | 免费查找竞品 |
| `xzh competitor poll <job_id>` | — | 查询 | 查看竞品检索进度 |

### 17. 助手（5 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh helper download` | **`--output`** | 查询 | 下载助手安装包 |
| `xzh helper status` | — | 品牌 · 查询 | 查看助手状态 |
| `xzh helper revoke <collector_id>` | — | 品牌 · 写入 | 撤销助手配对 |
| `xzh helper trial` | `--file` | 品牌 · 写入 | 发起助手试跑 |
| `xzh helper trial-answer <job_id>` | — | 品牌 · 查询 | 查看试跑回答 |

### 18. 工单（9 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh support list` | `--offset` `--state` | 查询 | 查看工单列表 |
| `xzh support show <report_id>` | — | 查询 | 查看工单详情 |
| `xzh support number <number>` | — | 查询 | 按编号查看工单 |
| `xzh support create` | `--file` `--request-id` | 写入 | 新建工单 |
| `xzh support report` | `--file` `--request-id` | 写入 | 上报异常 |
| `xzh support reply <report_id>` | `--file` `--request-id` | 写入 | 补充工单 |
| `xzh support read <report_id>` | `--file` | 写入 | 标记工单已读 |
| `xzh support attach <report_id>` | **`--file`** | 写入 | 上传工单截图 |
| `xzh support attachment <report_id> <attachment_id>` | **`--output`** | 查询 | 下载工单截图 |

### 19. 免费试测（2 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh trial status` | — | 品牌 · 查询 | 查看免费试测 |
| `xzh trial start` | `--file` `--request-id` | 品牌 · 写入 | 领取并开始免费试测 |

### 20. 分析（3 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh analysis diagnosis` | `--scope` `--report-day` | 品牌 · 查询 | 查看回答诊断 |
| `xzh analysis decision` | `--file` | 品牌 · 写入 | 提交诊断意见 |
| `xzh analysis job <job_id>` | — | 品牌 · 查询 | 查看分析任务 |

### 21. 人工复核（4 条）

| 命令与位置参数 | 选项 | 范围与操作 | 用途与费用 |
|---|---|---|---|
| `xzh review list` | `--scope` | 品牌 · 查询 | 查看复核清单 |
| `xzh review submit <answer_id>` | `--file` | 品牌 · 写入 | 提交单条复核 |
| `xzh review batch` | `--file` | 品牌 · 写入 | 批量提交复核 |
| `xzh review rule <answer_id>` | `--file` | 品牌 · 写入 | 保存复核规则 |

## 三、选项速查

| 选项 | 用法 |
|---|---|
| `--action` | 操作类型 |
| `--before` | 历史版本上界 |
| `--brand` | 品牌编号或团队审计筛选 |
| `--category` | 品类 |
| `--check` | 开关：仅检查新版本，不修改本机安装 |
| `--checks` | 检查项，逗号分隔 |
| `--comparable` | 仅可比样本 |
| `--confirm-token-cost` | 取得本轮用户明确确认后执行单次收费任务 |
| `--cover` | 封面本地图片文件或公开 HTTP(S) 图片网址 |
| `--curve` | 是否返回曲线，true或false |
| `--days` | 报告分享天数，0、7或30 |
| `--device` | 设备名称，最多 80 字 |
| `--doc-id` | 发布文档编号 |
| `--dry-run` | 仅预览清理范围 |
| `--end` | 截止日期 |
| `--estimate` | 只读查询余额和预估，不执行任务 |
| `--expected-at` | 发布记录更新时间 |
| `--expected-revision` | 当前版本 |
| `--file` | 输入 JSON、Markdown 或上传文件路径 |
| `--folder` | 目标文件夹 UUID（新建时也可从 YAML 头 folder_id 读取） |
| `--history` | 最近最多 12 条审稿对话的 JSON 文件（每条含 role 与 content） |
| `--ids` | 回答编号，逗号分隔 |
| `--image-root` | 显式允许额外读取的本地图片目录 |
| `--images-dir` | 指定图片输出目录（需与 --with-images 同用） |
| `--include-draft` | 包含问题草稿 |
| `--include-pending` | 开关：导出资料包时同时包含待核对草稿 |
| `--industry` | 行业 |
| `--inline` | 内联读取 |
| `--intent` | 问题分类 |
| `--item-id` | 优化事项编号 |
| `--kind` | 诊断、问题、报告类型或图片用途 |
| `--label` | 图库说明，最多 80 字 |
| `--limit` | 单页条数，1 至 100 的整数 |
| `--member` | 成员编号 |
| `--mode` | 诊断模式 |
| `--move` | 移动文件夹 |
| `--name` | 名称 |
| `--note` | 修改原因说明，最多 200 字 |
| `--offset` | 分页偏移量，非负整数 |
| `--omit-images` | 重试时忽略图片 |
| `--output` | 本地输出文件或目录路径 |
| `--page` | 页码 |
| `--parent-id` | 父文件夹编号 |
| `--password` | 报告分享四位密码 |
| `--period` | 本期current或上期previous |
| `--platform` | 信源平台名称 |
| `--prompt` | 本轮审稿或改写要求，最多 500 字 |
| `--providers` | AI平台，逗号分隔 |
| `--q` | 搜索词 |
| `--question-id` | 问题编号 |
| `--question-ids` | 问题编号，逗号分隔 |
| `--reason` | 退回原因 |
| `--refresh` | 重试时刷新原稿 |
| `--remove-own-source` | 同时移除我方信源 |
| `--removed-at` | 单条移除回执时间 |
| `--report-day` | 报告日期 |
| `--request-id` | 幂等提交 UUID |
| `--review-only` | 仅待复核 |
| `--revision` | 正整数文档版本号（缺省时先读取当前文档版本） |
| `--round` | 任务轮次 |
| `--run-id` | 诊断编号 |
| `--save-as` | 在原文件夹另存的新稿标题 |
| `--scope` | 分析或诊断范围 |
| `--show-source` | 报告显示来源，true或false |
| `--site` | 平台域名 |
| `--sites` | 逗号分隔的目标平台域名或平台代号 |
| `--stance` | 写作尺度：full（宽松）、restrained（标准）或 strict（严格） |
| `--state` | 工单状态 |
| `--status` | 品牌状态或清理状态列表 |
| `--task-id` | 发布任务编号 |
| `--title` | 文章标题 |
| `--topic` | 选题 |
| `--url` | 公开可访问的文章网址 |
| `--version` | 发布记录版本 |
| `--version-id` | 文档版本编号 |
| `--with-geo` | 开关：导出资料包时附加近期网页监测指标与诊断摘要 |
| `--with-images` | 开关：拉取稿件时同时下载正文插图和封面 |
| `--zip` | 开关：导出资料包时生成或保留压缩包 |

## 四、结构化输出与退出码规范

启用 `--json` 时，所有命令统一向 `stdout` 输出 JSON，供脚本和外部 AI Agent 精确分支：

- **成功回执**：包含 `data`（业务载荷）与 `meta`（含 `request_id`、`server_time`、版本信息及可选 `update_available`）。
- **失败回执**：包含 `error`（含 `code`、`message`，以及视场景返回的 `retry_after`、`expected_revision`、`current_revision`、`next_action`）与可选 `meta`。

| 退出码 | 含义 | 推荐程序/Agent 处置方式 |
|---|---|---|
| `0` | 成功 | 读取 `data`，核对对象编号、版本号或 `web_url` |
| `1` | 其他错误或网络异常 | 检查 `error.code`；写操作网络中断时先读回对象最新状态，确认是否已落库再决定重试 |
| `2` | 参数、输入文件错误或待确认 Token 费用 | 收到 `TOKEN_COST_CONFIRMATION_REQUIRED` 时停止并请用户确认费用。 检查必填项、文件头 YAML 或参数格式；不确定时调用 `xzh schema --json` |
| `3` | 未登录或授权失效 | 提示用户执行 `xzh auth login --json` 重新完成本机浏览器授权 |
| `4` | 权限不足或只读状态 | 停止写入并说明所需权限，保留用户本地改稿 |
| `5` | 版本冲突（409）或重复提交编号冲突 | 版本冲突时按「保留本地改稿 → `kb pull` 拉取最新版到另一文件 → 三方合并 → 新版头重推」处理 |
| `6` | 触发限频（429） | 将 `error.retry_after` 的字符串值转成秒数（如 `"30"` 表示 30 秒），等待后再重试，保留原提交内容与 `--request-id`。收费任务重试前须重新确认 |
| `7` | 客户端低于最低兼容版本（426） | 经用户同意后执行 `xzh upgrade --json` 完成升级，再继续原任务 |
