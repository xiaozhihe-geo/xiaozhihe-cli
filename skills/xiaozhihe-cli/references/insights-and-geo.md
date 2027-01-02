# GEO 洞察与复盘

确定品牌和用户关心的时间段。下列品牌命令均支持 `--brand <品牌编号> --json`。只查询当前已经产生的记录。

| 问题 | 读取路径与解释 |
|---|---|
| 品类可见率怎样 | `xzh monitor overview --source auto` 查看同源趋势。来源可选 web 或 api。按 `starts` 返回的编号传 `--start-id` 选择起点，同日各轮分别选择。历史按期查询继续用 `--period`，不同时指定来源 |
| 信源和工作进展 | `xzh monitor source-platforms --source api --sample-id <接口轮次编号>` 读取该次回答的引用，网页用 web 和网页采样编号。加 `--answers-only` 只读回答信源。AI 搜索按自己的检测时间统计。`xzh monitor summary` 中，`published` 是当前已发篇数，`search_checked` 和 `cite_checked` 分别是搜索和网页回答核对的篇数。补录或改链从下一轮开始核对，缺样本不当作零命中 |
| AI 具体说了什么 | `xzh monitor answers --offset 0 --limit 30` 分页取原话。保留题目、平台、时间、引用与原句；依据记录区分提及、推荐和首推 |
| 这些问题来自哪里 | `xzh question list` 取已确认问题集及返回版本，用问题原文与回答对应 |
| 哪类诊断有结果 | `xzh diagnosis index` 查看记录和进度。用 `xzh diagnosis list --view search` 取 AI 搜索摘要，官网选 site，接口回答选 answer。三项完整结果用 `xzh diagnosis list`，单项完整结果用 `xzh diagnosis show search` 等。网页回答诊断用 `xzh analysis diagnosis` |
| 某道题搜到了什么 | 用搜索摘要的 search.runId 和题目 id 执行 `xzh diagnosis search-results <轮次编号> --question-id <题目编号> --provider qwen`。平台可选 doubao、deepseek、qwen、yuanbao。历史轮次用 `diagnosis run-detail <轮次编号> --view search`，从返回的完整结果查看当时的证据，不能用新一轮的明细替代。接口回答历史用 `--view answer` |
| 先做哪项优化 | `xzh optimization list` 可按 `--kind site --source manual --status todo` 等条件组合筛选。查看事项时按 is_manual 区分手动与诊断来源 |
| 回顾某次结论 | `xzh report list --offset 0 --limit 30` 定位历史报告，再用 `xzh report show <报告编号>` 取详情，写明报告日期及范围 |

只更正当前搜索摘要。本人核实后用 `diagnosis correct <当前轮次编号> -f correction.json`，从 summaries 取 id 填入 key。仅在多条依据确为同一事实且逐条核过时填 related_keys，填写 reason，人工结论 status 只能为 correct 或 conflict。整组任一依据失效时重新读取。历史轮次只读。

互不依赖的概览、问题集、诊断列表可以在同一轮并发读取。详情依赖上一步找出的真实报告或稿件编号，须串行。分页最多取到本次问题所需范围；`limit` 为 1–100，`offset` 从 0 开始。回执没有用户指定周期时说明已取得的数据覆盖范围。

## 解读指标

- P0 核心指标是品类可见率。看前三率、首推率与竞品对照时，保留原分母与样本范围。
- P1 辅助指标包括我方信源引用率、信源平台分布和情感中正率。前两项用来解释来源，情感中正率用于观察表达风险。
- P2 进阶指标为事实覆盖率、事实正确率，须结合已确认品牌事实。没有可用事实时如实交代。

网页监测区分豆包、DeepSeek、千问和元宝。接口回答诊断、免费试测与正式网页监测使用不同来源；引用记录时保留来源，避免用接口结果补算网页指标。没有记录时写明“本次没有查到”，不要推断为 0 或“从未提及”。事实、原话、判断分别给出，避免拿一个样本推断全部平台。
