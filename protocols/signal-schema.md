# 信号数据库 Schema

## 字段定义

| 字段名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| 日期 | DateTime | ✅ | 信号发现日期 |
| 来源 | SingleSelect | ✅ | 数据源名称 |
| 信号标题 | Text | ✅ | 信号简述 |
| URL | URL | ✅ | 原始链接 |
| 方向标签 | MultiSelect | ✅ | 信号分类（可多选） |
| 重要性 | SingleSelect | ✅ | ⭐ 一般 / ⭐⭐ 值得关注 / ⭐⭐⭐ 重要信号 |
| 阶段 | SingleSelect | | Emerging / Accelerating / Maturing / Commercializing |
| 摘要/洞察 | Text | ✅ | 分析和洞察，包含多源交叉验证标注 |
| Stars/Score | Number | | GitHub stars 或其他评分指标 |

## 来源选项

- GitHub Trending
- HuggingFace
- Hacker News
- AWS What's New
- 36Kr
- arXiv
- X/Twitter
- Product Hunt
- 微信公众号
- 其他

## 方向标签选项

- AI/LLM
- AI Agent
- 开源工具
- 云服务/AWS
- Rust
- 前端/工程
- 安全
- 具身智能
- 数据/向量
- 商业/产品

## 重要性标准

| 级别 | 标准 | 示例 |
|------|------|------|
| ⭐ 一般 | 常规更新、小版本迭代 | 某框架 patch 更新 |
| ⭐⭐ 值得关注 | 有实际影响的发布 | 新开源项目获 1k+ star |
| ⭐⭐⭐ 重要信号 | 范式转变、重大发布 | GPT-5 发布、新 AI 框架颠覆现有方案 |

## 阶段定义

| 阶段 | 信号特征 | 升级条件 |
|------|---------|---------|
| Emerging | 少数人讨论，1-2 个来源 | 连续 2 周出现 → Accelerating |
| Accelerating | 快速发展，多源验证 | 最佳实践形成 → Maturing |
| Maturing | 趋于稳定，教程/文档丰富 | 商业产品出现 → Commercializing |
| Commercializing | 付费产品/服务涌现 | - |
