# AI Builders Digest — 信号采集

- **Cron**: `30 8 * * *` (Asia/Shanghai)
- **数据源**: X/Twitter — 25 个 AI builder + 5 个播客
- **依赖**: `follow-builders` skill
- **Delivery**: 静默（写信号库 + 飞书 doc）

## Prompt

```
执行 AI Builders Digest 信号采集：

Step 1: 运行 follow-builders skill 的 prepare-digest.js 获取 AI builder 动态

Step 2: 从输出中筛选高价值信号（新工具发布、重要观点、技术突破），将每条有价值的信号写入信号数据库（飞书 Bitable），字段包括：
- 日期：今天
- 来源：X/Twitter
- 信号标题：简洁描述
- URL：原始链接
- 方向标签：对应分类
- 重要性：⭐/⭐⭐/⭐⭐⭐
- 阶段：Emerging/Accelerating/Maturing/Commercializing
- 摘要/洞察：包含 builder 名称和核心观点

去重规则：写入前先读取最近记录，按标题/URL/语义去重。多源交叉验证标注"🔄 多源交叉验证"。

Step 3: 同时追加到飞书 doc（最新在最上方）。

完成后输出：新增 X 条，去重跳过 Y 条。
```
