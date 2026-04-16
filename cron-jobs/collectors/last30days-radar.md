# last30days 话题雷达 — 信号采集

- **Cron**: `30 0 * * *` (UTC)
- **数据源**: Reddit/X/HN/YouTube/Polymarket — 5 个定制话题
- **依赖**: `last30days` skill
- **Delivery**: 静默（写信号库）

## 话题列表

1. AI agents frameworks
2. LLM inference optimization
3. MCP protocol AI tools
4. AI code generation editors
5. serverless GPU cloud

## Prompt

```
执行 last30days 话题雷达信号采集：

Step 1: 对每个话题运行 last30days 脚本获取原始数据（--days=1 --emit=compact）

Step 2: 对标记 WEBSEARCH REQUIRED 的话题，用 web_search 补充搜索。

Step 3: 将有价值的信号写入信号数据库（飞书 Bitable），字段包括：
- 日期：今天
- 来源：根据实际来源标记（Hacker News/X/Twitter/其他）
- 信号标题、URL、方向标签、重要性、阶段、摘要/洞察

去重规则：写入前先读取最近记录，按标题/URL/语义去重。多源交叉验证标注"🔄 多源交叉验证"。

完成后输出：新增 X 条，去重跳过 Y 条。
```
