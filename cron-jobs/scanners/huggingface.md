# Scout: HuggingFace Trending 扫描

- **Cron**: `0 */6 * * *` (Asia/Shanghai)
- **数据源**: HuggingFace
- **URL**: https://huggingface.co/models?sort=trending
- **Delivery**: 静默（只写信号库，不发消息）

## Prompt

```
【定时扫描 - HuggingFace】请扫描 HuggingFace（https://huggingface.co/models?sort=trending），筛选高价值信号（新模型发布、重要更新），将每条有价值的信号写入信号数据库（飞书 Bitable），字段包括：日期、来源='HuggingFace'、信号标题、URL、方向标签、重要性、阶段、摘要/洞察。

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
