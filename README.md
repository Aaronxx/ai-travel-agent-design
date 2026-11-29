# AI 旅行规划 Agent · 系统设计稿

面向真实客户的多轮对话式旅行规划 Agent 完整设计方案。底层 LangGraph 编排，11 个节点（N1 意图提取 → N11 交付后核验触达）。

> **三条铁律**：实时履约敏感（价格/库存/能否到场）、幻觉零容忍（每个事实带来源与数据态）、约束不可丢（客户每句话里的硬约束都被显式建模与验证）。

## 快速理解路径（建议阅读顺序）

1. **评审问答**（`评审问答-AI旅行规划Agent.md`）—— 严苛 PM 视角的 18 问答辩预演，最快建立全局认知
2. **浓缩版**（`浓缩-AI旅行规划Agent设计稿.md`，~2900 字）—— 六要素节点说明 + 评估六问的速览版
3. **完整设计稿**（`travel_agent_design_clean.md`）—— 九章正式版，实施蓝本
4. **样例数据**（`*.json`）—— 意图 golden 集与三条完整攻略输出

## 文件导航

| 文件 | 说明 |
|---|---|
| `travel_agent_design_clean.md` | **正式设计稿**（九章：数据结构/流程图/节点六要素/评估/数据源根基/验证根基/工程清单/MCP 化扩展） |
| `travel_agent_design.md` | 历史版（v2.0→v2.10 变更记录可回溯，与正式版内容等价） |
| `intent_schema.json` | 意图层输出 JSON Schema（三态置信、seasonal_check_needed、merge_version） |
| `queries_extracted.json` | 10 条真实客户需求的意图提取 golden 集 |
| `sample_outputs.json` | 三条 Query 的完整攻略输出（Q5 展会锚点 / Q2 婴幼儿 / Q3 强制项），含 verify_cards、telemetry、pace_policy |
| `浓缩-AI旅行规划Agent设计稿.md/.html` | 浓缩版（HTML 自包含，可直接浏览器打开） |
| `评审问答-AI旅行规划Agent.md/.html` | 18 问评审答辩预演（含 PM 评分卡） |
| `travel_agent_design.docx/.html` | 完整稿导出版（docx 可导入飞书） |
| `travel_agent_design_feishu.md` | mermaid 已替换为图片引用的 md（飞书用） |
| `flow_1/2/conc.png` + `flow_*.mmd` | 流程图渲染图与 mermaid 源码 |
| `doc_style.css` | HTML 导出样式 |

## 核心机制速览

- **意图层三态置信**（explicit/inferred/ambiguous）+ 多轮 IntentState 字段级合并
- **调研层源×用途矩阵**：官方源才可断言事实，UGC 只做偏好发现；三级兜底（接口失败→备源→转核验卡）
- **规划层**：点名景点精确枚举+剪枝（m≤8 毫秒级）→ 分日 DP → 节奏策略贪心填充（填充率≤90% 硬上限）→ 多候选确定性 Rerank
- **N8 时间轴仿真**：LLM 可参与规划、**不可参与判定**——七条物理不变量，violation 结构化反馈重试≤3 次
- **履约闭环**：verify_card 自助核验（T-14/7/1 分批推送）+ 回填即数据采集（数据飞轮）
- **评估**：四条红线一票否决 + 三条冻结基线做组件归因

## 数据源核实声明

设计中引用的外部技术事实（LangGraph 能力、高德 2025-05 月配额制、12306-mcp 活跃状态、聚合数据机票 API、SSE 生产配置）已于 2026-11-29 通过官方文档/定价页/仓库实时状态逐一核实。
