---
title: "2026-11-23 AI 简报：OpenAI 发布 GPT-6.2 双模型；Anthropic IPO 定价 83 美元并完成发行"
date: "2026-11-23"
published: true
brief: "本期确认 6 件动态：OpenAI 发布 GPT-6.2 Astra 与 Sol；Google 发布 Gemini 4 Neon；Google 开放 Genie 4 并升级 Project Genie；Gemini API 预览 Tool Retrieval；OpenAI 推出 ChatGPT for Sales；Anthropic IPO 以每股 83 美元定价并完成发行。"
tags:
  - AI
  - OpenAI
  - Google
  - Anthropic
  - 模型
  - API
  - Agent
  - IPO
---

北京时间 11 月 17 日至 11 月 23 日，前沿模型继续沿着效率与专业化两条线推进。OpenAI 与 Google 各发新模型，把专业工作和高频任务分开处理。开发工具、代理入口和资本市场也同步落地。

> 覆盖说明：本期 coverage 为 degraded。xAI 官方页被 Cloudflare 拦截；Perplexity 变更日志只有月份粒度；小米 MiMo、DeepSeek、MiniMax 的官网没有可核验的日期化条目。OpenAI 与 Gemini 的 API 变更日志读取不稳定，已改用官方正文与 RSS 补检。上述缺口不代表这些厂商本期无更新。

## 速览

- OpenAI 发布 GPT-6.2 Astra 与 Sol，专业与日常双线升级。
- Google 发布 Gemini 4 Neon，主打高效前沿与网络防御。
- Google 开放 Genie 4，Project Genie 加入 agent 与社区画廊。
- Gemini API 预览 Tool Retrieval，工具参数按需加载。
- OpenAI 推出 ChatGPT for Sales，整合 30 多个销售插件。
- Anthropic IPO 以每股 83 美元定价，并完成发行。

## 重点动态

### OpenAI 发布 GPT-6.2 Astra 与 Sol，专业与日常双线升级

OpenAI 于 11 月 18 日发布 GPT-6.2 Astra 与 GPT-6.2 Sol。Astra 是面向复杂专业工作的旗舰模型，Sol 是面向日常工作的高效模型。两者都用更少的输出 token 换取更好的结果。

Astra 在 Agents' Last Exam 上比 GPT-6 Astra 高 5.2 分，成本不到后者的三分之一。它比 Claude Fable 5.2 高 5.5 分，成本只有对方的 5%。官方还称它在科学和幻灯片、表格等专业交付上有明显提升。

API 价格同步下调。Astra 的输入和输出单价比 GPT-6 Astra 低 20%，缓存输入低 60%。按每百万 token 计，输入 8 美元、缓存 0.40 美元、输出 40 美元。Sol 沿用 GPT-6.1 Sol 的价格。

两款模型都达到 Preparedness 框架的网络安全 Critical 阈值。OpenAI 为高风险网络协助加了更严的护栏。防御者可经 Daybreak 使用相关模型，6.2 系列后续也会接入。

### Google 发布 Gemini 4 Neon，主打高效前沿与网络防御

Google 于 11 月 18 日发布 Gemini 4 Neon。官方把它定位为面向复杂编码、企业工作和科学任务的高效前沿模型，在深度与效率之间取平衡。它在单一 100 万 token 上下文中综合处理表格、PDF、图表、音频和视频。

Neon 支持四档思考级别，让团队按任务调节智能水平和 token 花费。在 Artificial Analysis 编码代理指数上，它以 58.6 分排第一。在 Terminal-Bench 4.1 上得分 65.2%，在 FrontierCode 2.0 上默认高档为 46.2%。

网络安全是另一个重点。Neon 在 AutoBaxBench 高难度档达到 76%，在 SEC-bench Pro 达到 90.5%。官方称它以更低成本覆盖代码加固的完整流程。网络版将经 Fairwind 计划向可信防御者开放。

价格按每百万 token 计，输入 3 美元、缓存输入 0.15 美元、输出 15 美元。Neon 已日在 Gemini API、企业版和 Pro/Ultra 订阅中推出。官方称默认高档下每任务成本比 Carbon 低 32%。

### Google 开放 Genie 4，Project Genie 加入 agent 与社区画廊

Google 于 11 月 18 日宣布 Genie 4 正式可用。相比 10 月的模型推出，这次新增了面向订阅者的开放、Project Genie agent 和社区画廊。符合条件的 Google AI Ultra 订阅者当天即可体验，Pro 会员可加入等候名单。

Genie 4 是官方称最真实、互动性最强的世界模型。用户可在浏览时输入新提示，实时改变天气、加入角色或调整情节方向。它还首次加入随场景变化的原生音频，从环境音到角色对话。

Genie 3 仍保留在模型选择器中，适合更长的会话。单次生成时长从 60 秒延长到 3 分钟，也支持把多个世界串成更长旅程。它还支持用 360 度全景图作为种子生成新世界。

