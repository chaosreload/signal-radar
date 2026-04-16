# 每日综合简报

- **Cron**: `0 8 * * *` (Asia/Shanghai)
- **输入**: 信号数据库昨日记录
- **输出**: `reports/daily/YYYY-MM-DD-briefing.md`
- **Delivery**: 静默（文件输出，由发送 job 统一推送）

## 简报格式

```
📰 Scout 每日综合简报 — YYYY-MM-DD

📊 昨日信号概览：共 X 条，⭐⭐⭐ Y 条

🤖 AI/LLM
- [信号1]（⭐⭐⭐）
- [信号2]（⭐⭐）

🦾 AI Agent
- ...

☁️ 云服务/AWS
- ...

[其他分类...]

🔥 趋势洞察
1. [趋势1]：...
2. [趋势2]：...

🌍 形势观察
...
```
