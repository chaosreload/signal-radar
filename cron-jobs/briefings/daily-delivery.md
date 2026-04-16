# 每日简报发送

- **Cron**: `30 8 * * *` (Asia/Shanghai)
- **输入**: `reports/daily/YYYY-MM-DD-briefing.md` + `reports/daily/YYYY-MM-DD-opportunities.md`
- **Delivery**: announce → #openclaw-research
- **额外通知**:
  - ⭐⭐⭐ 信号 → #openclaw-1
  - AWS 重要发布 → #openclaw-solutions
  - 文章选题 → #openclaw-solutions

## 输出格式

```
🔭 Scout 每日简报 — YYYY-MM-DD

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📰 综合简报
[综合简报内容]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━

💡 AI/开源机会
[机会简报内容]
```

## 注意事项

- 控制总长度在合理范围
- 信号较多时只列 ⭐⭐ 和 ⭐⭐⭐
- 如果某份简报未生成，说明原因并跳过
