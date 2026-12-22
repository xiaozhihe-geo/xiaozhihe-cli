# 典型协同工作流示例

以下三个场景均使用虚构品牌 **「清风茶具」** 的占位编号（`00000000-0000-4000-8000-000000000010`）演示真实 `xzh 0.7.4` 命令组合。账号下仅有一个可见品牌时，可省略 `--brand` 参数。

---

## 场景一：监测复盘与诊断缺口定位（纯只读）

适合在周会复盘或策划新一轮内容选题前，让 AI Agent 快速汇总品牌当前可见率、三项诊断与优化事项。

```sh
# 1. 核验连接与目标品牌
xzh auth status --json
xzh brand list --json

# 2. 并发执行互不依赖的只读查询
xzh monitor overview --brand 00000000-0000-4000-8000-000000000010 --json
xzh question list --brand 00000000-0000-4000-8000-000000000010 --json
xzh diagnosis list --brand 00000000-0000-4000-8000-000000000010 --json
xzh optimization list --brand 00000000-0000-4000-8000-000000000010 --json

# 3. 按需展开回答原话与单项诊断详情
xzh monitor answers --brand 00000000-0000-4000-8000-000000000010 --offset 0 --limit 30 --json
xzh diagnosis show answer --brand 00000000-0000-4000-8000-000000000010 --json
```

**交付要点**：解读数据时保留原样本周期、平台名称（豆包、DeepSeek、千问、元宝）与分母范围；如某项诊断尚未生成记录，如实说明暂缺结果，不推断为 `0`。

---

## 场景二：安全改稿、插图维护、409 合并与发布预检

适合基于已确认品牌事实改写知识库文章，并在发表前检查目标平台的合规与外链风险。

```sh
# 1. 先核对品牌已确认事实与写作指南
xzh brand guidelines --brand 00000000-0000-4000-8000-000000000010 --json
xzh kb guide get --brand 00000000-0000-4000-8000-000000000010 -o guide.json --json

# 2. 定位并拉取目标稿件（同时保留一份未改动底稿）
xzh kb search "公道杯" --brand 00000000-0000-4000-8000-000000000010 --json
xzh kb pull 00000000-0000-4000-8000-000000000021 \
  --brand 00000000-0000-4000-8000-000000000010 \
  -o base.md --with-images --json
cp base.md work.md

# 3. 编辑 work.md（不改动 YAML 中的 workspace_id / doc_id / revision / kind），检查规范后再提交
xzh kb lint -f work.md --brand 00000000-0000-4000-8000-000000000010 --stance restrained --json

# 核对检查结果和改动范围，取得本次改稿授权后再保存
xzh kb push work.md --stance restrained --note "补充公道杯容量匹配说明" --json
```

### 如果推送时遇到 409 版本冲突（退出码 `5`）

说明网页端或其他设备在此期间保存了新版本。**严禁手动改大 `revision` 强行覆盖**，应执行三步合并：

```sh
# 1. 用新文件名拉取网页最新版，保留 base.md 和 work.md
xzh kb pull 00000000-0000-4000-8000-000000000021 \
  --brand 00000000-0000-4000-8000-000000000010 \
  -o latest.md --json

# 2. 对比 base.md / work.md / latest.md，将本轮改动合并到 latest.md 的副本 merged.md
#    （如同段存在实质分歧，先向用户展示两边原句确认取舍）

# 3. 使用最新文件头推送合并稿
xzh kb push merged.md --note "合并网页端修订并补充容量说明" --json
```

### 审稿、改写与发布前风险预检

```sh
# 用户明确要求云端审稿时，先查预估与余额，不执行审稿
xzh kb audit 00000000-0000-4000-8000-000000000021 \
  --brand 00000000-0000-4000-8000-000000000010 \
  --stance strict \
  --prompt "请检查正文是否存在营销夸张表述或缺少核对依据的句子" --estimate --json
# 向用户说明费用。仅在本次获明确同意后，将 --estimate 换成 --confirm-token-cost 执行一次。

# 推荐：发稿前按目标平台做免费规则预检（不消耗 Token）
xzh publish check 00000000-0000-4000-8000-000000000021 \
  --brand 00000000-0000-4000-8000-000000000010 \
  --sites zhihu.com,csdn.net --json
```

---

## 场景三：公开文章登记我方信源与品牌资料包导出

### 1. 本人在外部平台公开发表文章后，登记为我方信源

```sh
# 先查询已有信源避免重复登记
xzh source list --brand 00000000-0000-4000-8000-000000000010 --json

# 登记读者可公开访问的正式文章链接（草稿或预览地址无效）
xzh source add-article \
  --brand 00000000-0000-4000-8000-000000000010 \
  --url "https://qingfeng.example.com/articles/glass-pitcher-guide" \
  --title "清风茶具耐热玻璃公道杯选购指南" --json
```

### 2. 导出品牌资料包用于离线归档或跨工具查阅（不消耗 Token）

```sh
# 导出为本地目录（含已确认事实、写作指南、生效文档、我方信源与近期监测诊断摘要）
xzh export \
  --brand 00000000-0000-4000-8000-000000000010 \
  -o ./qingfeng-brand-pack --with-geo --json

# 如需单文件 ZIP 留档
xzh export \
  --brand 00000000-0000-4000-8000-000000000010 \
  -o ./qingfeng-brand-pack.zip --with-geo --zip --json
```
