# 🔭 Signal Radar

**Multi-source AI industry signal collection & analysis workflow for OpenClaw agents.**

> Collect signals from 8+ data sources → Deduplicate → Store in structured database → Generate daily briefings with trend analysis and opportunity insights.

## What It Does

Instead of drowning in fragmented notifications from multiple sources, Signal Radar:

1. **Silently collects** signals from HN, GitHub, HuggingFace, arXiv, AWS, 36Kr, X/Twitter builders, and Reddit
2. **Deduplicates** across all sources (title + URL + semantic matching)
3. **Classifies** by direction (AI/LLM, Agent, Open Source, Cloud, etc.) and importance (⭐→⭐⭐⭐)
4. **Generates two daily briefings** at 08:30:
   - 📰 **Comprehensive Briefing** — categorized signals + trend analysis
   - 💡 **AI/Open Source Opportunities** — project ideas + article topics + recommended learning
5. **Weekly review** every Monday — signal density analysis, cross-validation, phase calibration

## Architecture

```
8 Silent Scanners (cron)          Briefing Pipeline (daily)
┌──────────────────────┐          ┌──────────────────────┐
│ HN        every 3h   │          │ 08:00 Comprehensive  │
│ GitHub    every 6h   │  write   │       Briefing       │
│ HuggingFace  6h     │──────▶   │ 08:10 Opportunity    │
│ AWS       every 8h   │  Signal  │       Analysis       │
│ 36Kr      every 12h  │   DB     │ 08:30 Unified        │
│ arXiv     daily      │          │       Delivery ──▶ 📱│
│ X Builders daily     │          └──────────────────────┘
│ last30days daily     │
└──────────────────────┘
```

## Quick Start

### Prerequisites

- [OpenClaw](https://github.com/openclaw/openclaw) installed and configured
- A structured database for signals (Feishu Bitable, Notion, or similar)
- Messaging channel (Slack, Telegram, etc.)

### Installation

```bash
# Clone the repo
git clone https://github.com/chaosreload/signal-radar.git

# Copy skill to OpenClaw workspace
cp -r signal-radar /path/to/openclaw/workspace/skills/

# Create cron jobs (see cron-jobs/ for all configurations)
openclaw cron add --name "Signal: HN Scan" --agent research \
  --cron "0 */3 * * *" --tz "Asia/Shanghai" \
  --session isolated --no-deliver \
  --message "$(cat cron-jobs/scanners/hacker-news.md)"
```

### Configuration

1. Set up your signal database (see `protocols/signal-schema.md`)
2. Adjust scan frequencies in `cron-jobs/scanners/`
3. Customize classification tags in `protocols/signal-schema.md`
4. Configure delivery targets in `cron-jobs/briefings/daily-delivery.md`

## Signal Classification

| Tag | Coverage |
|-----|----------|
| 🤖 AI/LLM | Model releases, capabilities, benchmarks |
| 🦾 AI Agent | Agent frameworks, tools, applications |
| 🔧 Open Source | New projects, major updates |
| ☁️ Cloud/AWS | Cloud provider features, pricing |
| 🦀 Rust | Rust ecosystem |
| 🖥️ Frontend/Eng | Dev tools, frameworks |
| 🔒 Security | Vulnerabilities, compliance |
| 🤖 Embodied AI | Robotics, physical world AI |
| 📊 Data/Vector | Databases, vector search, RAG |
| 💼 Business | Funding, product launches |

## Deduplication Protocol

Triple-check before writing any signal:
1. **Exact title match** → skip
2. **Same URL** → skip
3. **Semantic similarity** (same project/event, different report) → skip

Cross-source validation: If signal matches existing record from different source → annotate with `🔄 Cross-validated`

## Project Structure

```
signal-radar/
├── SKILL.md              # OpenClaw skill definition
├── README.md             # This file
├── cron-jobs/
│   ├── scanners/         # Data source scanner configs
│   ├── collectors/       # Aggregator configs
│   └── briefings/        # Briefing generator configs
├── protocols/
│   ├── dedup-protocol.md # Deduplication rules
│   └── signal-schema.md  # Signal database schema
└── reports/
    └── daily/            # Generated briefings
```

## Contributing

Issues and PRs welcome. The project is designed to be modular — you can easily:
- Add new data sources (create a new scanner in `cron-jobs/scanners/`)
- Customize classification (edit `protocols/signal-schema.md`)
- Add new briefing types (create in `cron-jobs/briefings/`)

## License

MIT
