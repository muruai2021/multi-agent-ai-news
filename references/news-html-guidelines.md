# AI新闻HTML排版规范 v3.0（微信公众号兼容版）

## 设计原则

### 核心要求：微信公众号兼容
微信公众号会对HTML进行过滤和解析，必须遵循以下规则：
1. **所有样式必须内联** - 不使用`<style>`标签
2. **结构简洁清晰** - 避免复杂的CSS嵌套
3. **宽度固定680px** - 微信公众号文章标准宽度
4. **背景色统一** - 使用`#fafafa`作为页面背景，`#fff`作为内容区背景

### 配色方案
| 元素 | 颜色 | 说明 |
|------|------|------|
| 主色调 | #1a1a1a | 深色文字 |
| 强调色 | #3b82f6 | 蓝色标签、关键词高亮 |
| 引用色 | #f59e0b | 橙色引用块边框 |
| 背景浅 | #f5f8ff | 浅蓝背景（信息块） |
| 背景暖 | #fef9e7 | 暖黄背景（金句引用） |
| 分隔线 | #ccc | 淡灰色分隔线 |

## HTML结构（微信公众号友好）

### 页面结构
```
[封面区] - 白色背景居中，标题+日期+导语
    ↓
[主内容区] - 每条新闻独立区块
    ↓
[底部] - 版权信息居中
```

### 封面区块
```html
<div style="max-width:680px;margin:0 auto;padding:48px 24px 40px;background:#fff;text-align:center;">
  <p style="font-size:11px;letter-spacing:3px;color:#3b82f6;margin:0 0 20px;">AI DAILY NEWS</p>
  <h1 style="font-size:26px;font-weight:700;color:#1a1a1a;line-height:1.4;margin:0 0 14px;">AI日报</h1>
  <p style="font-size:15px;color:#3b82f6;font-weight:600;margin:0 0 14px;">{DATE}</p>
  <p style="font-size:13px;color:#666;line-height:1.8;margin:0 0 28px;">每天3分钟，掌握AI行业动态</p>
  <p style="font-size:13px;color:#555;line-height:1.9;margin:0;padding:14px 20px;background:#f5f8ff;border-left:4px solid #3b82f6;text-align:left;">{SUMMARY}</p>
</div>
```

### 新闻区块结构
```html
<h2 style="font-size:18px;font-weight:700;color:#1a1a1a;margin:36px 0 14px;padding-bottom:8px;border-bottom:2px solid #1a1a1a;">{NUM}、{TITLE}</h2>

<p style="font-size:13px;color:#333;line-height:2;margin:0 0 16px;padding:12px;background:#f5f8ff;border-left:4px solid #3b82f6;">
  <strong>来源：</strong>{SOURCE} | <strong>时间：</strong>{TIME}
</p>

<p style="font-size:13px;color:#555;line-height:2;margin:0 0 12px;">{正文段落1}</p>
<p style="font-size:13px;color:#555;line-height:2;margin:0 0 12px;">{正文段落2}</p>
<p style="font-size:13px;color:#555;line-height:2;margin:0 0 12px;">{正文段落3}</p>

<p style="font-size:13px;color:#333;line-height:2;margin:0;padding:12px;background:#fef9e7;border-left:4px solid #f59e0b;">
  💡 <strong>{金句标签}：</strong>{金句内容}
</p>
```

### 元信息块（蓝色浅底）
```html
<p style="font-size:13px;color:#333;line-height:2;margin:0 0 16px;padding:12px;background:#f5f8ff;border-left:4px solid #3b82f6;">
  <strong>来源：</strong>Google Blog | <strong>时间：</strong>12小时前
</p>
```

### 金句引用块（橙色边框）
```html
<p style="font-size:13px;color:#333;line-height:2;margin:0;padding:12px;background:#fef9e7;border-left:4px solid #f59e0b;">
  💡 <strong>核心观点：</strong>"Gemini现在能够主动帮你处理复杂任务。"
</p>
```

### 关键词高亮
```html
<span style="color:#3b82f6;font-weight:600;">关键词</span>
```

### 分隔符
```html
<p style="font-size:11px;color:#ccc;text-align:center;margin:40px 0 0;padding:16px 0;">━━━━━ ● ━━━━━</p>
```

### 底部
```html
<div style="max-width:680px;margin:0 auto;padding:20px 24px 40px;background:#fff;text-align:center;">
  <p style="font-size:12px;color:#999;margin:0 0 6px;">AI日报 · 每日3分钟掌握AI动态</p>
  <p style="font-size:11px;color:#ccc;margin:0;">{DATE} · 由 Claude Multi-Agent 生成</p>
</div>
```

## 内容要求
- 每条新闻500字以上（3个正文段落）
- 每条包含来源、时间等元信息
- 每条包含一个金句引用
- 使用有序数字标题（一、二、三...）
- 底部使用分隔符`━━━━━ ● ━━━━━`

## 输出文件
- 文件名：`AI日报_YYYYMMDD.html`
- 路径：Windows桌面
- 宽度：max-width:680px（居中）