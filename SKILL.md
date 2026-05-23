---
name: multi-agent-ai-news
description: Use when 需要生成当日AI新闻日报。一键触发多Agent协作工作流：热点搜索→多源采集→评分排序→撰写→HTML排版，输出适合微信公众号的HTML格式新闻日报。
version: 1.0.0
author: Claude (Multi-Agent-Skills-Factory)
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [multi-agent, AI news, daily newsletter, HTML, news aggregation, wechat-compatible]
    related_skills: [multi-agent-wechat, topic-scorer, multi-agent-skill-factory]
---

# 多Agent协作AI新闻日报生成

> 一键触发AI编辑团队，把每日的AI领域新闻聚合，变成可复用的Skill。

## Overview

主编（我）调度 → 并行搜索+采集 → 评分排序 → 写手出稿 → 评审打分 → (循环修改) → 交付HTML

```
用户说"/ai新闻"
         ↓
主编接收任务，解析新闻需求
         ↓
   ┌─────┴─────┐
   ↓           ↓
搜索员         采集员
并行搜索       并行采集
   ↓           ↓
   └─────┬─────┘
         ↓
评分员五维打分排序
         ↓
写手出稿 + HTML排版
         ↓
评审员量化打分
         ↓
   ┌────┴────┐
   ↓         ↓
✅ ≥75分   ❌ <75分
交付HTML   返回写手修改
              ↑
        （循环直到达标）
```

## When to Use

**触发词（满足任一即可）：**
- "AI新闻"
- "今日AI资讯"
- "生成AI日报"
- "帮我看今天AI发生了什么"
- "/ai新闻"
- "/ai新闻 [日期]"

**不适用于：**
- 一次性AI问题咨询（用普通对话）
- 非AI领域新闻请求
- 要求PDF/Markdown等非HTML格式

## Agent团队配置

| Agent | 模板 | 输出 | 职责 |
|-------|------|------|------|
| 主编 | [references/agents.md](references/agents.md) | 任务调度+最终交付 | 解析需求、分解任务、协调Agent、组装产出 |
| 搜索员 | [references/agents.md](references/agents.md) | 热点列表 | 并行搜索多个AI新闻源，收集热点 |
| 采集员 | [references/agents.md](references/agents.md) | 原文摘要 | 从可信源获取详细内容 |
| 评分员 | [references/agents.md](references/agents.md) | 评分报告 | 从5个维度打分排序 |
| 写手 | [references/agents.md](references/agents.md) | 新闻稿 | 撰写每条新闻的精炼摘要（500字以上） |
| 评审 | [references/agents.md](references/agents.md) | 评分报告 | 评估整体质量，≥75分交付 |

## 模板文件

| 文件 | 说明 |
|------|------|
| [references/agents.md](references/agents.md) | 6个Agent的系统提示词模板 |
| [references/pipeline-multi-agent.md](references/pipeline-multi-agent.md) | 多Agent流水线详解（主编调度手册） |
| [references/design-spec.md](references/design-spec.md) | 技能设计规格书 |
| [references/templates.md](references/templates.md) | 评审报告模板、评分规则 |
| [references/template.html](references/template.html) | HTML排版模板（微信公众号兼容版） |
| [references/news-html-guidelines.md](references/news-html-guidelines.md) | AI新闻HTML排版规范（必读） |
| [references/test_pool.md](references/test_pool.md) | 测试用例池 |

## 核心工作流

### 标准流程（主编调度7步）

```
Step 1: 用户触发（"/ai新闻" 或 按钮）
         ↓
Step 2: 并行搜索（搜索员采集多个新闻源）
         ↓
Step 3: 主编汇总热点，去重分类
         ↓
Step 4: 并行采集（采集员获取每条详情）
         ↓
Step 5: 评分排序（评分员按5维度排序）
         ↓
Step 6: 写手出稿 + HTML排版（10条新闻，每条500字以上）
         ↓
Step 7: 评审打分
         ↓
      ┌── 评审员打分 ──┐
      ↓              ↓
  ✅ ≥75分       ❌ <75分
  交付HTML     返回Step 6 修改
                 ↑
           （循环直到达标或达到6轮上限）
```

### 新闻源列表

| 来源 | 类型 | 权重 |
|------|------|------|
| Hugging Face Blog | 官方博客 | 高 |
| OpenAI Blog | 官方博客 | 高 |
| Anthropic News | 官方博客 | 高 |
| Google AI Blog | 官方博客 | 高 |
| TechCrunch AI | 科技媒体 | 中 |
| AI Reddit | 社区讨论 | 中 |

### 评分维度（每条新闻100分）

| 维度 | 权重 | 评分标准 |
|------|------|----------|
| 时效性 | 20% | 今日20分，本周15分，更早10分 |
| 重要性 | 20% | 重大突破20分，产品发布15分，一般10分 |
| 独家性 | 20% | 原创20分，编译15分，转载10分 |
| 可读性 | 20% | 清晰有趣20分，一般15分，艰涩10分 |
| 传播性 | 20% | 高传播20分，中等15分，低10分 |

### 日报整体评分

