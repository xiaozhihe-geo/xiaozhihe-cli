# 品牌资料与我方信源

先用 `xzh brand list --json` 找到本组织内可见的品牌。多品牌且名称含糊时列名请用户决定。明确品牌后，以下命令可显式添加 `--brand <品牌编号>`。

## 核对品牌资料

`xzh brand profile --brand <品牌编号> --json` 返回当前品牌资料和已确认事实。以 `confirmed_facts` 为引用依据，核对名称、官网、事实的具体表述及已有依据。对没有记录的事实保留“待补充”，将存疑的说法交给用户核实。用户核对后才可用 `brand facts push -f facts.json` 保存。将本次读取的 `facts_revision` 填入 `expected_revision`，同时提交完整的 payload 和本次 request_id。不能代为确认新事实。

用 `brand material upload -f 资料.pdf` 提取文字，`brand facts organize -f organize.json --estimate` 先查费用，按总入口要求单次确认。用 `brand facts organize-status` 查看候选结果。接单回执不明时按原请求号核对和重试。若最近的成功结果尚未采用，先让用户核对并确认替换，再在输入文件中填写 `replace_result_id`。其值取成功的 `job.id`，最近任务失败时取 `previous_result.id`。批量登记用 `source add-articles -f links.json`，文件含 urls 数组。

写品牌介绍时可同时读取品牌资料和写作指南。先确定哪些句子有事实依据，再按用户指示改稿。品牌知识库文章的修改不能代替品牌事实确认。

## 查询或登记公开文章

1. 运行 `xzh source list --brand <品牌编号> --json` 查看已登记的官网、账号和公开文章。核对返回的标题、平台与网址，避免重复登记。更新官网和账号时用 `source save -f sources.json`，将 `sources_revision` 填入 `expected_revision`，在 payload 中保留完整的 url 和 accounts。版本冲突时先重新核对，禁止用新版本号强行覆盖。
2. 用户已指明要登记时，确认拿到的是读者可以打开的公开文章链接；草稿编辑页、预览、后台地址和本地文件需要换成公开链接。登记操作不会代用户发稿。
3. 执行 `xzh source add-article --brand <品牌编号> --url "<公开文章网址>" --title "文章标题" --json`。平台可由网址识别；需要显式传 `--platform` 时用实际平台名。
4. 按 `added`、`skipped`、`rejected` 逐项核对。交付实际文章链接与登记结果；重复时告知已存在，拒绝时说明要补哪个有效网址。已登记数量取实际回执 `total`。

新增知识库稿件用返回的 `web_url` 和 `revision` 给出网页与最新版本。信源登记使用返回的公开文章 `url`；若回执提供网页或版本也一并附上。信源登记没有稿件修订号时不要自造版本。登记、公开发表、AI 实际引用分别以各自的证据为准。

## 导出品牌资料包

用户要求离线留档或交给其他 AI 工具时，执行 `xzh export -o ./brand-pack --json`。多品牌时用 `--brand <品牌编号>` 指定本次品牌。所有者、管理员和获分配该品牌的运营成员可导出，归档后也可留档。

只导出部分内容时传 `--sections`，按需用逗号连接 facts（品牌资料）、guide（AI 写作指南）、kb（知识库）、sources（我方信源）、geo（监测与诊断摘要）。例如 `xzh export --sections guide,kb -o ./writing --json` 只取指南和知识库。仅在选了 kb 时可加 `--include-pending`。`--with-geo` 会额外加入摘要。导出前用 `export preview` 核对数量，旧程序不支持选择范围时去网页选择，不能扩大授权范围。

默认把已确认事实、当前 AI 写作指南及平台默认写作规范、已生效文档和我方信源写到目标目录，先看根目录的 README.md。需要最近的网页监测、诊断缺口与待办时加 `--with-geo`，需要待核对稿件时加 `--include-pending`。导出不消耗 Token。

使用新的路径或空目录。加 `--zip` 会在目录中同时保留原包；用 `--zip -o ./资料包.zip` 可只保存压缩包。回执的 `data.files` 列出相对路径和 UTF-8 字节数，`data.bytes` 是解压后的文件字节合计。知识库内的 HTML 保留完整源码，打开前请确认来源可信。文件用于离线阅读；回写已有文档先用 `kb pull` 获取可提交的当前版本。

先取 `brand guidelines` 的事实颗粒度和意图定义，自行整理事实、问题与竞品候选，附依据。用户核对后的正式事实才用 brand facts push，问题只存 question draft-save 草稿。competitor find 可能调用服务端模型，不能宣称零模型调用。自行整理的竞品经用户核对后按 brand update 流程保存。
