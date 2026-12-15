# 发布、监测与运营

以下示例省略通用的 `--json`。先核对组织，有多个品牌时明确传入 `--brand`。编号均来自授权账号的实际回执。结构化写入使用 `-f 文件.json`，只提交一个完整对象。上传命令直接读取原文件，下载用 `-o` 指定新的文件名。

## 先核对费用

对清单标注 `paid_token: true` 的每条命令先追加 `--estimate`，向用户展示收费说明、余额、预估。没有预估时说明按实际用量结算。读取失败不等于零。严禁 Agent 自行添加 `--confirm-token-cost`。只有用户在本轮明确同意具体任务后，才将预览开关替换为确认开关，执行一次。禁止把确认开关写成默认参数。

## 发布与队列

1. 用 `xzh publish list` 和 `xzh publish show <文档编号>` 核对平台与进度。用 `xzh publish check <文档编号> --sites zhihu.com` 检查稿件。预检消耗 0 Token。
2. 明确授权后用 `xzh publish create <文档编号> --sites zhihu.com` 入队。需要平台选项时用 `-f batch.json` 提交 sites、expected_revision 和 overrides。在线 Chrome 助手负责执行。分清排队、已填稿、已送审和公开。公众号只保存草稿，发表由本人完成。
3. 已有公开文章用 `publish add-link <文档编号> --url <公开网址>`，批量用含 urls 数组的文件。用 `publish citations` 与 `publish search-results` 分别核对引用与搜索记录。
4. `publish stop <任务编号>` 自动读取可停止轮次。`publish retry <任务编号>` 可按需带 `--refresh` 或 `--omit-images`。先核实平台回执，避免重复发布。
5. `publish clean <文档编号> --dry-run` 只预览失败与审核退回。向用户展示将移除和保留的记录，确认后去掉预览参数。明确要求才用 `--status pending,queued`，pending 含全部待处理记录。清理保留已发布、进行中、我方信源、优化事项和原稿。整篇移除是独立操作。
6. `publish remove-task <任务编号>` 自动核对更新时间。若知道文档编号可带 `--doc-id`。联动移除信源须单独确认。遇版本冲突重新展示差异，不自动重试。

## 问题集、监测和复核

- `question list --include-draft` 查看草稿和已确认版本。用 `question draft-save -f draft.json` 保存 expected_revision 与 questions。确认问题集由用户决定。自动分类和生成问题都收费。
- `helper status` 与 `monitor state` 查看助手和任务。正式监测由用户决定，`monitor run -f round.json --estimate` 仅预览采集后的判定费用。授权后可用 `monitor pause` 或 `monitor resume` 操作指定轮次。
- `monitor answers --review-only` 筛选复核样本，`review list` 核对明细。人工复核与收费的 `monitor answer rejudge` 要区分。

## 诊断、优化和报告

- `diagnosis run --kind site --estimate` 查看官网诊断的用量。search 对应 AI 搜索，answer 对应接口回答。续跑另行预览确认。用 `diagnosis progress` 核对进度。
- `optimization list` 取事项，`optimization show <事项编号>` 核对证据。手工事项完成可用 `optimization action <事项编号> --action done`。站外分析与官网复检收费。
- `report create` 只生成报告，不自动调用收费 AI 生成优化事项。
- `report list --kind diagnosis` 查看诊断报告。用 `report export <报告编号> -o 报告.zip` 导出。分享前确认范围和有效期，`report share set <报告编号> --days 7` 开启七天分享，`report share stop <报告编号>` 停止。保护链接和口令。

## 计费与工单

`billing status` 查看余额，`billing usage --period previous` 查询上期用量。下单、付款、退款由本人在网页处理。用 `support list` 查重，获用户授权后用 `support create -f ticket.json` 创建工单，文件含 workspace_id、body 和 request_id。用 `support number <编号>` 核对，截图先脱敏再用 `support attach <工单编号> -f 截图.png` 上传。