新的 Project Genie agent 让用户用自然语言描述愿景，由它调度多模态模型生成视觉风格和配乐。生成内容带 SynthID 水印，输入和输出都经过安全筛查。官方强调两款模型仍属前沿研究范畴。

### Gemini API 预览 Tool Retrieval，工具参数按需加载

Google 于 11 月 19 日在 Gemini Interactions API 中预览 Tool Retrieval。它让代理按需加载工具的参数 schema，而不是每次请求都携带完整工具库。目标是降低输入 token 和延迟，并提升大规模工具选择的准确性。

用法是加入一个 tool_search 工具，并对需要延迟加载的工具设 defer_loading 为真。模型仍能看到所有延迟工具的名称和描述，但参数 schema 不进上下文。需要时模型按名称请求，API 再加载完整 schema。

检索默认由 Gemini 在服务端执行，开发者不必自建或托管索引。该能力兼容前缀缓存，也支持远程 MCP 服务器。对有自己工具注册表的团队，可用客户端检索选项，但每轮会多一次往返。

该功能支持 Gemini 3.6 及之后型号，包括全部 Gemini 4 模型。Tool Retrieval 不单独收费，输入输出 token 仍按所调用模型的标准费率计。是否节省要看未加载的 schema 是否多于实际加载的。

### OpenAI 推出 ChatGPT for Sales，整合 30 多个销售插件

OpenAI 于 11 月 17 日推出 ChatGPT for Sales。它面向销售团队，包含新的 Sales 插件和 30 多个新增或增强的合作插件。这些插件用于把 CRM、会议记录、外联和内容生成等工具接入 ChatGPT。

Sales 插件提供现成工作流，覆盖从选择目标客户到准备通话和起草跟进。合作插件包括 Salesforce、HubSpot、Outreach、Salesloft、Gong、Docusign 和 Ironclad 等，贯穿寻找买家、推进交易和准备报价。

用户还可把工作交给 dot 这个常驻代理。它能在对话之间准备会议简报，跟踪交易变化，并提出下一步建议。管理员可在控制台为团队启用这些插件，也可让成员自行安装。

可用性因套餐、地区和 workspace 设置而异，官方没有披露价格。OpenAI 称目标是帮销售团队少做事务性工作，缩短销售周期。实际效果仍取决于各插件的连接质量与团队采用程度。

### Anthropic IPO 以每股 83 美元定价，并完成发行

Anthropic 于 11 月 18 日为首次公开发行定价，每股 83 美元。这高于 11 月 10 日路演披露的 70 至 78 美元区间。发行 9.8 亿股 A 类普通股，预计 11 月 19 日在纳斯达克挂牌，代码 ANT。

11 月 20 日，Anthropic 宣布发行完成。承销商全额行使额外认购权，增购 1.47 亿股 A 类普通股。计入这部分后，IPO 的 A 类普通股合计 11.27 亿股，价格仍是每股 83 美元。

同期还完成一笔私募。AMD、Broadcom、Google、Micron、Microsoft、NVIDIA 和 TSMC Partners 认购 3.13 亿股 N 类普通股，价格同为每股 83 美元，私募金额约 260 亿美元。

官方称 IPO 与私募合计募资约 1195 亿美元，尚未扣除承销折扣和发行费用。私募未依美国证券法注册。相比路演阶段，本期新增的是最终定价、发行完成与战略投资者名单，融资规模由此落定。

## 为什么值得关注

这一期的共同点是效率与分工。OpenAI 把旗舰与日常模型拆成两条线，Google 用 Neon 主打高效前沿。模型不再只拼能力上限，也在拼每任务成本和交付质量。

代理入口正在扩张。Tool Retrieval 解决大工具库的加载成本，ChatGPT for Sales 把销售工具接进日常对话，Genie 把世界模型交给代理来构建。开发者面对的选择，从模型本身转向整套工作流。

资本市场也在收口。Anthropic 的定价高于路演区间并顺利完成发行，战略投资者同期入场。前沿模型的竞争，正从技术发布延伸到融资与分发能力的比拼。

## 来源

- [官方] [OpenAI — Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol)
- [官方] [Google DeepMind — Introducing Gemini 4 Neon](https://deepmind.google/blog/introducing-gemini-4-neon/)
- [官方] [Google DeepMind — Genie 4 is now available](https://deepmind.google/blog/genie-4-is-now-available/)
- [官方] [Google — Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)
- [官方] [OpenAI — Introducing ChatGPT for Sales](https://openai.com/index/introducing-chatgpt-for-sales)
- [官方] [Anthropic — Anthropic prices initial public offering](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)
- [官方] [Anthropic — Anthropic announces closing of initial public offering](https://www.anthropic.com/news/ipo-close)
