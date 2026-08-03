# antolizama931-debug

**计算机专业研究生｜Python / Java｜AI Agent、RAG 与可靠任务卸载**

研究动态算力网络（Computing Power Network, CPN）中的可靠任务卸载与资源分配，关注节点失效、任务并发到达和资源动态变化场景；工程实践聚焦可审计的智能运维智能体（AIOps Agent）与检索增强生成（Retrieval-Augmented Generation, RAG）。

## 研究与工程方向

- **可靠任务卸载**：结合 Lyapunov 优化与深度强化学习（Deep Reinforcement Learning, DRL），研究主节点、容错模式、备节点和资源分配的联合决策。
- **智能运维 Agent**：把告警接入、证据聚合、根因假设、Runbook、人工审批、恢复验证和知识沉淀组织为可回放闭环。
- **可信 RAG**：使用 BM25、向量召回、倒数排名融合（Reciprocal Rank Fusion, RRF）和来源分级，减少无依据回答。

## 代表项目

### [OnCall Agent](https://github.com/antolizama931-debug/oncall-agent)

面向高频、标准化、低风险事故的自动值守智能体。项目使用 Wikimedia 公开事故与运维文档，展示从事故接入到调查、审批、处置演练、恢复验证和知识候选审核的完整流程。

[产品演示](https://antolizama931-debug.github.io/oncall-agent/) · [技术说明书](https://github.com/antolizama931-debug/oncall-agent/blob/main/docs/%E9%A1%B9%E7%9B%AE%E6%8A%80%E6%9C%AF%E8%AF%B4%E6%98%8E%E4%B9%A6.md) · [面试速查手册](https://github.com/antolizama931-debug/oncall-agent/blob/main/docs/%E5%A4%A7%E5%8E%82%E9%9D%A2%E8%AF%95%E9%80%9F%E6%9F%A5%E6%89%8B%E5%86%8C.md)

| 维度 | 实现 |
|---|---|
| Agent 闭环 | 告警去重 → 证据归一化 → 假设排序 → 引用校验 → 策略门控 → 处置演练 → 恢复验证 → 知识审核 |
| 知识检索 | BM25 + 多语言向量召回 + RRF + 来源权威度重排 |
| 数据来源 | Wikimedia Status、Wikitech 事故复盘与 Runbook，外加分层技术文档 |
| 安全边界 | Dry Run、只读证据、人工审批、资源允许列表、可回放审计轨迹 |
| 技术栈 | Python、FastAPI、SQLite、DeepSeek、GitHub Actions、Railway |

> 当前公开版本是安全演练系统，不连接企业生产权限，也不把模型假设表述为已证实根因。

## 技术栈

- **语言**：Python、Java、SQL
- **后端与数据**：FastAPI、SQLite、REST API、异步任务
- **AI 工程**：Agent Workflow、Hybrid RAG、BM25、Embedding、Prompt Engineering
- **工程化**：Git、GitHub Actions、Docker、Railway、自动化测试
- **研究方法**：Lyapunov Optimization、DRL、可靠性约束、资源调度

## 当前工作

- 完善 OnCall Agent 的生产连接器、离线评测集和可观测性设计。
- 研究节点可能失效条件下，兼顾可靠性、时延、能耗与成本的动态任务卸载方法。
- 持续补充可复现实验、设计文档和工程证据，不使用无法核验的项目指标。

## 联系方式

- GitHub：[@antolizama931-debug](https://github.com/antolizama931-debug)
- 项目讨论：[OnCall Agent Issues](https://github.com/antolizama931-debug/oncall-agent/issues)
