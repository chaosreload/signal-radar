# Scout: arXiv AI 论文扫描

- **Cron**: `0 10 * * *` (Asia/Shanghai)
- **数据源**: arXiv
- **URL**: https://arxiv.org/list/cs.AI/recent 和 https://arxiv.org/list/cs.LG/recent
- **Delivery**: 静默（只写信号库，不发消息）

## Prompt

```
【定时扫描 - arXiv】请扫描 arXiv（https://arxiv.org/list/cs.AI/recent 和 https://arxiv.org/list/cs.LG/recent），筛选高价值信号（Agent、LLM、Reasoning、多模态相关优先），将每条有价值的信号写入信号数据库（飞书 Bitable），字段包括：日期、来源='arXiv'、信号标题、URL、方向标签、重要性、阶段、摘要/洞察。

**去重规则（重要！）**：写入前先用 feishu_bitable_list_records 读取最近的记录，按以下规则去重：
1. 标题精确匹配 → 跳过
2. 语义相似（同一项目/事件的不同报道）→ 跳过
3. URL 相同 → 跳过
4. 如果某信号与已有记录来自不同数据源但描述同一事物 → 在摘要中标注"🔄 多源交叉验证"
完成后输出：新增 X 条，去重跳过 Y 条。
```

## 配置参数

| 参数 | 值 |
|------|---|
| app_token | (信号数据库 Bitable token) |
| table_id | (信号数据库 table ID) |
| agent | research |
| session | isolated |
