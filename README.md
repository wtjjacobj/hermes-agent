# Hermes Agent

**A modular AI agent platform with 200+ skill modules, supporting multi-platform deployment across Feishu, Telegram, CLI, and web interfaces.**

Hermes Agent is an extensible AI assistant framework designed for both daily productivity and domain-specific workflows. It features a skill-based architecture where each capability is a self-contained module with its own prompts, scripts, templates, and knowledge — enabling rapid composition of complex multi-step tasks.

## Core Features

- **200+ Skill Modules** — Covering quantitative trading, academic research, software development, DevOps, media production, smart home, and more. Each skill is a standalone directory with documentation, scripts, and templates that can be loaded on demand
- **Multi-Platform Deployment** — Native integration with Feishu (Lark), Telegram, Discord, and CLI. A single agent instance serves all platforms simultaneously with platform-aware message formatting (Markdown for Feishu, HTML for Telegram)
- **MCP (Model Context Protocol) Native** — Built-in MCP client for connecting to external tool servers (web search, code execution, browser control). Hot-pluggable: add new MCP servers without restarting
- **Intelligent Task Routing** — Automatically selects the optimal model for each subtask: reasoning models for strategy, fast models for execution, vision models for image analysis. Supports OpenAI, Anthropic, DeepSeek, MiniMax, and local models
- **Cron-Based Automation** — Schedule recurring tasks (daily stock analysis, paper monitoring, data collection) with built-in job management, output delivery to any platform, and failure recovery

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Core Framework | Python 3.10+ |
| Agent Runtime | Custom orchestrator + tool system |
| LLM Providers | OpenAI, Anthropic, DeepSeek, MiniMax, local (llama.cpp) |
| Messaging | Feishu/Lark API, Telegram Bot API, Discord.py |
| MCP Integration | Native MCP client (stdio/SSE transport) |
| Task Scheduling | Built-in cron engine |
| Data Storage | DuckDB, SQLite, PostgreSQL |
| Browser Automation | CDP (Chrome DevTools Protocol), Playwright |
| Voice | Whisper (STT), Edge TTS / GPT-SoVITS (TTS) |

## Architecture

```mermaid
graph TB
    subgraph User Interfaces
        U1[Feishu / Lark]
        U2[Telegram]
        U3[Discord]
        U4[CLI Terminal]
        U5[Web API]
    end

    subgraph Hermes Core
        G[Gateway Router]
        G --> O[Orchestrator]
        O --> SM[Skill Manager]
        O --> TM[Tool Manager]
        O --> MM[Model Router]
        O --> CR[Cron Engine]
        O --> MEM[Memory System]
    end

    subgraph Skill Modules (200+)
        SM --> S1[📊 Quantitative Trading]
        SM --> S2[📚 Academic Research]
        SM --> S3[💻 Software Dev]
        SM --> S4[🔧 DevOps & Infra]
        SM --> S5[🎬 Media Production]
        SM --> S6[🏠 Smart Home]
        SM --> S7[📧 Email & Calendar]
        SM --> S8[🔍 Web Research]
    end

    subgraph Tool Layer
        TM --> T1[Terminal Executor]
        TM --> T2[File System]
        TM --> T3[Browser Control]
        TM --> T4[Database Query]
        TM --> T5[Code Execution]
        TM --> T6[Web Search]
    end

    subgraph MCP Servers
        M1[Zhipu Search]
        M2[Zhipu Web Reader]
        M3[Zhipu GitHub Reader]
        M4[Custom MCP Servers]
    end

    subgraph LLM Providers
        L1[OpenAI GPT-4o]
        L2[Anthropic Claude]
        L3[DeepSeek]
        L4[MiniMax M2.7]
        L5[Local Models]
    end

    U1 --> G
    U2 --> G
    U3 --> G
    U4 --> G
    U5 --> G

    MM -.-> L1
    MM -.-> L2
    MM -.-> L3
    MM -.-> L4
    MM -.-> L5

    T6 -.-> M1
    T3 -.-> M2
```

## Quick Start

```bash
# Install Hermes Agent
pip install hermes-agent

# Initialize with config wizard
hermes init

# Configure API keys
hermes config set llm.provider openai
hermes config set llm.api_key sk-xxx

# Start CLI mode
hermes chat

# Connect to Feishu
hermes config set feishu.app_id cli_xxx
hermes config set feishu.app_secret xxx
hermes serve --platform feishu

# Connect to Telegram
hermes config set telegram.bot_token xxx
hermes serve --platform telegram

# Serve all platforms simultaneously
hermes serve --all
```

### Skill Usage Examples

```bash
# Load and use a skill
hermes skill load astock-stock
hermes ask "分析贵州茅台最近一个月的行情走势"

# Compose multiple skills
hermes ask --skills "deep-research,academic-paper" \
  "写一篇关于多Agent系统在金融领域应用的综述论文"

# Schedule a recurring task
hermes cron create \
  --name "daily-stock-report" \
  --schedule "0 18 * * 1-5" \
  --prompt "分析今天A股涨跌幅前10的股票，生成简报发送到飞书" \
  --deliver "feishu"

# Browse available skills
hermes skill list --category data-science
hermes skill list --category research
```

### Python SDK

```python
from hermes import HermesClient

client = HermesClient()

# Multi-skill task
result = client.run(
    prompt="分析比亚迪最新财报，与行业平均水平对比",
    skills=["astock-equity-research", "astock-financial-modeling"],
    model="deepseek"
)

# Schedule automated workflow
client.cron.create(
    name="weekly-industry-rotation",
    schedule="0 20 * * 5",  # Every Friday 8PM
    prompt="运行行业轮动分析，生成下周行业推荐",
    deliver="feishu:group_id:thread_id"
)
```

## Skill Categories

| Category | Skills | Example Modules |
|----------|--------|----------------|
| Quantitative Trading | 25+ | A-stock analysis, hedge fund agents, technical analysis, risk detection |
| Academic Research | 20+ | Paper writing, literature review, peer review, citation management |
| Software Development | 15+ | Code review, TDD, debugging, plan mode, subagent development |
| DevOps & Infra | 12+ | Proxy setup, cron pipelines, memory audit, config tuning |
| Media Production | 15+ | Video dubbing, subtitle, TTS, music generation, ASCII art |
| Data Science | 15+ | Jupyter integration, DuckDB analytics, visualization, ML training |
| Web & Browser | 8+ | Chrome CDP, web scraping, search, document reading |
| Productivity | 10+ | Email, Google Workspace, Notion, PDF editing, PPT generation |
| Smart Home | 5+ | Philips Hue, HomeKit, automation routines |
| Social Media | 5+ | X/Twitter, Xiaohongshu, content generation |

## Project Structure

```
hermes-agent/
├── src/
│   ├── core/               # Agent orchestrator, tool system
│   ├── gateway/            # Platform adapters (Feishu, Telegram, CLI)
│   ├── skills/             # 200+ skill modules
│   │   ├── astock-*/       # A-share quant skills
│   │   ├── academic-*/     # Research skills
│   │   ├── devops/         # Infrastructure skills
│   │   └── ...             # More categories
│   ├── tools/              # Built-in tools
│   ├── mcp/                # MCP client integration
│   └── cron/               # Task scheduler
├── configs/                # Configuration templates
├── scripts/                # Setup and utility scripts
└── docs/                   # Documentation
```

## License

MIT License