| 维度 | 权重 | 说明 |
|------|------|------|
| 完整性 | 25% | 是否覆盖当日主要AI新闻（10条） |
| 时效性 | 20% | 是否有今日最新内容 |
| 准确性 | 20% | 内容是否准确 |
| 可读性 | 20% | 语言是否流畅 |
| 视觉性 | 15% | HTML排版是否美观 |

### 评审结论

| 等级 | 分数 | 处理 |
|------|------|------|
| 🏆 优秀 | 90+ | ✅ 直接交付 |
| ⚠️ 良好 | 75-89 | 小修小补后交付 |
| 🔧 需修改 | 60-74 | 退回修改，最多6轮 |
| ❌ 不合格 | <60 | 重大修改，重新生成 |

## HTML排版规范（微信公众号兼容）

### 核心要求
1. **所有样式必须内联** - 不使用`<style>`标签
2. **结构简洁清晰** - 避免复杂的CSS嵌套
3. **宽度固定680px** - 微信公众号文章标准宽度
4. **背景色统一** - 使用`#fafafa`作为页面背景，`#fff`作为内容区背景

### template.html结构速查

```
┌────────────────────────────────────┐
│  封面：白色背景居中                   │
│  - AI DAILY NEWS（蓝色小字）         │
│  - AI日报（标题）                    │
│  - 日期（蓝色强调）                  │
│  - 每天3分钟...（副标题）             │
│  - 导语（蓝色左边框信息块）           │
├────────────────────────────────────┤
│  主内容区                            │
│  - 一、新闻标题（黑体+底部黑线）       │
│  - 来源/时间（蓝色信息块）            │
│  - 正文（3段落，每段500字+）          │
│  - 金句引用（橙色左边框）             │
│  - 二、新闻标题...                   │
│  - ...（循环10条）                   │
│  - 分隔符 ━━━━━ ● ━━━━━            │
├────────────────────────────────────┤
│  底部：版权信息居中                   │
└────────────────────────────────────┘
```

### 各区块样式

| 区块 | 样式 | 颜色 |
|------|------|------|
| 封面背景 | max-width:680px; margin:0 auto; padding:48px 24px 40px; background:#fff; text-align:center | #fff |
| 新闻标题 | font-size:18px; font-weight:700; border-bottom:2px solid #1a1a1a | #1a1a1a |
| 元信息块 | background:#f5f8ff; border-left:4px solid #3b82f6 | #3b82f6 |
| 正文 | font-size:13px; line-height:2; color:#555 | #555 |
| 金句引用 | background:#fef9e7; border-left:4px solid #f59e0b | #f59e0b |
| 关键词高亮 | color:#3b82f6; font-weight:600 | #3b82f6 |
| 分隔符 | text-align:center; color:#ccc | #ccc |
| 底部 | text-align:center; color:#999 | #999 |

### 响应式设计
- 最大宽度：680px（居中）
- 内边距：24px
- 页面背景：#fafafa
- 内容区背景：#fff

输出文件名：`AI日报_YYYYMMDD.html`
存放路径：`/mnt/c/Users/Administrator/Desktop/`（Windows桌面）

## 内容要求

### 每条新闻内容要求
- **500字以上**正文（建议3个段落）
- 来源、时间等元信息
- 一个金句引用（橙色边框）
- 使用中文有序数字标题（一、二、三...）

### 新闻数量
- 标准：10条新闻/天
- 最少：8条
- 最多：12条（按评分排序截取）

## 目录结构

```
multi-agent-ai-news/
├── SKILL.md              ← 主入口
└── references/
    ├── agents.md                   ← 6个Agent模板
    ├── pipeline-multi-agent.md     ← 主编调度手册
    ├── design-spec.md              ← 技能设计规格书
    ├── templates.md               ← 评审/评分模板
    ├── template.html              ← HTML排版模板（公众号兼容）
    ├── news-html-guidelines.md    ← 排版规范v3.0
    └── test_pool.md               ← 测试用例
```

## 快捷指令

```
/ai新闻           → 生成今日AI日报（10条）
/ai新闻 2026-05-23 → 生成指定日期日报
```

示例：`/ai新闻` 或 `帮我看今天AI发生了什么`

## 边界场景处理

| 场景 | 处理方式 |
|------|----------|
| 空新闻列表 | 提示"今日暂无AI新闻，建议稍后重试" |
| 单条新闻 | 正常生成，标注"今日头条" |
| 少于8条 | 按实际数量生成 |
| 多于12条 | 按评分取前12条 |
| 新闻源宕机 | 跳过该源，继续其他源 |
| 迭代6轮上限 | 交付当前最高分版本，附说明 |

## 验证清单

- [ ] description以"Use when"开头
- [ ] frontmatter包含完整字段
- [ ] references/目录包含agents.md + pipeline-multi-agent.md
- [ ] test_pool.md命名正确
- [ ] 主编调度流程覆盖6个专业Agent
- [ ] HTML全内联CSS（无style标签）
- [ ] 评分体系5维度完整
- [ ] 每条新闻500字以上
- [ ] 10条新闻标准