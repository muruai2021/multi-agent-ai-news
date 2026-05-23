# multi-agent-ai-news

AI Daily News Generator — A multi-agent collaborative skill that generates daily AI news digests formatted for WeChat public accounts.

## Overview

One-command trigger of an AI editorial team workflow: hot topic search → multi-source collection → scoring & ranking → writing → HTML formatting. Outputs HTML newsletters compatible with WeChat public accounts.

## Features

- **Multi-Agent Workflow**: 6 specialized agents (Editor, Scout, Collector, Scorer, Writer, Reviewer)
- **10 News Items/Day**: Standard daily digest with 500+ characters per item
- **WeChat Compatible**: Inline CSS only, 680px width, no `<style>` tags
- **Automated Scoring**: 5-dimension scoring (timeliness, importance, exclusivity, readability, shareability)
- **Iterative Review**: Quality gate with ≥75 score threshold before delivery

## Workflow

```
User triggers "/ai-news"
         ↓
Editor receives and parses news request
         ↓
   ┌─────┴─────┐
   ↓           ↓
Scout         Collector
Parallel     Parallel
Search       Collection
   ↓           ↓
   └─────┬─────┘
         ↓
Scorer 5-dimension scoring & ranking
         ↓
Writer drafts + HTML formatting
         ↓
Reviewer quantifies score
         ↓
   ┌────┴────┐
   ↓         ↓
✅ ≥75    ❌ <75
Deliver   Return to Writer
HTML        ↑
      (loop until qualified)
```

## Trigger Words

- `/ai新闻` or `/ai-news`
- `AI新闻` or `AI news`
- `今日AI资讯` or `Today's AI news`
- `帮我看今天AI发生了什么` or `What happened in AI today`

## Output

- File: `AI日报_YYYYMMDD.html` (saved to desktop)
- Format: WeChat public account compatible HTML
- Content: 10 news items, 500+ characters each

## HTML Specifications

| Element | Style | Color |
|---------|-------|-------|
| Title | border-bottom:2px solid | #1a1a1a |
| Meta Info | background:#f5f8ff; border-left:4px solid | #3b82f6 |
| Body | font-size:13px; line-height:2 | #555 |
| Quote | background:#fef9e7; border-left:4px solid | #f59e0b |
| Page Width | max-width:680px | centered |

## News Sources

| Source | Type | Priority |
|--------|------|----------|
| Hugging Face Blog | Official | High |
| OpenAI Blog | Official | High |
| Anthropic News | Official | High |
| Google AI Blog | Official | High |
| TechCrunch AI | Tech Media | Medium |
| AI Reddit | Community | Medium |

## Quick Start

```bash
# Trigger the skill in Claude Code
/ai-news
```

## Project Structure

```
multi-agent-ai-news/
├── SKILL.md              ← Main entry point
└── references/
    ├── agents.md         ← 6 Agent templates
    ├── pipeline-multi-agent.md ← Editor调度手册
    ├── design-spec.md    ← Design specification
    ├── templates.md      ← Review & scoring templates
    ├── template.html    ← HTML template
    ├── news-html-guidelines.md ← HTML guidelines v3.0
    ├── test_pool.md      ← 23 test cases
    └── eval-dimensions.md ← Evaluation dimensions
```

## License

MIT