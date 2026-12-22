# 脱敏协同示例

本目录提供基于虚构品牌 **「清风茶具」（示例域名 `qingfeng.example.com`）** 与占位 UUID 构造的 `xzh 0.7.4` 使用示例，供人类用户与外部 AI Agent 快速理解文档格式、命令组合与 JSON 回执结构。

> 所有示例中的品牌名称、编号、链接、指标与正文均为虚构脱敏数据，不对应任何真实客户或真实监测结果。

## 示例清单

| 文件 | 说明 |
|---|---|
| [`kb-document.md`](kb-document.md) | 经 `xzh kb pull` 拉取的带 YAML 文件头 Markdown 示例（含 `revision`、`stance`、`refs`、依据 `[1]`、`【待补充：…】` 占位与 `kbimg:` 图库引用） |
| [`workflows.md`](workflows.md) | 三个典型端到端协同流程：监测与诊断复盘、规范检查、安全改稿与 409 三步合并/发布预检、公开信源登记与离线资料包导出 |
| [`sample-responses.json`](sample-responses.json) | 脱敏后的 `--json` 回执结构示例（含成功回执、`409` 版本冲突、限频退避与版本检查） |
