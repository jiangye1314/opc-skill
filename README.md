[![MseeP.ai Security Assessment Badge](https://mseep.net/pr/jiangye1314-opc-skill-badge.png)](https://mseep.ai/app/jiangye1314-opc-skill)

# OPC Skill 新手导航

OPC Skill 是一套面向 AI 一人公司（One-Person Company）新手的执行型 Agent Skill 包。它不是课程目录，而是帮你在不同阶段快速判断：现在该读哪个 skill、做什么动作、产出什么结果、何时继续或停止。

## 项目内容

这个仓库以 Markdown 文档为主，包含 5 个主题 Skill：

- `opc-100day-profit`：100 天从验证到盈利的行动路线。
- `opc-strategy`：赛道选择、MVP 验证和商业模式设计。
- `opc-compliance`：主体注册、收款、财税、版权和 AI 合规自查。
- `opc-growth`：获客、转化、交付、复购和增长 SOP。
- `opc-techstack`：AI 工具栈、Agent、自动化和成本控制。

每个 Skill 目录通常包含：

- `SKILL.md`：Skill 入口、触发场景、核心工作流和配套工具索引。
- `assets/`：可直接使用的模板、表格、清单和提示词。
- `references/`：方法论、决策框架和参考资料。

## 使用方式

把需要的 Skill 目录复制或链接到支持 Agent Skill 的工具中，也可以直接在仓库中阅读 `SKILL.md` 并按配套清单执行。

推荐从当前阶段对应的 Skill 开始，不需要一次性读完整个仓库。每个 Skill 都优先回答三个问题：

- 你现在处在哪个状态。
- 下一步应该做什么动作。
- 什么产出才算合格。

## 先判断你在哪个阶段

| 阶段 | 典型状态 | 使用 skill | 必须产出 |
|------|----------|------------|----------|
| 0. 起步准备 | 还不知道自己能不能做 | [opc-100day-profit](opc-100day-profit/SKILL.md) | 时间预算、现金储备、100天目标 |
| 1. 赛道与付费验证 | 有想法，但不知道谁会付钱 | [opc-strategy](opc-strategy/SKILL.md) | 赛道评分、10人访谈、付费测试记录 |
| 2. 主体与收款合规 | 准备收钱、签合同或注册主体 | [opc-compliance](opc-compliance/SKILL.md) | 主体选择、收款路径、合同与发票边界 |
| 3. 获客与转化 | 发了内容但没有客户，或咨询不成交 | [opc-growth](opc-growth/SKILL.md) | 渠道选择、诊断表、三档报价、首单话术 |
| 4. 交付与复购 | 已有客户，担心交付不稳 | [opc-growth](opc-growth/SKILL.md) | 启动清单、交付SOP、复购触发计划 |
| 5. 工具与自动化 | 工具太多、成本失控或想上 Agent | [opc-techstack](opc-techstack/SKILL.md) | 最小工具栈、成本上限、自动化任务评分 |
| 6. 百日复盘 | 做了一段时间，需要决定继续或转向 | [opc-100day-profit](opc-100day-profit/SKILL.md) | Go/No-Go 决策、下阶段计划 |

## 推荐使用顺序

新手默认按这个顺序推进，不要一开始就搭复杂 Agent 或买一堆工具：

1. 用 [opc-strategy](opc-strategy/SKILL.md) 选出一个高分赛道。
2. 用 [MVP 检查清单](opc-strategy/assets/toolkit-02-mvp-checklist.md) 做一个可演示服务。
3. 用 7 天付费验证确认至少 3 个种子用户愿意付费。
4. 用 [opc-compliance](opc-compliance/SKILL.md) 确定是否注册、如何收款、合同怎么签。
5. 用 [opc-growth](opc-growth/SKILL.md) 建立内容获客和咨询转化漏斗。
6. 用 [opc-techstack](opc-techstack/SKILL.md) 只买必要工具，优先自动化重复任务。
7. 用 [百日计划表](opc-100day-profit/assets/toolkit-09-100-day-plan.md) 做周复盘。

## 三条硬规则

- **先验证付费，再扩大投入**：点赞、收藏、口头认可都不是验证；愿意付钱才是验证。
- **先人工跑通，再自动化**：没有稳定流程时，不要急着上 Dify、n8n、MCP 或多 Agent。
- **先合规收款，再优化税负**：不要用个人账户长期收业务款，不要为了节税制造虚假成本。

## 决策标准

| 决策点 | 继续 | 延长验证 | 停止或转向 |
|--------|------|----------|------------|
| Day 7 赛道 | 总分≥80，且无单项硬伤 | 60-79，需要补访谈 | <60 或无明确付费人群 |
| Day 14 访谈 | ≥5人承认痛点且有替代方案 | 痛点存在但付费人不清 | 多数人只是“觉得有趣” |
| Day 30 付费 | ≥3人愿意付费或已付费 | 1-2人愿意付费 | 0人愿意付费 |
| Day 60 增长 | 月收入≥3000，获客渠道可复用 | 有收入但依赖熟人 | 无自然咨询、无复购 |
| Day 100 盈利 | 收入覆盖运营成本和基本生活费 | 仍需兼职现金流支持 | 方向、获客、交付都不可复制 |

## 重要边界

合规、税务、版权和数据相关内容只用于创业者自查和与专业人士沟通前的准备，不构成法律、财税或投资建议。涉及注册地政策、税务申报、算法备案、数据出境、合同争议时，应以当地主管部门、律师、会计师或代账机构的最新意见为准。

## 贡献

欢迎提交修正和补充，尤其是更清晰的新手工作流、模板、评分标准和最新工具信息。贡献前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并避免提交真实客户信息、密钥、账号、证件号或未经授权的第三方内容。

## 安全与内容风险

如果你发现敏感信息泄露、模板中含有真实个人信息，或内容可能造成明显合规误导，请参考 [SECURITY.md](SECURITY.md) 报告。

## 许可

本项目采用 [Apache License 2.0](LICENSE) 开源。
