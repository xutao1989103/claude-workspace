---
name: web-search-routing
description: Agent tool-selection strategy for web search MCP tools — choose Exa/Built-in/Tavily by language × content-type to maximize real-time, accurate, and efficient results
metadata:
  type: project
---

# Web Search 工具选择策略

AI Agent 使用 Web Search MCP 工具时的决策策略。

## 目标
**实时 · 真实 · 有效 · 高效** — 让 Agent 一次搜索就拿到准确数据。

## 决策逻辑
两个维度：**语言 × 内容类型**。

| 场景 | 首选 | 备选 |
|------|------|------|
| 中文产品新闻/更新/发布 | **Built-in** | Exa |
| 中国公司动态/A-shares/国内政策 | **Built-in** | Exa |
| 中文实时热点/突发 | **Built-in** | Exa |
| 英文技术文档/API/Release Notes | **Exa** | Built-in |
| 代码示例/库用法/GitHub | **Exa** | Built-in |
| 英文学术/深度研究 | **Exa** | Tavily |
| 跨源验证/多源综合 | Tavily | Exa |
| 首选不满意 | 立即切换备选 | — |
| 所有 API 不可用 | **Built-in** | — |

## 实证
- HappyHorse 1.1（中文产品新闻）：Built-in 4.4 > Exa 2.0
- CUDA 12.6 API（英文技术）：Exa 4.8 > Built-in 2.2
