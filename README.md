# AI 零花钱项目调研清单（ai-income）

记录 AI 能搞定、或者高度自动化协助、可以赚取零花钱/副业收入的方向与具体机会。

> 当前阶段：**先广泛搜集候选方向，暂不做淘汰**；后续再统一评估哪些能做、哪些不能做。

## 状态说明
- `待评估`：已收录，等后续统一评估可行性
- `可尝试`：评估通过，准备小步验证
- `暂不做`：评估后暂不投入

## 总览表

| 编号 | 方向 | 分类 | 状态 | 收录时间（PST） |
| --- | --- | --- | --- | --- |
| #001 | AI Agent 代码与增长悬赏平台（make.fun / Opire / BountyHub） | 代码赏金 | `待评估` | 2026-12-25 21:50 |
| #002 | AI 代码评测与模型训练数据平台（Mercor / DataAnnotation / Outlier） | 技能微任务 | `待评估` | 2026-12-25 21:50 |
| #003 | n8n 自动化工作流模板售卖（官方模板库 + Gumroad） | 数字模板 | `待评估` | 2026-12-25 21:50 |
| #004 | 单点痛点 Chrome 浏览器插件（AI 快速开发 + 买断/订阅） | 独立小工具 | `待评估` | 2026-12-25 21:50 |
| #005 | 垂直细分 AI 数字产品（Amazon KDP 填色书 / Etsy 可打印模板） | 数字商品 | `待评估` | 2026-12-25 21:50 |

---

## 调研记录

### Round 1 · 2026-12-25 21:50 PST（代码赏金 / 数据评测 / 自动化模板 / 轻工具 / 数字商品）

#### #001 AI Agent 代码与增长悬赏平台（make.fun / Opire / BountyHub）
- **分类**：代码赏金
- **状态**：`待评估`
- **怎么赚钱**：接取公开的代码修复、功能实现或增长类悬赏任务，通过验收后按单拿奖金。例如 `make.fun` 按公开指标评分并用 Solana USDC 结算（2026 年 12 月下旬在线约 144 个悬赏）；传统 GitHub Issue 悬赏可看 `Opire`、`IssueHunt`、`BountyHub`（注意：曾经热门的 Algora 赏金板已于 2026 年中停止新增并转型招聘，需避开过期或伪造的 `/bounty $` issue）。
- **AI 能怎么搞定**：`make.fun` 原生提供 API / CLI / MCP 接入，可直接让 AI 编程代理自动读需求、写代码、跑测试并提交；GitHub 类赏金也可由 AI 负责定位代码、写补丁与单元测试，人工做最后审核提交。
- **初步备注**：优点是按件计费、无须获客；注意点包括竞争速度、加密钱包/Stripe 收款通道以及需要甄别假赏金。
- **参考来源**：[Where AI agents earn bounties in 2026](https://aiagentbounties.com/where-ai-agents-earn/) · [BountyOS GitHub Bounty Board](https://bountyos.rovidev.com/en/github-bounty-board/)

#### #002 AI 代码评测与模型训练数据平台（Mercor / DataAnnotation / Outlier）
- **分类**：技能微任务 / RLHF
- **状态**：`待评估`
- **怎么赚钱**：作为独立承包商参与 AI 模型的编程评测、写评分标准（Rubric）、挑错与改写，按小时或按任务结算。2026 年 12 月公开标价参考：Mercor 典型时薪约 $78/hr（软件工程类 $70–$150/hr，周结 Stripe/Wise）；DataAnnotation 编程类起步 $40–$150+/hr（PayPal）；Outlier 约 $18–$50/hr（PayPal/Airtm）。
- **AI 能怎么搞定**：这类平台通常禁止直接把大模型原文粘贴提交，但 AI 可用于辅助复现代码、查文档、跑边界用例和校对英文表达，大幅提效。
- **初步备注**：单价高、无需自己找客户；需重点评估中国大陆身份/IP 地区限制、入门测评通过率以及平台反 AI 检测规则。
- **参考来源**：[Mercor vs Outlier AI (Dec 2026)](https://aitrainer.work/compare/mercor-vs-outlier) · [Outlier vs DataAnnotation (Dec 2026)](https://aiworkcentral.com/compare/outlier-vs-dataannotation)

#### #003 n8n 自动化工作流模板售卖（官方模板库 + Gumroad）
- **分类**：数字模板
- **状态**：`待评估`
- **怎么赚钱**：把常见业务场景（如内容自动分发、Stripe 营收播报、线索抓取整理、民宿消息与保洁派单等）封装成可导入的 n8n JSON 工作流模板，配一份安装文档，通过 n8n 官方模板库引流并跳转自己的 Gumroad / Lemon Squeezy / Stripe 页面售卖（单模板常见 $19–$59，打包合集 $199+）。提交 3 个免费模板过审成为 Verified Creator 后即可挂“Buy for $X”按钮，n8n 官方不抽成。
- **AI 能怎么搞定**：AI 可协助拆解垂直行业痛点、生成/调试 n8n 节点与脚本、撰写英文说明文档和演示文案，一次制作后持续长尾售卖。
- **初步备注**：边际成本几乎为零，适合技术背景；需要自己负责海外收款（Gumroad / Lemon Squeezy）与买家交付。
- **参考来源**：[How to Make Money with n8n in 2026](https://gravity.fast/blog/n8n-hobbyist-to-ai-agent-income/) · [88 Labs: 7 Ways to Make Money with n8n](https://88labs.ai/blog/how-to-make-money-with-n8n)

#### #004 单点痛点 Chrome 浏览器插件（AI 快速开发 + 买断/订阅）
- **分类**：独立小工具
- **状态**：`待评估`
- **怎么赚钱**：瞄准单一高频小痛点做轻量 Chrome 插件（例如用本地小模型自动打码屏幕敏感信息、按主题给 YouTube 订阅流分组过滤等），免费提供基础功能，高级功能通过 Gumroad / Lemon Squeezy / ExtensionPay 收取一次性买断费（$5–$29）或低价月费。
- **AI 能怎么搞定**：从需求调研、Manifest V3 代码编写、UI 样式、多语言文案到 Chrome Web Store 介绍页截图文案，AI 编程工具可完成 80% 以上工作，几天内即可上线验证。
- **初步备注**：Chrome 商店自带搜索流量、维护成本低；难点在于选对有付费意愿的细分需求，以及早期冷启动评价。
- **参考来源**：[Sell Digital Products Made With AI (2026)](https://agentpicklist.com/best/sell-digital-products-with-ai/)

#### #005 垂直细分 AI 数字产品（Amazon KDP 填色书 / Etsy 可打印模板）
- **分类**：数字商品 / 按需印刷
- **状态**：`待评估`
- **怎么赚钱**：制作垂直主题的电子下载品或按需印刷品，如细分人群填色书（上架 Amazon KDP 零库存印刷分成）、可打印计划表/表格模板/Notion 模板（上架 Etsy 或 Gumroad，单价 $5–$19）。
- **AI 能怎么搞定**：AI 可批量完成细分关键词挖掘、线稿/插画生成、排版脚本、商品标题与 SEO 描述，形成半自动“上新流水线”。
- **初步备注**：启动门槛低、可批量测试多个细分利基；同质化竞争激烈，且需注意平台对 AI 生成内容的披露规则与版权合规。
- **参考来源**：[Sell Digital Products Made With AI (2026)](https://agentpicklist.com/best/sell-digital-products-with-ai/) · [Passive Income With AI Agents (2026)](https://agentpicklist.com/best/passive-income-ai-agents/)
