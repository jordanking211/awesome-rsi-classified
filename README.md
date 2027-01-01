# Awesome RSI Classified — RSI 与自改进 Agent 技术分类索引

**中文** | [English](README.en.md)

> 按系统实际修改的对象，整理递归自改进（Recursive Self-Improvement，RSI）及相关自改进 Agent 技术，并提供论文与源码分类证据。

本项目是一份持续维护的技术分类与研究索引，帮助读者了解当前自改进技术的主要路线、代表方法与边界。分类覆盖提示词、记忆、技能、工作流、hooks、Agent 自身源码、任务程序、模型权重与研究产物九类修改对象。工程开发与回归评测建议作为补充阅读。

初始核查日期：2026-10-07；后续新增或复查条目以各条目注明的核查日期与固定提交为准。按实际修改对象组织项目，以关键源码路径和原始论文／官方资料作为分类证据。

## 按问题选择阅读入口

| 你想了解的问题 | 阅读入口与判断依据 |
| --- | --- |
| 不训练模型权重，也能改进 Agent 吗？ | 查看[提示词](#prompt)、[记忆](#memory)、[技能](#skills)和[工作流](#workflow)；逐条核对实际修改对象与权重边界，改进效果需另看评测证据。 |
| Agent 改自己的代码，与生成更好的任务程序有什么区别？ | 对照[自身源码](#selfcode)与[目标任务程序](#program)：前者改变执行或改进系统，后者改变任务解；是否构成递归自改进还需检查后续改进过程。 |
| 找到一种方法后，如何判断结论有多可靠？ | 先读条目的源码／资料发现和核查边界，再追溯原始来源；[核查方法](#coverage)与[评测资料](#evaluations)说明分类证据和效果证据的区别。 |

## 阅读导航

- [分类方法与 RSI 收录边界](#taxonomy-method)
- [分类判定指南：提示、记忆、技能与递归性的区别](docs/CLASSIFICATION_GUIDE.md)
- [覆盖与核查方法](#coverage)
- [九类修改对象及其含义](#taxonomy)
- [方法总览与证据状态](#overview)
- [哪些方法接近递归自改进](#recursive-boundary)
- [评测、验证与风险资料](#evaluations)
- [如何引用](#citation) · [贡献与纠错](CONTRIBUTING.md)

<a id="taxonomy-method"></a>
## 分类方法与 RSI 收录边界

**本索引首先回答“系统实际改变了什么”。** 这是便于比较实现机制的分类视角，不是统一的 RSI 定义、能力排名或完整性声明。九类目录也不是从低到高的能力等级。

- **分类单位是方法及被核查的实现路径。** 一个框架可以包含多个优化器；对其中一个优化器的判断不能扩展到整个框架。
- **主要修改对象决定主分类。** 一个方法同时修改多种资产时，保留一个主分类，并在条目中说明其他对象；训练阶段与运行阶段分别判断。
- **自改进不自动等于递归自改进。** 修改提示词、积累技能、演化任务程序都纳入相关技术范围。判断递归性还需要检查改进器是否被修改，以及修改后的改进器是否参与后续改进；代码可自修改本身不能证明持续能力提升。
- **分类证据与效果证据分开。** 源码写回位置可以支持“修改对象”的判断，但不能单独证明性能提升、跨任务泛化或无退化。

反馈来源、优化发生阶段、是否训练权重、评测闭环是补充比较维度，不与修改对象混为同一分类轴。具体结论以各条目的核查边界和原始资料为准。

<a id="coverage"></a>

## 覆盖与核查方法

- 收录 **83 个方法条目、38 个评测与背景条目**，另列 **22 个相关方法与 2 篇实践文章**。
- 同一仓库中的不同方法分开说明，仓库数量不与方法数量混算。
- 对可定位实现，读取固定提交下的关键函数、编辑/写回位置、训练入口或候选执行代码。下文的“源码核查”表示关键静态路径检查，**不是完整代码审计或实验复现**。
- 只下载/阅读源码，没有安装项目、执行其 agent、训练模型或复现性能。目录存在、README 宣称开源、发布模型权重，都不等于完整训练与搜索源码已公开。
- 无法确认作者实现的条目保留论文层分类，写明“未核验”；这表示此次调查的结果，不断言世界上没有任何代码。
- 单个方法可能修改多个对象。按主要部署/优化产物放入一组，正文保留其他对象；训练时变化和运行时变化分开记录。

<a id="taxonomy"></a>
## 修改对象的工程含义

| 类别 | 真正变化的资产 | 常见落盘形式 | 不应混淆的对象 |
| --- | --- | --- | --- |
| 提示词、指令与示例 | 指令、示例、文本参数 | prompt、配置中的字符串 | 语言“梯度”不必然更新 LLM 权重 |
| 上下文、经验与流程记忆 | 经验规则、反思、流程描述、检索条目 | JSON、文本、向量库 | 工作流记忆不一定是可执行工作流 |
| 技能文件、可执行技能与工具库 | 技能说明或可复用函数/API | SKILL.md、Python/JS、工具 schema | 文本 skill 和可执行 skill 需要分别标记 |
| 工作流、模块组合与图/控制器参数 | 控制流、节点、拓扑、模块组合、路由参数 | graph.py、DAG、控制器 checkpoint | 图参数不是基础 LLM 权重 |
| 运行时 hooks、动作校验与干预 | 生命周期中实际执行的干预函数 | Python hook、patch JSON | 自动生成提示只属于 hook 的一种作用 |
| agent / harness / 优化器自身源码 | agent、harness，或改进器实现 | Git diff、函数替换、版本提交 | 修改任务解不等于修改自己 |
| 目标任务程序与算法 | 被求解任务的算法/实现 | 函数、脚本、计算内核 | 程序演化不必然构成递归自改进 |
| 模型权重或与权重联合的更新 | 模型权重，以及与权重训练联合的代码／数据更新 | checkpoint、adapter、训练数据 | 图/控制器参数归入工作流类；须说明训练的是哪个模型 |
| 研究产物、实验代码与合成数据 | 假设、实验、论文、题目/数据 | 代码、报告、数据集 | 完成科研闭环不等于重写科研 agent |

RSI 在此指 Recursive Self-Improvement。提示词优化、技能积累、自动 agent 设计都有参考价值，但不能一概当作“优化器自身也越来越强”的递归闭环。

<a id="overview"></a>
## 项目总览

“类别”与上表及下文分类标题使用同一套名称；“具体修改对象”说明实际变化的资产。一个项目可以涉及多个对象，此处按主要产物归类，其他变化保留在后两列及项目详情中。

| 项目 | 类别 | 具体修改对象 | 权重变化／核查边界 | 证据状态 |
| --- | --- | --- | --- | --- |
| APE | [提示词、指令与示例](#prompt) | 任务指令字符串 | 提示词生成与评测路径不微调目标模型 | 关键源码静态核查 |
| OPRO | [提示词、指令与示例](#prompt) | 自然语言指令候选 | 指令搜索使用模型推理；不是梯度训练 LLM | 关键源码静态核查 |
| EvoPrompt | [提示词、指令与示例](#prompt) | 提示词种群 | 所核查演化流程更新字符串种群 | 关键源码静态核查 |
| Promptbreeder | [提示词、指令与示例](#prompt) | 任务提示词 + 用于修改提示词的 mutation prompt | 所核查第三方实现不训练 LLM | 第三方实现关键源码核查 |
| ProTeGi | [提示词、指令与示例](#prompt) | 任务提示词 | “textual gradient”是语言反馈，不是目标 LLM 参数梯度 | 关键源码静态核查 |
| DSPy | [提示词、指令与示例](#prompt) | 模块指令、signature instructions、few-shot demonstrations | 这里核查的是 MIPROv2；DSPy 也存在其他训练型优化器 | 关键源码静态核查 |
| MIPROv2 | [提示词、指令与示例](#prompt) | 多模块指令和 few-shot 示例的组合 | 核查版本进行候选与贝叶斯搜索，不训练任务 LLM | 关键源码静态核查 |
| TextGrad | [提示词、指令与示例](#prompt) | requires_grad 的文本 Variable，例如提示词、答案或代码字符串 | textual gradient 不等于 LLM 权重梯度 | 关键源码静态核查 |
| GEPA | [提示词、指令与示例](#prompt) | 候选字典中的文本组件；适配器可将其解释为提示词、skill、代码等 | 反思搜索核心不做任务 LLM 的梯度更新 | 关键源码静态核查 |
| Siwah | [提示词、指令与示例](#prompt) | 自动候选可改提示词、工具指导、技能、配置等 harness 数据；另有接收外部补丁的核心源码门禁 | 使用配置的模型推理生成候选，未发现该路径训练模型权重 | 作者源码静态核查；未运行评测 |
| Reflexion | [上下文、经验与流程记忆](#memory) | 反思文本、回合经验上下文 | 所核查路径使用 LLM 推理，不做目标模型训练 | 关键源码静态核查 |
| ExpeL | [上下文、经验与流程记忆](#memory) | 经验规则、历史轨迹与检索示例 | 经验学习路径不更新目标 LLM 权重 | 关键源码静态核查 |
| Dynamic Cheatsheet | [上下文、经验与流程记忆](#memory) | 动态 cheatsheet 文本 | 测试时更新文本记忆，不等于微调 | 关键源码静态核查 |
| ACE | [上下文、经验与流程记忆](#memory) | playbook 的经验条目与元信息 | 所核查 curator 是 API 推理路径 | 关键源码静态核查 |
| ReasoningBank | [上下文、经验与流程记忆](#memory) | 成功／失败中归纳的推理经验 | 核查经验归纳路径使用推理调用 | 关键源码静态核查 |
| Agent Workflow Memory (AWM) | [上下文、经验与流程记忆](#memory) | 自然语言工作流记忆 | 归纳与检索路径不做目标 LLM 训练 | 关键源码静态核查 |
| Memp | [上下文、经验与流程记忆](#memory) | procedural memory 文档：步骤、策略与轨迹摘要 | 核查记忆路径不更新目标 LLM 权重 | 关键源码静态核查 |
| AgentRxiv | [上下文、经验与流程记忆](#memory) | 共享论文库、检索上下文与研究报告 | 已核查共享知识路径，不是 agent 权重训练 | 关键源码静态核查 |
| MCE | [技能文件、可执行技能与工具库](#skills) | 上下文工程 SKILL.md；其执行产生的上下文文件与代码 | 核查路径通过外部 agent 改文件，没有在此训练基础模型 | 关键源码静态核查 |
| Alita | [技能文件、可执行技能与工具库](#skills) | 论文中的动态 MCP 工具代码与复用工具库 | 论文机制层分类；实现未确认 | 论文/说明；核心源码未核验 |
| ALTK-Evolve | [上下文、经验与流程记忆](#memory) | 从轨迹生成并合并 guideline 记忆，按任务检索 | 核查路径不训练模型权重 | 关键源码静态核查；无逐任务不退化保证 |
| S-Code | [上下文、经验与流程记忆](#memory) | 从失败后通过的检查提炼 Experience；可发布共享 Skill | 固定模型与 agent 代码；通过审批或评测控制检索 | 作者集成分支静态核查；有限回归门禁 |
| MixUA | [上下文、经验与流程记忆](#memory) | 从用户与 agent 的交互轨迹中提炼的经验，按用户-agent 对、用户、agent 或全局范围存放 | 论文只更新记忆，不重新训练基础 LLM；作者实现尚未公开 | 论文/说明；核心源码未核验 |
| Voyager | [技能文件、可执行技能与工具库](#skills) | JavaScript 可执行技能、技能描述和检索库 | 此技能积累路径不微调 LLM | 关键源码静态核查 |
| SkillWeaver | [技能文件、可执行技能与工具库](#skills) | 网页操作的 Python/API 技能函数与知识库 | 核查探索/存储路径通过推理生成代码 | 关键源码静态核查 |
| CORAL | [技能文件、可执行技能与工具库](#skills) | 研究尝试代码、共享 notes 与可复用 skill 目录 | 核查技能共享不意味着 LLM 权重更新 | 关键源码静态核查 |
| gskill | [技能文件、可执行技能与工具库](#skills) | 技能说明文本 best_skills.txt，可注入提示词/skill 文件 | GEPA 搜索文本，不是对目标 coding agent 微调 | 关键源码静态核查 |
| SkillHone | [技能文件、可执行技能与工具库](#skills) | 完整技能包与测试；另保存决策历史 | 外部编辑器推理；核查路径不训练模型权重 | 关键源码静态核查（2026-10-10） |
| skill-up / skill-upper | [技能文件、可执行技能与工具库](#skills) | SKILL.md、支持文件与评测用例 | 外部 Agent 编辑；所核查路径不训练模型权重 | 关键源码静态核查 (2026-10-11) |
| SkillAdam | [技能文件、可执行技能与工具库](#skills) | 单个 SKILL.md；另维护优化记忆和修订预算 | 模型推理编辑文本；不是 Adam 训练模型权重 | 关键源码静态核查 (2026-10-12) |
| EviSkill | [技能文件、可执行技能与工具库](#skills) | Markdown 技能；辅助证据卡与暂存编辑账本 | 推理编辑技能；行动与编辑模型均不更新权重 | 关键源码静态核查；许可证未确认 (2026-10-14) |
| Cortex | [技能文件、可执行技能与工具库](#skills) | SKILL.md 与文本规则；另调整加载范围 | 模型推理，不训练权重；重复对照与单任务回归门禁 | 关键源码静态核查 (2026-10-17) |
| EvoSkill v2 | [技能文件、可执行技能与工具库](#skills) | SKILL.md 与可选脚本；持久 evolver 会话和版本绑定轨迹 | 不训练模型权重 | 关键源码静态核查；无分数拒绝门禁 |
| The Trinity | [技能文件、可执行技能与工具库](#skills) | 版本化能力模块：提示词与 JavaScript 函数；附评测前文本技能 | 所核查路径不训练模型权重 | 关键源码静态核查；本地更新无性能拒绝门禁 |
| SkillOpt | [技能文件、可执行技能与工具库](#skills) | 对单份技能文档增删替换；保存最佳版本 | 执行模型和优化器模型均不更新权重 | 作者源码静态核查；按整体验证分数接受 |
| Hermit（ASPIRE 适配） | [技能文件、可执行技能与工具库](#skills) | 共享机器人技能库中的 Markdown 条目；Evolver 按提案和验证结果更新 | 第三方 ASPIRE 适配；示例用 Codex/GLM 5.3 Flash 推理，不训练模型权重 | 固定提交源码静态核查；未复现实验 |
| Hermes Agent | [技能文件、可执行技能与工具库](#skills) | Agent 创建／修订的 SKILL.md 与配套文件；curator 管理使用记录、状态与可恢复归档 | 面向用户提供的模型做推理；技能学习／curator 路径不训练模型权重 | 官方源码静态核查（v0.23.1）；无功能回归实验 |
| yoyo-evolve | [技能文件、可执行技能与工具库](#skills) | 自建 SKILL.md 的修订、创建和退役，及技能日志 | 模型推理编辑文件，未发现权重训练 | 作者源码静态核查；未运行实验 |
| ADAS / Meta Agent Search | [工作流、模块组合与图/控制器参数](#workflow) | 新 agent 的 forward() 实现代码 | 所核查 Meta Agent Search 调用固定模型生成代码 | 关键源码静态核查 |
| AFlow | [工作流、模块组合与图/控制器参数](#workflow) | 工作流 graph.py 与节点提示词 | 工作流搜索路径不微调目标 LLM | 关键源码静态核查 |
| GPTSwarm | [工作流、模块组合与图/控制器参数](#workflow) | 节点提示词 + 边连接概率/图参数 | 会梯度更新图结构参数；不等于更新基础 LLM 权重 | 关键源码静态核查 |
| AgentSquare | [工作流、模块组合与图/控制器参数](#workflow) | 规划、推理、记忆、工具使用模块的代码与组合 | 核查搜索通过推理生成候选模块 | 关键源码静态核查 |
| MaAS | [工作流、模块组合与图/控制器参数](#workflow) | 按 query 选择架构的 controller 参数及 agentic operators | 训练控制器/架构分布参数；不是基础任务 LLM 的权重 | 关键源码静态核查 |
| MASS | [工作流、模块组合与图/控制器参数](#workflow) | 局部/全局提示词 + 多 agent 拓扑 | 论文描述联合搜索；此次未定位作者实现 | 论文/说明；核心源码未核验 |
| EvoAgent | [工作流、模块组合与图/控制器参数](#workflow) | agent 的角色/功能配置、提示词及种群组合 | 所核查示例通过推理生成 agent 配置 | 关键源码静态核查 |
| Agent Symbolic Learning | [工作流、模块组合与图/控制器参数](#workflow) | 节点提示词、SOP/工作流、toolkit 的符号配置 | 语言反馈优化符号组件，不是自动训练基础 LLM | 关键源码静态核查 |
| AutoHarness | [运行时 hooks、动作校验与干预](#hooks) | 按环境生成的动作合法性检查函数，或直接动作策略代码 | 论文是 harness 合成；未来蒸馏基础模型属于后续方向 | 论文/说明；核心源码未核验 |
| Harness-R1 | [运行时 hooks、动作校验与干预](#hooks) | Python 生命周期 hooks | 训练工程师模型 SFT/GRPO；同阶段目标 agent 冻结 | 关键源码静态核查 |
| STOP | [agent / harness / 优化器自身源码](#selfcode) | improve_algorithm 优化器本身的源码 | 递归代码改进，模型推理权重保持在外部 | 关键源码静态核查 |
| Gödel Agent | [agent / harness / 优化器自身源码](#selfcode) | 运行时 Python 函数、类或模块逻辑 | 核查自修改路径不训练 LLM | 关键源码静态核查 |
| Darwin Gödel Machine (DGM) | [agent / harness / 优化器自身源码](#selfcode) | 编码 agent 的自身源码与工具/控制逻辑 | 核查自改进路径修改代码，不进行基础 LLM 训练 | 关键源码静态核查 |
| SICA | [agent / harness / 优化器自身源码](#selfcode) | 当前编码 agent 的代码库 | 核查循环选择 agent 版本后执行代码改进与评测 | 关键源码静态核查 |
| Meta-Harness | [agent / harness / 优化器自身源码](#selfcode) | 围绕固定模型的 harness 源码：上下文、检索、执行流程等 | 所核查例子保持 base model，搜索包装代码 | 关键源码静态核查 |
| Self-Harness | [agent / harness / 优化器自身源码](#selfcode) | repo_baseline.py 暴露的提示词、skills、子 agent、运行时恢复等组件 | 公开说明保持模型和评测器固定 | 关键源码静态核查 |
| Hyperagents | [agent / harness / 优化器自身源码](#selfcode) | 任务 agent 和 meta-agent 的代码库 | 所核查路径通过模型工具调用改代码 | 关键源码静态核查 |
| Ouroboros | [agent / harness / 优化器自身源码](#selfcode) | agent 核心源码及经过 review 的后继版本 | 核查演化机制是代码/提交更新 | 关键源码静态核查 |
| Harness² | [agent / harness / 优化器自身源码](#selfcode) | 受限 harness 组件树：指令、skills/脚本、子 agent、hooks/plugins，并积累经验 | 推理时编辑组件；不训练目标模型或改进器权重 | 关键源码静态核查；baseline 不在最终选择池 |
| AnyRSI (原 OpenRSI) | [agent / harness / 优化器自身源码](#selfcode) | 可版本化的 agent harness 代码；可选联动提示词、记忆、可执行技能与目标模型 checkpoint | 提案器可改 harness；权重训练是独立可选组件；gate/guard/评测划分不参与演化 | 官方源码静态核查（固定提交）；未复现近期实验 |
| AntOmniEvo (Terminus-KIRA) | [agent / harness / 优化器自身源码](#selfcode) | Terminus-KIRA 的 agent 源码，并联修改技能/脚本 | 模型推理编辑文件，不训练权重 | 关键源码静态核查；分类限定示例路径 |
| AlphaEvolve | [目标任务程序与算法](#program) | 问题求解算法/程序，例如数学构造和计算内核 | 原方法主要搜索程序；没有在此确认基础 LLM 训练 | 论文/说明；核心源码未核验 |
| FunSearch | [目标任务程序与算法](#program) | 指定待演化函数的程序体 | 核查开源核心使用 LLM 采样与程序评分 | 关键源码静态核查 |
| ShinkaEvolve | [目标任务程序与算法](#program) | 目标程序代码；可选演化 mutation/system prompt | 程序演化核心不等于基础 LLM 训练 | 关键源码静态核查 |
| ThetaEvolve | [目标任务程序与算法](#program) | 目标程序及程序生成策略 | 有演化 + RL 训练方向；具体训练参数需按配置确认 | 关键源码静态核查 |
| ELM | [目标任务程序与算法](#program) | 程序种群、代码 diff；论文另有用演化数据训练模型的阶段 | 搜索实现与论文后续训练阶段分开看 | 关键源码静态核查 |
| OpenEvolve | [目标任务程序与算法](#program) | 待优化程序源码及候选种群 | 核查核心通过 LLM 产生代码变体，不训练基础 LLM | 关键源码静态核查 |
| TimeRSI | [目标任务程序与算法](#program) | 预测程序与辅助代码；另维护路由/混合配置 | TimesFM 与编码模型冻结；辅助 CPU 专家可拟合历史数据 | 关键源码静态核查 (2026-10-16) |
| MemAct | [模型权重或与权重联合的更新](#weights) | 训练后的记忆管理策略；运行时消息/工作记忆 | 训练 actor 权重；运行时还删改上下文 | 关键源码静态核查 |
| ScoreFlow | [模型权重或与权重联合的更新](#weights) | 工作流生成模型的权重；生成的流程代码 | DPO 训练生成器，不能只归为无权重的 workflow search | 关键源码静态核查 |
| FlowReasoner | [模型权重或与权重联合的更新](#weights) | query-level 工作流生成模型；输出的工作流 | 作者描述 SFT + RL 更新 meta-agent；训练实现未在本次关键文件中确认 | 运行源码核查；训练部分仅资料确认 |
| SIA | [模型权重或与权重联合的更新](#weights) | harness/目标 agent 代码 + 可选 RL 权重更新流程 | harness 与 weights 两种模式，不能说每一轮都会同时改两者 | 关键源码静态核查 |
| G-Skill | [模型权重或与权重联合的更新](#weights) | 持久状态转移图派生的 Task/Step Skills + RL policy 权重 | 同时演化技能图并用 GRPO/GraphGPO 训练执行模型 | 作者源码静态核查 (2026-12-22)；无旧任务零退化保证 |
| SEAL | [模型权重或与权重联合的更新](#weights) | 自生成的训练数据/更新配置；适应后的模型权重 | 内循环适应模型，外循环学习 self-edit 生成策略 | 关键源码静态核查 |
| CycleResearcher | [模型权重或与权重联合的更新](#weights) | 研究论文生成模型/评审模型的权重；运行时论文文本 | 论文涉及训练；公开核查入口主要是模型加载与推理 | 运行源码核查；训练部分仅资料确认 |
| Self-HPO | [模型权重或与权重联合的更新](#weights) | agent.py 中的运行时机制与策略模型权重 | 同一策略提出 harness 修改，再通过 GRPO 训练 | 关键源码静态核查；允许部分任务退化 |
| TinyAstral | [模型权重或与权重联合的更新](#weights) | teacher harness 演化后蒸馏 0.8B–4B student | 演化时冻结 Qwen3.8-Flash-Next teacher；随后全参数微调 Qwen3.5 student（视觉塔／对齐器冻结） | 固定提交源码核查 (2026-11-09) |
| Sage Evolve | [模型权重或与权重联合的更新](#weights) | 训练 checkpoint、实验树与记忆、评测题库和执行策略技能 | 执行模型经 SFT 后训练；评测侧依据黑盒汇总反馈独立扩展 | 作者源码静态核查 (2026-12-23)；跨版收益不构成逐任务零退化保证 |
| The AI Scientist-v2 | [研究产物、实验代码与合成数据](#research) | 实验实现代码、实验树节点、结果与论文产物 | 实验中可能训练研究对象，不等于训练 scientist agent | 关键源码静态核查 |
| Dolphin | [研究产物、实验代码与合成数据](#research) | 研究想法、实验实现、反馈记录 | 实验模型训练与 Dolphin agent 自身训练分开 | 关键源码静态核查 |
| NovelSeek / InternAgent | [研究产物、实验代码与合成数据](#research) | 研究计划、实验代码、历史 idea/经验 | 实验任务可能训练模型，不能推断基础 agent 每轮微调 | 关键源码静态核查 |
| AI co-scientist | [研究产物、实验代码与合成数据](#research) | 研究假设、评议和排序后的候选 | 论文机制层分类；未确认作者核心实现 | 论文/说明；核心源码未核验 |
| AIDE | [研究产物、实验代码与合成数据](#research) | 任务解的 ML 实验脚本及搜索树 | 训练被研究的模型，不等于训练 AIDE agent | 关键源码静态核查 |
| Autodata | [研究产物、实验代码与合成数据](#research) | 合成任务/题目/rubric；外循环还可改数据生成 harness | 官方说明还包含用生成数据训练下游模型 | 官方资料核查；未核验核心实现 |
| ResearchAgent | [研究产物、实验代码与合成数据](#research) | 研究问题、方法与实验设计文本 | 核查 pipeline 调用模型生成和评议，不训练 LLM | 关键源码静态核查 |

## 按修改对象展开

[提示词、指令与示例](#prompt) · [上下文、经验与流程记忆](#memory) · [技能文件、可执行技能与工具库](#skills) · [工作流、模块组合与图/控制器参数](#workflow) · [运行时 hooks、动作校验与干预](#hooks) · [agent / harness / 优化器自身源码](#selfcode) · [目标任务程序与算法](#program) · [模型权重或与权重联合的更新](#weights) · [研究产物、实验代码与合成数据](#research)

<a id="prompt"></a>

### 提示词、指令与示例

#### APE

[论文／原始说明](https://arxiv.org/abs/2211.01910) · [公开仓库](https://github.com/keirp/automatic_prompt_engineer) · [核查入口：automatic_prompt_engineer/ape.py](https://github.com/keirp/automatic_prompt_engineer/blob/eac521c79a78965245ce7745dcc9f6b0792c7ec7/automatic_prompt_engineer/ape.py)

- **主要修改**：任务指令字符串。
- **权重边界**：提示词生成与评测路径不微调目标模型。
- **源码／资料发现**：ape.py 调用 generate_prompts，再评测候选指令。
- **证据状态**：关键源码静态核查；未运行实验。

#### OPRO

[论文／原始说明](https://arxiv.org/abs/2309.03409) · [公开仓库](https://github.com/google-deepmind/opro) · [核查入口：opro/optimization/optimize_instructions.py](https://github.com/google-deepmind/opro/blob/a76bdce2cbf6d4a0d1e570a6fcfe17be9c2abdd7/opro/optimization/optimize_instructions.py)

- **主要修改**：自然语言指令候选。
- **权重边界**：指令搜索使用模型推理；不是梯度训练 LLM。
- **源码／资料发现**：optimize_instructions.py 配置 scorer/optimizer 模型与指令搜索；同仓库也有数值优化例子，此分类针对 prompt 方法。
- **证据状态**：关键源码静态核查；未运行实验。

#### EvoPrompt

[论文／原始说明](https://arxiv.org/abs/2309.08532) · [公开仓库](https://github.com/beeevita/EvoPrompt) · [核查入口：evoluter.py](https://github.com/beeevita/EvoPrompt/blob/94caff336555df99acc5c338c7930c40cc550ad9/evoluter.py)

- **主要修改**：提示词种群。
- **权重边界**：所核查演化流程更新字符串种群。
- **源码／资料发现**：evoluter.py 生成 new_pop，经评测后替换或筛选 population。
- **证据状态**：关键源码静态核查；未运行实验。

#### Promptbreeder

[论文／原始说明](https://arxiv.org/abs/2309.16797) · [公开仓库](https://github.com/dylski/promptbreeder) · [核查入口：mutator.py](https://github.com/dylski/promptbreeder/blob/e707e1e71fa89c27c26728b1af44836d700214d9/mutator.py)

- **主要修改**：任务提示词 + 用于修改提示词的 mutation prompt。
- **权重边界**：所核查第三方实现不训练 LLM。
- **源码／资料发现**：mutator.py 同时接收 current_task_prompt/current_mutation_prompt，包含 hypermutation；这是第三方最小复现，不是作者代码。
- **证据状态**：第三方实现关键源码核查；未运行实验。

#### ProTeGi

[论文／原始说明](https://arxiv.org/abs/2305.03495) · [公开仓库](https://github.com/microsoft/LMOps) · [核查入口：prompt_optimization/optimizers.py](https://github.com/microsoft/LMOps/blob/6f53ef41c951de0962bbf27fe3f5819eabc8ce0e/prompt_optimization/optimizers.py)

- **主要修改**：任务提示词。
- **权重边界**：“textual gradient”是语言反馈，不是目标 LLM 参数梯度。
- **源码／资料发现**：prompt_optimization/optimizers.py 根据错误反馈扩展 new_prompts；main.py 对候选做搜索与评测。
- **证据状态**：关键源码静态核查；未运行实验。

#### DSPy

[论文／原始说明](https://arxiv.org/abs/2310.03714) · [公开仓库](https://github.com/stanfordnlp/dspy) · [核查入口：dspy/teleprompt/mipro_optimizer_v2.py](https://github.com/stanfordnlp/dspy/blob/bc8af7ed3d5ee0b892211e5c03274396442a413c/dspy/teleprompt/mipro_optimizer_v2.py)

- **主要修改**：模块指令、signature instructions、few-shot demonstrations。
- **权重边界**：这里核查的是 MIPROv2；DSPy 也存在其他训练型优化器。
- **源码／资料发现**：编译器给 predictor 设置指令和 demos。不能把一个优化器的行为扩展到整个 DSPy 框架。
- **证据状态**：关键源码静态核查；未运行实验。

#### MIPROv2

[论文／原始说明](https://arxiv.org/abs/2406.11695) · [公开仓库](https://github.com/stanfordnlp/dspy) · [核查入口：dspy/teleprompt/mipro_optimizer_v2.py](https://github.com/stanfordnlp/dspy/blob/bc8af7ed3d5ee0b892211e5c03274396442a413c/dspy/teleprompt/mipro_optimizer_v2.py)

- **主要修改**：多模块指令和 few-shot 示例的组合。
- **权重边界**：核查版本进行候选与贝叶斯搜索，不训练任务 LLM。
- **源码／资料发现**：_optimize_prompt_parameters() 搜索 instruction/demo 索引，给 predictor.demos 赋值。与 DSPy 共用仓库。
- **证据状态**：关键源码静态核查；未运行实验。

#### TextGrad

[论文／原始说明](https://arxiv.org/abs/2406.07496) · [公开仓库](https://github.com/zou-group/textgrad) · [核查入口：textgrad/optimizer/optimizer.py](https://github.com/zou-group/textgrad/blob/75e912e210864b61999781778cdf756d4468120f/textgrad/optimizer/optimizer.py)

- **主要修改**：requires_grad 的文本 Variable，例如提示词、答案或代码字符串。
- **权重边界**：textual gradient 不等于 LLM 权重梯度。
- **源码／资料发现**：TextualGradientDescent.step() 生成 new_value，调用 parameter.set_value(new_value)。修改对象由调用者提供的 Variable 决定。
- **证据状态**：关键源码静态核查；未运行实验。

#### GEPA

[论文／原始说明](https://arxiv.org/abs/2507.19457) · [公开仓库](https://github.com/gepa-ai/gepa) · [核查入口：src/gepa/proposer/reflective_mutation/reflective_mutation.py](https://github.com/gepa-ai/gepa/blob/fb1ed589fd83372caef499cffc2c73173d3b096b/src/gepa/proposer/reflective_mutation/reflective_mutation.py)

- **主要修改**：候选字典中的文本组件；适配器可将其解释为提示词、skill、代码等。
- **权重边界**：反思搜索核心不做任务 LLM 的梯度更新。
- **源码／资料发现**：ReflectiveMutationProposer 建立反思数据并调用 propose_new_texts/custom proposer。实际可编辑对象由 adapter 定义。
- **证据状态**：关键源码静态核查；未运行实验。

#### Siwah

[作者仓库](https://github.com/zidanmubarak/siwah) · [演化说明](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/docs/EVOLUTION.md) · [候选生成](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/adapt/proposer.py) · [演化循环](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/evolution.py) · [门禁](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/gate.py) · [核心补丁门禁](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/level2.py)

- **主要修改**：模型提出 Level 0/1 的 harness 文件内容，允许范围包括提示词、工具指导、技能、配置等。Level 2 可接收外部提供的核心代码补丁，需经过隔离工作树与检查。此路径不能证明模型自主生成核心补丁。
- **权重边界**：候选生成使用配置的模型推理，核查路径未训练模型权重。固定提交为 1.7.0 发布版本。
- **泛化与回归**：门禁比较 golden 集通过率，提供 heldout 指标时检查容忍范围内的非劣性，并检查成本和增益。守护进程的 Level 0/1 canary 可在指标超阈值时回滚，headless 与 Level 2 不进入该监控。聚合门禁允许部分任务退化。未运行实验，未验证跨场景收益或逐任务不退化。

<a id="memory"></a>

### 上下文、经验与流程记忆

#### Reflexion

[论文／原始说明](https://arxiv.org/abs/2303.11366) · [公开仓库](https://github.com/noahshinn/reflexion) · [核查入口：hotpotqa_runs/agents.py](https://github.com/noahshinn/reflexion/blob/218cf0ef1df84b05ce379dd4a8e47f17766733a0/hotpotqa_runs/agents.py)

- **主要修改**：反思文本、回合经验上下文。
- **权重边界**：所核查路径使用 LLM 推理，不做目标模型训练。
- **源码／资料发现**：reflect() 更新 reflections，并把 reflections_str 放入下一次提示。
- **证据状态**：关键源码静态核查；未运行实验。

#### ExpeL

[论文／原始说明](https://arxiv.org/abs/2308.10144) · [公开仓库](https://github.com/LeapLabTHU/ExpeL) · [核查入口：agent/expel.py](https://github.com/LeapLabTHU/ExpeL/blob/e41ec9a24823e7b560c561ab191441b56d9bcefc/agent/expel.py)

- **主要修改**：经验规则、历史轨迹与检索示例。
- **权重边界**：经验学习路径不更新目标 LLM 权重。
- **源码／资料发现**：ExpelAgent 保存成功/失败轨迹；规则处理函数增删规则并按计数筛选。
- **证据状态**：关键源码静态核查；未运行实验。

#### Dynamic Cheatsheet

[论文／原始说明](https://arxiv.org/abs/2504.07952) · [公开仓库](https://github.com/suzgunmirac/dynamic-cheatsheet) · [核查入口：dynamic_cheatsheet/language_model.py](https://github.com/suzgunmirac/dynamic-cheatsheet/blob/5cfe3c37e8e52b1d858d0f3df46e7f17c50991b9/dynamic_cheatsheet/language_model.py)

- **主要修改**：动态 cheatsheet 文本。
- **权重边界**：测试时更新文本记忆，不等于微调。
- **源码／资料发现**：language_model.py 生成 new_cheatsheet；下一轮把它作为 previous cheatsheet 输入。
- **证据状态**：关键源码静态核查；未运行实验。

#### ACE

[论文／原始说明](https://arxiv.org/abs/2510.04618) · [公开仓库](https://github.com/ace-agent/ace) · [核查入口：ace/core/curator.py](https://github.com/ace-agent/ace/blob/82709de050e1db6e6ef2f07bcb0393560b94992a/ace/core/curator.py)

- **主要修改**：playbook 的经验条目与元信息。
- **权重边界**：所核查 curator 是 API 推理路径。
- **源码／资料发现**：curator.py 产生结构化 operations；核查版本注释明确 ADD 支持较完整，其他操作可能未完全支持，不能把论文所有操作视为实现完备。
- **证据状态**：关键源码静态核查；未运行实验。

#### ReasoningBank

[论文／原始说明](https://arxiv.org/abs/2509.25140) · [公开仓库](https://github.com/google-research/reasoning-bank) · [核查入口：WebArena/induce_memory.py](https://github.com/google-research/reasoning-bank/blob/ed80611788292ea739f1effd31f16c53823b8a0d/WebArena/induce_memory.py)

- **主要修改**：成功／失败中归纳的推理经验。
- **权重边界**：核查经验归纳路径使用推理调用。
- **源码／资料发现**：induce_memory.py 按成功/失败选择不同提示，生成 memory item；memory_management.py 负责检索。
- **证据状态**：关键源码静态核查；未运行实验。

#### Agent Workflow Memory (AWM)

[论文／原始说明](https://arxiv.org/abs/2409.07429) · [公开仓库](https://github.com/zorazrw/agent-workflow-memory) · [核查入口：mind2web/online_induction.py](https://github.com/zorazrw/agent-workflow-memory/blob/8c0ff8cd11d648c8fceb99e4e42f37e3b75381b1/mind2web/online_induction.py)

- **主要修改**：自然语言工作流记忆。
- **权重边界**：归纳与检索路径不做目标 LLM 训练。
- **源码／资料发现**：online_induction.py 从经历归纳工作流并写入文件；此处的 workflow 是记忆内容，不是执行图源码重写。
- **证据状态**：关键源码静态核查；未运行实验。

#### Memp

[论文／原始说明](https://arxiv.org/abs/2508.06433) · [公开仓库](https://github.com/zjunlp/MemP) · [核查入口：ProcedureMem/memory.py](https://github.com/zjunlp/MemP/blob/3066a1b280a39c7433ae37d9a745861903a5d3c4/ProcedureMem/memory.py)

- **主要修改**：procedural memory 文档：步骤、策略与轨迹摘要。
- **权重边界**：核查记忆路径不更新目标 LLM 权重。
- **源码／资料发现**：ProcedureMem/memory.py 提供 build/retrieve/update，并删除、补充和保存文档。脚本式流程描述不应自动认作可执行 skill。
- **证据状态**：关键源码静态核查；未运行实验。

#### AgentRxiv

[论文／原始说明](https://arxiv.org/abs/2503.18102) · [公开仓库](https://github.com/SamuelSchmidgall/AgentLaboratory) · [核查入口：ai_lab_repo.py](https://github.com/SamuelSchmidgall/AgentLaboratory/blob/d9017d90e329112d2a80b7712f37ee9094d2cd27/ai_lab_repo.py)

- **主要修改**：共享论文库、检索上下文与研究报告。
- **权重边界**：已核查共享知识路径，不是 agent 权重训练。
- **源码／资料发现**：官方站 Code 链接指向 AgentLaboratory；ai_lab_repo.py 的 AgentRxiv 类搜索共享报告，并把研究 PDF 写入 uploads。
- **证据状态**：关键源码静态核查；未运行实验。

#### ALTK-Evolve

[Official description / repository](https://github.com/AgentToolkit/altk-evolve) · [altk_evolve/llm/guidelines/guidelines.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/llm/guidelines/guidelines.py) · [altk_evolve/processing/manager.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/processing/manager.py) · [altk_evolve/frontend/client/evolve_client.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/frontend/client/evolve_client.py) · [altk_evolve/llm/guidelines/retrieval.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/llm/guidelines/retrieval.py)

- **主要修改对象**：上下文、经验与流程记忆。核查范围是轨迹生成、持久化、合并和检索 guideline 的路径：更新带触发条件、步骤和来源信息的记忆实体，不是改写 agent 源码或训练模型权重，也不应仅因内容包含步骤就视为可执行 skill。
- **写回与读取**：`generate_guidelines` 从轨迹生成指导；`ProcessingManager.persist` 经 `prepare_updates` / `commit_prepared` 写入，并检查处理 checkpoint 与被替换目标是否变化。`EvolveClient` 合并 guideline，先写入合并结果再尝试删除原记录；删除被拒绝时保留原记录并避免重复合并。`select_guidelines` 按支持次数选常驻指导，再按当前任务相似度检索并去重，供后续上下文使用。
- **工程价值与边界**：可借鉴来源归因、并发写入校验及“常驻 + 按任务检索”的记忆选择。保留/删除保护和重复处理防护属于数据一致性措施，不等于旧任务性能回归测试；核查路径未发现逐任务零退化的接纳条件。官方报告 AppWorld 与 τ²-bench 评测，但不应将平均收益解释为新场景和旧场景都必然改进。
- **来源、活跃度与核查范围**：官方 AgentToolkit 实现；2026-10-23 有合并删除保护修复及失败检查映射的实质提交。2026-10-27 静态核查固定版本以上路径，未运行实验、验证公开性能或审计全部插件。此条目限定 guideline 记忆机制，不概括框架所有处理器。

#### S-Code

[论文](https://arxiv.org/abs/2612.07455) · [作者项目页](https://al2wang.github.io) · [作者仓库](https://github.com/sai-foundation/s-code) · [经验提炼、检索与门禁](https://github.com/sai-foundation/s-code/blob/e2ef6b3dac58a079270b7ce39571a6636cb01eee/crates/daemon/src/lib.rs) · [共享技能门禁](https://github.com/sai-foundation/s-code/blob/72817d99ea89c208cc95e116436e6c1b225ba1f8/crates/daemon/src/skills.rs) · [经验评测协议](https://github.com/sai-foundation/s-code/blob/e2ef6b3dac58a079270b7ce39571a6636cb01eee/tests/benchmarks/harness/evaluate_experience.py)

- **主要修改对象**：上下文、经验与流程记忆。检查失败、编辑后同一检查通过时，提炼候选 Experience；批准后可在同一主体和工作区的后续会话检索。共享 Skill 是额外产物，发布前要求已批准经验，验证后由其他主体使用。
- **实现与权重边界**：核查 `alex/self-evolve-auto-promotion-integration` 与 `alex/population-skill-shop-integration` 两个固定提交的集成分支，默认分支未据此认定包含该功能。经验提炼使用模型推理，检索将经验作为不受信任的上下文；所查路径不训练行动模型或提炼模型权重，也不改写 agent 源码。
- **回归与泛化**：评测门禁检查完整性、总体通过数、单任务严重退化及污染探针；共享技能还要求至少两个不同于发布者的评估者。门禁依赖提交的评测证据，经验也存在手动审批模式。论文报告重复任务收益，迁移到改编任务的收益较小；三个技能中两个获验证、一个被单任务规则拦下。有限样本与允许一定总体差异的门禁不能保证所有旧任务不退化。
- **核查范围**：论文于 2026-12-04 提交；2026-12-18 静态核查上述作者分支，分支提交日期早于论文提交。未运行实验或复现论文结果；未核查整个仓库的所有实现。

#### MixUA

[论文／原始说明](https://arxiv.org/abs/2611.10439)

- **主要修改**：从用户与 agent 的交互轨迹中提炼的经验，按用户-agent 对、用户、agent 或全局范围存放。
- **权重边界**：论文只更新记忆，不重新训练基础 LLM；作者实现尚未公开。
- **源码／资料发现**：论文从相互独立的用户-agent 轨迹中提炼经验，并按经验对谁有用、可能泄露什么来决定存放范围；这里只给论文层分类，不声称源码确认。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

<a id="skills"></a>

### 技能文件、可执行技能与工具库

#### MCE

[论文／原始说明](https://arxiv.org/abs/2601.21557) · [公开仓库](https://github.com/metaevo-ai/meta-context-engineering) · [核查入口：mce/meta_agent.py](https://github.com/metaevo-ai/meta-context-engineering/blob/c4b7a7c2ce3ffc4bf4a74c52d2dd8a9a8fb14c30/mce/meta_agent.py) · [补充源码：mce/base_agent.py](https://github.com/metaevo-ai/meta-context-engineering/blob/c4b7a7c2ce3ffc4bf4a74c52d2dd8a9a8fb14c30/mce/base_agent.py)

- **主要修改**：上下文工程 SKILL.md；其执行产生的上下文文件与代码。
- **权重边界**：核查路径通过外部 agent 改文件，没有在此训练基础模型。
- **源码／资料发现**：meta_agent.py 验证 .claude/skills/learning-context/SKILL.md；base_agent.py 授权在迭代目录读写上下文产物。
- **证据状态**：关键源码静态核查；未运行实验。

#### Alita

[论文／原始说明](https://arxiv.org/abs/2505.20286) · [公开仓库](https://github.com/CharlesQ9/Alita)

- **主要修改**：论文中的动态 MCP 工具代码与复用工具库。
- **权重边界**：论文机制层分类；实现未确认。
- **源码／资料发现**：核查 CharlesQ9/Alita 固定提交只有 README 和图片，没有核心源码；README 的计划发布不能当作已发布。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

#### Voyager

[论文／原始说明](https://arxiv.org/abs/2305.16291) · [公开仓库](https://github.com/MineDojo/Voyager) · [核查入口：voyager/agents/skill.py](https://github.com/MineDojo/Voyager/blob/55e45a880755d0c8c66ca7fb5fe7962ac8974f89/voyager/agents/skill.py)

- **主要修改**：JavaScript 可执行技能、技能描述和检索库。
- **权重边界**：此技能积累路径不微调 LLM。
- **源码／资料发现**：SkillManager.add_new_skill() 保存 code/description，并将描述写入向量库；retrieve_skills() 返回代码。
- **证据状态**：关键源码静态核查；未运行实验。

#### SkillWeaver

[论文／原始说明](https://arxiv.org/abs/2504.07079) · [公开仓库](https://github.com/OSU-NLP-Group/SkillWeaver) · [核查入口：skillweaver/knowledge_base/knowledge_base.py](https://github.com/OSU-NLP-Group/SkillWeaver/blob/f2a63d65d0f6ff46ac30e817cede8797f8f25b97/skillweaver/knowledge_base/knowledge_base.py)

- **主要修改**：网页操作的 Python/API 技能函数与知识库。
- **权重边界**：核查探索/存储路径通过推理生成代码。
- **源码／资料发现**：knowledge_base.py 维护函数、schema 和技能代码；explore.py 组织探索实践。新增函数及其验证与纯文本记忆不同。
- **证据状态**：关键源码静态核查；未运行实验。

#### CORAL

[论文／原始说明](https://arxiv.org/abs/2604.01658) · [公开仓库](https://github.com/Human-Agent-Society/CORAL) · [核查入口：coral/hub/skills.py](https://github.com/Human-Agent-Society/CORAL/blob/0123dfb939b35228cf2c1fde224cd0561e727408/coral/hub/skills.py)

- **主要修改**：研究尝试代码、共享 notes 与可复用 skill 目录。
- **权重边界**：核查技能共享不意味着 LLM 权重更新。
- **源码／资料发现**：coral/hub/skills.py 读取 skill 目录/文件；主要还演化任务程序。共享技能支持存在，不应扩展为已证明自动改写优化器。
- **证据状态**：关键源码静态核查；未运行实验。

#### gskill

[论文／原始说明](https://gepa-ai.github.io/gepa/guides/gskill/) · [公开仓库](https://github.com/gepa-ai/gepa) · [核查入口：src/gepa/gskill/gskill/train_optimize_anything.py](https://github.com/gepa-ai/gepa/blob/fb1ed589fd83372caef499cffc2c73173d3b096b/src/gepa/gskill/gskill/train_optimize_anything.py)

- **主要修改**：技能说明文本 best_skills.txt，可注入提示词/skill 文件。
- **权重边界**：GEPA 搜索文本，不是对目标 coding agent 微调。
- **源码／资料发现**：train_optimize_anything.py 的 proposer 接收 curr_skills 与执行反馈，产生新的 skills 候选。与 GEPA 共用源码仓库。
- **证据状态**：关键源码静态核查；未运行实验。

#### SkillHone

[论文](https://arxiv.org/abs/2606.08671) · [作者仓库](https://github.com/Tencent/SkillHone)

- **主要修改**：完整技能包中的 `SKILL.md`、脚本、参考资料与测试；另保存本地 Issue、PR、Wiki 决策记录。主分类是技能，不是修改 harness 自身源码。
- **权重边界**：所核查修订路径调用外部 DeepSeek Harness 进行推理和文件编辑；未见目标模型或编辑器模型的权重训练。
- **源码发现**：`runIsolatedBenchmarkRepair` 在临时克隆中生成提交，再取回候选分支；`evaluateCandidate` 比较 probe 与可选的 `pr_val`。运行时修复路径在创建本地 PR 前重跑 Issue 关联测试。决策历史支持后续修订理解先前选择，发布由本地合并策略控制。
- **泛化与回归边界**：论文报告多个研究任务上的效果，但本次未复现。benchmark 选择允许 `pr_val` 总分相对基线下降最多 **0.02**，且未配置该基线时不执行此检查；这不是逐旧任务零退化保证。运行时路径仅检查关联测试，空测试列表也可通过，不能视为完整旧场景回归。
- **时效与核查**：论文首发 2026-06-07，v3 为 2026-07-06；代码于 9 月有运行反馈与审计相关更新，固定版本最近提交为 2026-09-20。2026-10-10 静态核查作者实现的关键路径，未执行项目或实验；不将旧论文描述为今日新发布。

固定提交源码：[src/core/benchmark.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/benchmark.ts) · [src/core/harness.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/harness.ts) · [src/cli.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/cli.ts) · [src/core/tracker.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/tracker.ts)

#### skill-up / skill-upper

[Official repository / 官方仓库](https://github.com/alibaba/skill-up)

- **主要修改**：`skill-upper` 的改进流程指导外部 Agent 修改目标 `SKILL.md`、支持文件和评测用例；`skill-up` CLI 负责执行与判分。这里收录的是二者组合的技能改进流程，不是 CLI 自动重写自身。
- **源码发现**：`SKILL.md` Step 8 要求根据失败证据修复技能、补充覆盖，先重跑失败用例再跑全套，且不得削弱有效断言。`evaluator.go` 执行用例与 judge；`aggregation.go` 的多 judge 默认策略为 `all_required`，成员必须全部通过，错误或跳过不算成功。
- **权重边界**：检查到的是外部 Agent 推理、文件编辑与评测调用；未见目标模型、编辑器或 judge 的权重训练入口。
- **泛化与回归证据**：公开自测含保留旧用例字节内容、保留中文预期字面量的脚本检查，可参考其防止“修改测试来过关”的设计。但改进步骤由技能指令驱动，不能据此推断有强制、独立的旧任务发布门槛；未核实跨场景泛化实验，也未运行本项目。
- **时效与核查**：官方工程项目，以仓库说明为原始来源；固定提交为 2026-10-10 的回归语义保护更新，同日此前提交加入单次 Agent 运行的多 judge 评测。2026-10-11 静态核查关键源码；不将此工程流程表述为已验证的严格递归自改进。

[skills/skill-upper/SKILL.md](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/skills/skill-upper/SKILL.md) · [internal/evaluator/evaluator.go](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/internal/evaluator/evaluator.go) · [internal/judge/aggregation.go](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/internal/judge/aggregation.go) · [skills/skill-upper/evals/fixtures/scripts/assert-localized-regressions.sh](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/skills/skill-upper/evals/fixtures/scripts/assert-localized-regressions.sh)

#### SkillAdam

[Paper / 论文](https://arxiv.org/abs/2609.08944) · [Author repository / 作者仓库](https://github.com/ruc-datalab/SkillAdam)

- **主要修改**：核查的产品路径优化一个既有 `SKILL.md`；优化记忆与修订预算是辅助状态，不是模型参数。
- **源码发现**：`workflow.py` 对选定补丁的确切候选及冻结评测计划做验证，门槛通过后更新当前文件；`service.py::_sync_accepted_skill` 检查源文件摘要并原子替换，发现外部编辑则拒绝覆盖。`edit_budget.py` 根据逐用例改进的方差及其 EMA 收缩补丁块预算。
- **权重边界**：所核查流程通过模型推理提出文本修改，没有目标模型或编辑器的权重训练；Adam 是对优化记忆与更新幅度的类比。
- **泛化与回归边界**：`AcceptanceGate` 要求至少一项指标严格改善，并满足所有配置的非退化规则；这些保护规则可为空，且判据比较配置指标，不自动保证每个旧任务不退化。论文报告七个基准上的效果，本次未复现，也不将其解释为跨场景零退化保证。
- **时效与核查**：论文首发 2026-09-08；官方仓库 9 月 26 日有恢复 OfficeQA/LMB 自适应修订预算的实质更新，所固定 HEAD 同日清理历史结果元数据。2026-10-12 静态核查关键源码；产品路径与各基准适配器分开看，未执行实验。

[skilladam/core/acceptance_gate.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/core/acceptance_gate.py) · [skilladam/core/edit_budget.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/core/edit_budget.py) · [skilladam/product/workflow.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/product/workflow.py) · [skilladam/product/service.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/product/service.py)

#### EviSkill

[Paper / 论文](https://arxiv.org/abs/2610.05030) · [Author repository / 作者仓库](https://github.com/Zhouyaner/EviSkill)

- **主要修改对象：技能文件、可执行技能与工具库**，具体是 Markdown 技能文本；辅助维护证据卡片与暂存编辑账本。`MarkdownSkillBank.format_for_prompt()` 将文档提供给行动模型，`_apply_markdown_edits()` 应用文本修改；不是自动改 hooks 或 harness 源码。
- **演化与模型训练：**行动轨迹产生可回放证据，模型提出关联证据的编辑，在对应上下文重执行并判断接受、反思或拒绝；反思后的编辑再次验证。这里的训练轮次是技能演化，行动模型和编辑/裁判模型均通过推理调用，不更新其权重。
- **写回与回归控制：**`working_skill.md` 可包含暂存修订；验证通过才更新 `evolving_skill.md`。全局拒绝后，部分经回放支持的编辑保留供后续轮次探索，并不直接成为最终验证版本。`_selection_gate()` 比较验证集总体成功率；默认 ALFWorld/AppWorld 不接受平局，其他路径可用分数/步数决胜，配置也可允许平局或关闭门禁。总体不退化不等于每个旧任务不退化，更不是新分布保证。
- **收录价值与核查边界：**适合借鉴“编辑—执行证据—回放—验证版本”的追溯链以及探索版本与稳定版本分离。论文报告 ALFWorld、AppWorld、ScienceWorld 实验；本条仅静态核查，没有运行或复现，依赖外部环境与数据。论文发表于 2026-10-04；核查版本有 2026-10-13 的回放验证/跨轮编辑跟踪实质修改，论文日期不是代码首发日期。作者仓库由论文链接确认；核查版本未发现许可证文件，复用前需确认授权。
- **源码核查（2026-10-14，固定提交）：**

[evidence_pipeline.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/evidence_pipeline.py) · [working_branch.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/working_branch.py) · [skill_markdown.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/skill_markdown.py)

#### Cortex

[Paper / 论文](https://arxiv.org/abs/2610.14216) · [Author repository / 作者仓库](https://github.com/samugit83/cortex)

- **主要修改对象：技能文件、可执行技能与工具库。**具体演化文本 `SKILL.md`，同时新增、剪枝或调整文本规则的加载范围。`cmd_promote()` 将候选移动到 `.claude/skills/<name>/`，或把 `RULE.md` 移到 `.claude/rules/<name>.md`。规则属于指令文本；仓库包含 hook 不代表演化对象是 hook，所查循环也不重写改进器源码。
- **闭环与模型：**`/harvest` 保存纠错经验与可回放任务，`/evolve` 提出单个技能/规则，CLI 在沙箱中运行有/无候选的对照，`/prune` 测量移除或替换效果。生成者、执行者和可选 Jev 判断器均使用推理；本流程不训练其权重。数值裁决在 `score.sh`，不是由模型自由决定。
- **回归控制与写回：**确认阶段默认每个任务每组运行 3 次；新增要求有收益、净增至少 2 次通过、候选实际加载。对纳入门禁的任务，成功率下降容忍度默认 0.34，基线全通过的任务须保持全通过；仅因单任务退化失败时还可能复测。未暴露于修改的任务不进入这些门禁。`promote` 默认检查确认/复测的 KEEP（替换为 ACCEPT），但显式 `--force` 可绕过检查。因此这是有限样本、可配置的工程门禁，不是所有旧场景永不退化保证。
- **价值与证据边界：**适合借鉴真实纠错回放、重复对照、加载证据、单任务保护与删除前消融。论文主要证据来自专门构造的仓库；更强模型收益小，真实仓库尝试未得到可学习信号，有害候选实验也未建立识别损害能力。本次仅静态核查，未运行或复现。作者仓库由论文链接确认，MIT 许可；论文 2026-10-09 提交，Git 历史有 2026-10-03 的工具/实验实现发布，最新 2026-10-14 提交仅补论文链接，不能称作当天新增核心功能；提交日期不证明首次公开时间。
- **源码核查（2026-10-17，固定提交）：**

[bin/score.sh](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/score.sh) · [bin/cortex](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/cortex) · [bin/harness.py](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/harness.py) · [commands/evolve.md](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/commands/evolve.md) · [commands/prune.md](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/commands/prune.md)

#### EvoSkill v2

[Paper](https://arxiv.org/abs/2610.25931) · [Author repository (v2)](https://github.com/sentient-agi/EvoSkill/tree/v2) · [src/orchestrator/loop.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/loop.py) · [src/orchestrator/stateful_evolver.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/stateful_evolver.py) · [src/orchestrator/skill_library.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/skill_library.py)

- **主要修改对象**：技能文件、可执行技能与工具库；更新技能目录中的 `SKILL.md` 和可选辅助脚本，不训练 solver 或 evolver 权重。基准适配器在准备阶段生成评测插件；不能把这一准备工作误写为每轮演化 harness。
- **源码发现**：`stateful_evolver.py` 校验持久会话并使用 Claude CLI 的 session/resume 机制，保留跨轮上下文。`skill_library.py` 将历史轨迹绑定到生成它的技能版本和哈希，避免把旧轨迹归因于当前同名技能。`loop.py:_run_promote` 将 staging 复制到 `skills_vN`，拒绝覆盖内容不同的已发布版本；内容一致性检查不是效果回归门禁。
- **泛化与回归边界**：论文比较 SpreadsheetBench v2 和 τ³-bench banking 的留出任务表现；这不证明同一技能库能跨领域迁移。每轮技能均被保留，不根据验证分数拒绝候选；最终评测使用最后一轮，不承诺旧任务不劣化。最值得借鉴的是持久改进会话与版本绑定的轨迹证据；实际部署仍需增加独立旧任务回归集及拒绝/回滚规则。
- **来源、时间与核查范围**：作者实现位于 `v2` 分支，与 `main` 上旧版区分。论文首次提交为 2026-10-19；分支此前已有 2026-08 实现，2026-10-20 提交更新为对应本技术报告的系统，不能称代码首次发布于论文日期。2026-10-21 静态核查上述路径；未运行实验，也未验证所有容器隔离与评测插件。

#### The Trinity

[Paper](https://arxiv.org/abs/2610.36077) · [Author repository](https://github.com/InfRec-Cardinal/The-Trinity) · [runtime.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/runtime.mjs) · [generation.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/generation.mjs) · [engine.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/engine.mjs) · [explorer.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/explorer.mjs) · [evaluation-skills.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/evaluation-skills.mjs)

- **主要修改对象**：技能文件、可执行技能与工具库；核心资产是版本化能力模块的 `prompt` 与 JavaScript `function.source`，覆盖感知、记忆、推理、规划、编排和循环协议。模块通过固定运行时调用；此路径不是改写整个优化器源码，也未训练 Explorer 或生成器模型权重。另有 Creator 环境程序生成及评测前文本技能准备。
- **源码发现**：`runtime.mjs` 校验并执行模块；`generation.mjs` 校验一次一个模块更新、示例和私有 host tests，失败时保留原注册表。`engine.mjs` 在通过这些校验后保存本地模块。`explorer.mjs:performanceDecision` 明确返回 `retained_without_performance_gate`，性能下降也不会据此回滚。父节点模块继承则另用匹配实例上的总成功次数严格提升规则；这不保证每个旧任务不下降。私有测试由适配器提供，缺省可为空。
- **泛化与回归边界**：能力树、选择性继承、冻结版本及执行证据可借鉴。论文包含未见基准评测，但 `evaluation-skills.mjs` 对每个 benchmark/Harness 配对先用五次显式准备试验生成并冻结一个文本 skill，因此不能把评测描述为完全无适配迁移。总成功次数门禁和模块单元测试均不等于全量旧场景回归保证；上线仍需独立回归集与拒绝/回滚规则。
- **来源、时间与核查范围**：作者论文首次提交 2026-10-26，2026-10-30 发布上述代码；2026-10-31 静态核查固定提交。README 的发布计划仍将模拟环境、Harness 与 Router 产物列为待发布，尽管相关框架源码已公开；实际运行还需自行实现环境适配器。这里只确认所列源码行为，未复现论文性能，也未完成沙箱安全审计。

#### SkillOpt

[Paper](https://arxiv.org/abs/2605.23904) · [Microsoft SkillOpt](https://github.com/microsoft/SkillOpt) · [optimizer/skill.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/optimizer/skill.py) · [evaluation/gate.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/evaluation/gate.py) · [engine/trainer.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/engine/trainer.py)

- **修改对象**：优化器根据执行轨迹提出文本补丁，在单份技能文档上增加、删除或替换操作指引。执行模型使用技能解题，优化器模型生成编辑意见；这条离线优化路径不训练两者的权重。替换和删除若找不到目标文本会跳过，并在补丁报告中记录原因。
- **如何决定采用哪个版本**：训练器在选择集上运行候选技能。开启验证检查时，候选分数必须严格高于当前版本；平分也拒绝。训练器分别记录当前版本与历史最佳版本，并写出 `best_skill.md`。关闭检查后，训练器仍记录验证分数，却会直接采用候选版本。
- **泛化与回归**：论文比较技能在不同模型、基准和 harness 上的迁移。代码按选择集的汇总分数接受更新，旧任务上的一次失败可能被其他任务的进步抵消。若某个旧场景必须保持通过，应在采用候选前单独重跑该场景，并让失败阻止采用。
- **核查范围**：论文于 2026 年 5 月发布；作者仓库 11 月 4 日仍有实质代码修复。这里核查的是微软原版的离线训练器、文本补丁和验证决策，不涵盖 sleep 路径或 FlashRSI 的移植；未复现实验。

#### Hermit（ASPIRE 适配）

[原始论文](https://arxiv.org/abs/2607.00272) · [ASPIRE 作者仓库](https://github.com/NVlabs/ASPIRE) · [Hermit 第三方适配仓库](https://github.com/Infini-AI-Lab/hermit) · [适配说明](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/docs/methods/aspire.md) · [技能模板与校验器](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/adapter/templates/aspire/.hermit/adapter.yaml) · [共享技能库](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/adapter/templates/aspire/skills/README.md) · [Evolver 协调器](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/agent/evolver/methods/aspire/COORDINATOR.md) · [Evolver 代码](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/agent/evolver/methods/aspire/evolver.py)

- **主要修改对象**：跨机器人任务共享的 Markdown 技能条目（`skills/*.md`）；协调器根据执行报告提出修订，并只把验证器从技能库与提案中重新解出的条目纳入库。任务 actor 另会生成当前任务的 Code-as-Policy 程序，但持续积累的主要产物是技能库。
- **权重边界与来源**：这是 Hermit 对 ASPIRE 的第三方适配，不是 NVlabs 作者实现的同一套运行代码。检查路径通过 Codex（示例绑定 GLM 5.3 Flash）或 Claude Code 会话进行推理；没有训练 actor、Evolver 或目标模型权重的步骤。
- **泛化与旧任务回归边界**：提案需要在当前任务的 verifier 行上达到至少 4/5 成功；配置另有最终技能库对全部任务重跑的阶段。前者不是全历史任务回归门禁，最终重跑也不等于每次修改都获逐任务接受保证；本次没有运行或复现这些实验。
- **源码／时间核查**：Hermit 固定提交 `bf7a83979fa41ea9b1605ff9c944a5fa06244544`（2026-11-10）新增适配器、技能模板、协调提示和 Robosuite 示例。关键源码静态核查；未运行实验。
- **证据状态**：第三方实现源码核查；无独立性能复现。

#### Hermes Agent

[官方仓库](https://github.com/NousResearch/hermes-agent) · [v0.23.1 发布说明（2026-11-09）](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.1) · [技能写入工具](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/skill_manager_tool.py) · [Curator 生命周期与整合](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/agent/curator.py) · [技能使用／来源记录](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/skill_usage.py) · [备份与回滚](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/agent/curator_backup.py) · [技能系统文档](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/website/docs/user-guide/features/skills.md)

- **主要修改对象**：Agent 管理的 `SKILL.md` 和配套文件。Agent 可将解出的非平凡流程、错误修复和用户纠正沉淀为技能；Curator 依据使用记录将技能标记过时、归档或整合。它会写入技能及生命周期元数据，不改模型权重。
- **安全边界与阶段**：LLM 整合候选只包含 agent-created 技能；bundled 技能不会进入该 LLM 候选集，但启用 `prune_builtins` 时可由确定性闲置策略归档。pinned、锁定及 cron 引用技能受保护。默认按活动时间将技能标记 stale（14 天）或归档（30 天）；Curator 通过可恢复归档管理，不永久删除。LLM 整合可选且默认关闭；开启时先做技能树快照，评审 agent 仅获 `skills` 工具集，变更经过 `skill_manage` 账本。`skills.write_approval` 可将写入暂存供人工批准。
- **模型与评测边界**：使用者配置的 LLM 和可选评审模型通过推理生成／整理技能；所查路径不训练这些模型的权重。代码含格式 linter、活动度策略和备份回滚，但没有技能行为的执行测试或旧任务分数门禁；可恢复归档和人工批准不能替代回归测试。
- **来源、时间与核查范围**：固定官方版本 v0.23.1，发布于 2026-11-09；`agent/curator.py` 于 2026-11-08 仍有 curator 相关实质更新。核查的是技能写入、生命周期和备份关键路径；未运行 agent 或复现实验。项目其余功能不据此一并分类。
- **证据状态**：官方实现关键源码静态核查；无技能效果或回归实验。

#### yoyo-evolve

[作者仓库](https://github.com/yologdev/yoyo-evolve) · [技能演化脚本](https://github.com/yologdev/yoyo-evolve/blob/cbec050cfab6077764e39a96be5eb77284f5de50/scripts/skill_evolve.sh) · [技能演化规则](https://github.com/yologdev/yoyo-evolve/blob/cbec050cfab6077764e39a96be5eb77284f5de50/skills/skill-evolve/SKILL.md)

- **主要修改**：根据技能日志、学习记录和会话日志，模型选择修订、创建或退役技能。脚本检查变更路径和技能来源。核心与第三方技能受到保护。
- **权重边界**：通过模型推理修改技能文件，核查路径未发现权重训练。
- **泛化与回归**：默认累计五次会话并冷却 24 小时后才考虑运行，脚本包含构建和测试检查及越界回退。代码测试不能证明旧任务效果保持；本次未运行实验，也未确认跨任务泛化收益。

<a id="workflow"></a>

### 工作流、模块组合与图/控制器参数

#### ADAS / Meta Agent Search

[论文／原始说明](https://arxiv.org/abs/2408.08435) · [公开仓库](https://github.com/ShengranHu/ADAS) · [核查入口：_mgsm/search.py](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mgsm/search.py)

- **主要修改**：新 agent 的 forward() 实现代码。
- **权重边界**：所核查 Meta Agent Search 调用固定模型生成代码。
- **源码／资料发现**：search.py 编译生成的 forward_str，再把函数装到 AgentSystem.forward 上评测。它搜索 agent 设计，不足以证明优化器自身递归改进。
- **证据状态**：关键源码静态核查；未运行实验。

#### AFlow

[论文／原始说明](https://arxiv.org/abs/2410.10762) · [公开仓库](https://github.com/FoundationAgents/AFlow) · [核查入口：scripts/optimizer.py](https://github.com/FoundationAgents/AFlow/blob/3f457218fc716093fe53f6df8a5d5e6379d66346/scripts/optimizer.py)

- **主要修改**：工作流 graph.py 与节点提示词。
- **权重边界**：工作流搜索路径不微调目标 LLM。
- **源码／资料发现**：optimizer.py 产生、加载并评测不同轮次的 graph；README 提醒独立仓库迁移后的部分 Operator 可能有问题。
- **证据状态**：关键源码静态核查；未运行实验。

#### GPTSwarm

[论文／原始说明](https://arxiv.org/abs/2402.16823) · [公开仓库](https://github.com/metauto-ai/gptswarm) · [核查入口：swarm/optimizer/edge_optimizer/optimization.py](https://github.com/metauto-ai/gptswarm/blob/c23a827f561c934ce21dd950408f7606aa4a8821/swarm/optimizer/edge_optimizer/optimization.py)

- **主要修改**：节点提示词 + 边连接概率/图参数。
- **权重边界**：会梯度更新图结构参数；不等于更新基础 LLM 权重。
- **源码／资料发现**：edge_optimizer/optimization.py 对连接分布执行 loss.backward()/optimizer.step()；node_optimizer 包含提示词优化。
- **证据状态**：关键源码静态核查；未运行实验。

#### AgentSquare

[论文／原始说明](https://arxiv.org/abs/2410.06153) · [公开仓库](https://github.com/tsinghua-fib-lab/AgentSquare) · [核查入口：search/module_evolution.py](https://github.com/tsinghua-fib-lab/AgentSquare/blob/8f5b3fe5d8a32f9b59d20370823bef2a2c86928c/search/module_evolution.py)

- **主要修改**：规划、推理、记忆、工具使用模块的代码与组合。
- **权重边界**：核查搜索通过推理生成候选模块。
- **源码／资料发现**：module_evolution.py 分别生成四类模块并替换 agent 组合中的模块名；tool-use 模块变化不等于真实外部工具实现被重写。
- **证据状态**：关键源码静态核查；未运行实验。

#### MaAS

[论文／原始说明](https://arxiv.org/abs/2502.04180) · [公开仓库](https://github.com/bingreeky/MaAS) · [核查入口：maas/ext/maas/models/controller.py](https://github.com/bingreeky/MaAS/blob/987f3c1bc9a96e844fe090db3791446e3ef0f5c7/maas/ext/maas/models/controller.py)

- **主要修改**：按 query 选择架构的 controller 参数及 agentic operators。
- **权重边界**：训练控制器/架构分布参数；不是基础任务 LLM 的权重。
- **源码／资料发现**：models/controller.py 包含可训练 Linear 编码器；optimizer.py 使用 controller 与 optimizer 采样和评测子网络。
- **证据状态**：关键源码静态核查；未运行实验。

#### MASS

[论文／原始说明](https://arxiv.org/abs/2502.02533)

- **主要修改**：局部/全局提示词 + 多 agent 拓扑。
- **权重边界**：论文描述联合搜索；此次未定位作者实现。
- **源码／资料发现**：原始论文描述分阶段优化提示词和拓扑；这里只给论文层分类，不声称源码确认。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

#### EvoAgent

[论文／原始说明](https://arxiv.org/abs/2406.14228) · [公开仓库](https://github.com/siyuyuan/EvoAgent) · [核查入口：spp/agent_prompt_logic.py](https://github.com/siyuyuan/EvoAgent/blob/fc6d087b119df69466c2372cfcaf588c040aaba8/spp/agent_prompt_logic.py) · [补充源码：spp/llm_evoagent.py](https://github.com/siyuyuan/EvoAgent/blob/fc6d087b119df69466c2372cfcaf588c040aaba8/spp/llm_evoagent.py)

- **主要修改**：agent 的角色/功能配置、提示词及种群组合。
- **权重边界**：所核查示例通过推理生成 agent 配置。
- **源码／资料发现**：agent_prompt_logic.py 的 meta 模板生成专家角色描述，check 模板按贡献和独特性决定 Retain/Discard，multi 模板把描述注入专家提示；llm_evoagent.py 编排调用。不是修改每个 agent 的基础模型权重。
- **证据状态**：关键源码静态核查；未运行实验。

#### Agent Symbolic Learning

[论文／原始说明](https://arxiv.org/abs/2406.18532) · [公开仓库](https://github.com/aiwaves-cn/agents) · [核查入口：src/agents/optimization/sop_optimizer.py](https://github.com/aiwaves-cn/agents/blob/e8c4e3c2d19739d3dff59e577d1c97090cc15f59/src/agents/optimization/sop_optimizer.py)

- **主要修改**：节点提示词、SOP/工作流、toolkit 的符号配置。
- **权重边界**：语言反馈优化符号组件，不是自动训练基础 LLM。
- **源码／资料发现**：optimization 目录有 prompt_optimizer、sop_optimizer、toolkit_optimizer。已核查提示词/SOP 入口；工具优化接口存在不证明所有场景会改工具源码。
- **证据状态**：关键源码静态核查；未运行实验。

<a id="hooks"></a>

### 运行时 hooks、动作校验与干预

#### AutoHarness

[论文／原始说明](https://arxiv.org/abs/2603.03329)

- **主要修改**：按环境生成的动作合法性检查函数，或直接动作策略代码。
- **权重边界**：论文是 harness 合成；未来蒸馏基础模型属于后续方向。
- **源码／资料发现**：补充定位原论文 2603.03329；有函数签名/代码示例，未定位完整作者仓库。不要混用 aiming-lab 等同名 AutoHarness。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

#### Harness-R1

[论文／原始说明](https://arxiv.org/abs/2608.02276) · [公开仓库](https://github.com/DeepExperience/Harness-R1) · [核查入口：code/life-harness/AgentBench/scripts/harness_r1_patch.py](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/code/life-harness/AgentBench/scripts/harness_r1_patch.py) · [补充源码：scripts/train_engineer_sft.sh](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/scripts/train_engineer_sft.sh) · [补充源码：scripts/train_engineer_rl.sh](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/scripts/train_engineer_rl.sh)

- **主要修改**：Python 生命周期 hooks。
- **权重边界**：训练工程师模型 SFT/GRPO；同阶段目标 agent 冻结。
- **源码／资料发现**：harness_r1_patch.py 限定 add_code_hook；CODE_HOOKS 包含 on_init/make_pre_hint/on_before_action/on_post_step；code_runner.py 校验执行。
- **证据状态**：关键源码静态核查；未运行实验。

<a id="selfcode"></a>

### agent / harness / 优化器自身源码

#### STOP

[论文／原始说明](https://arxiv.org/abs/2310.02304) · [公开仓库](https://github.com/microsoft/stop) · [核查入口：run_improver.py](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/run_improver.py)

- **主要修改**：improve_algorithm 优化器本身的源码。
- **权重边界**：递归代码改进，模型推理权重保持在外部。
- **源码／资料发现**：run_improver.py 把新算法源码写入版本文件，再加载为下一轮 improve_algorithm。关键区别是优化器成为被优化对象。
- **证据状态**：关键源码静态核查；未运行实验。

#### Gödel Agent

[论文／原始说明](https://arxiv.org/abs/2410.04444) · [公开仓库](https://github.com/Arvid-pku/Godel_Agent) · [核查入口：src/agent_module.py](https://github.com/Arvid-pku/Godel_Agent/blob/bbb508796be31c7140cdfc7106efd830a1324242/src/agent_module.py)

- **主要修改**：运行时 Python 函数、类或模块逻辑。
- **权重边界**：核查自修改路径不训练 LLM。
- **源码／资料发现**：action_adjust_logic() 编译执行 new_code，并增删/替换运行时逻辑。属于 monkey-patching，比固定 hook 的编辑面更宽。
- **证据状态**：关键源码静态核查；未运行实验。

#### Darwin Gödel Machine (DGM)

[论文／原始说明](https://arxiv.org/abs/2505.22954) · [公开仓库](https://github.com/jennyzzt/dgm) · [核查入口：self_improve_step.py](https://github.com/jennyzzt/dgm/blob/a565fd2d1dca504ef5104a7cc0f3bdc4ab9b4fd2/self_improve_step.py)

- **主要修改**：编码 agent 的自身源码与工具/控制逻辑。
- **权重边界**：核查自改进路径修改代码，不进行基础 LLM 训练。
- **源码／资料发现**：self_improve_step.py 诊断问题、生成补丁，并调用编码基准重跑；DGM_outer.py 管理候选档案。
- **证据状态**：关键源码静态核查；未运行实验。

#### SICA

[论文／原始说明](https://arxiv.org/abs/2504.15228) · [公开仓库](https://github.com/MaximeRobeyns/self_improving_coding_agent) · [核查入口：runner.py](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py)

- **主要修改**：当前编码 agent 的代码库。
- **权重边界**：核查循环选择 agent 版本后执行代码改进与评测。
- **源码／资料发现**：runner.py 选择基础版本、启动容器、归档与执行 benchmark；修改目标是 agent 的实现，不只是单个任务答案。
- **证据状态**：关键源码静态核查；未运行实验。

#### Meta-Harness

[论文／原始说明](https://arxiv.org/abs/2603.28052) · [公开仓库](https://github.com/stanford-iris-lab/meta-harness) · [核查入口：reference_examples/terminal_bench_2/meta_harness.py](https://github.com/stanford-iris-lab/meta-harness/blob/8123ccabe2b19fa1123090b2e5f1bacc20963ce8/reference_examples/terminal_bench_2/meta_harness.py)

- **主要修改**：围绕固定模型的 harness 源码：上下文、检索、执行流程等。
- **权重边界**：所核查例子保持 base model，搜索包装代码。
- **源码／资料发现**：meta_harness.py 调用 proposer 产生候选 import path，校验后评测；分类是 harness 代码搜索，不能仅因名字有 meta 就说优化器源码被递归修改。
- **证据状态**：关键源码静态核查；未运行实验。

#### Self-Harness

[论文／原始说明](https://arxiv.org/abs/2606.09498) · [公开仓库](https://github.com/qzzqzzb/Self-Harness) · [核查入口：workflow/scripts/run_self_harness_loop.py](https://github.com/qzzqzzb/Self-Harness/blob/2720dbb3f52283684f4b85a1065d642df1779dd8/workflow/scripts/run_self_harness_loop.py)

- **主要修改**：repo_baseline.py 暴露的提示词、skills、子 agent、运行时恢复等组件。
- **权重边界**：公开说明保持模型和评测器固定。
- **源码／资料发现**：repo_baseline.py 有 build_system_prompt/build_skills 等入口；run_self_harness_loop.py 管理候选、回归验证与接受。已核查这些入口，未复现完整自动提案流程。
- **证据状态**：关键源码静态核查；未运行实验。

#### Hyperagents

[论文／原始说明](https://arxiv.org/abs/2603.19461) · [公开仓库](https://github.com/facebookresearch/Hyperagents) · [核查入口：meta_agent.py](https://github.com/facebookresearch/Hyperagents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/meta_agent.py)

- **主要修改**：任务 agent 和 meta-agent 的代码库。
- **权重边界**：所核查路径通过模型工具调用改代码。
- **源码／资料发现**：MetaAgent.forward() 明确让 agent 修改 repo_path 中任意代码；允许 meta-agent 也成为修改对象。
- **证据状态**：关键源码静态核查；未运行实验。

#### Ouroboros

[论文／原始说明](https://arxiv.org/abs/2608.08311) · [公开仓库](https://github.com/razzant/ouroboros) · [核查入口：ouroboros/tools/git_evolution.py](https://github.com/razzant/ouroboros/blob/4b37f96223b4b8248eea80c9be22cf923759cd5a/ouroboros/tools/git_evolution.py)

- **主要修改**：agent 核心源码及经过 review 的后继版本。
- **权重边界**：核查演化机制是代码/提交更新。
- **源码／资料发现**：post_task_evolution.py 与 tools/git_evolution.py 管理演化与 reviewed-commit 权限边界；不能把 Web UI 的 evolution.js 当作核心自改进实现。
- **证据状态**：关键源码静态核查；未运行实验。

#### Harness²

[Paper](https://arxiv.org/abs/2610.14224) · [Repository](https://github.com/google-research/harness2) · [tree.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/tree.py) · [recursion.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/recursion.py) · [selection.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/selection.py) · [library.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/library.py)

- **主要修改对象**：agent / harness / 优化器自身源码。具体是受限的 harness 组件树，横跨提示词、skills、子 agent 描述、Python 脚本及执行器支持的 hooks/plugins；不是任意修改优化器源码。
- **源码发现**：`tree.py` 的 `is_allowed` 限定常驻指令文件、`SKILL.md`、技能脚本、`sub_agents/*/AGENT.md`、`scripts/*.py`，以及由执行器声明的 hooks 文件与 TypeScript plugins。`recursion.py` 提议、试跑并组合候选；`_accept_tree` 检查组件结构和评测信息泄漏，不是旧任务回归测试。`library.py` 在存在经验时保存采用的组件树、`EXPERIENCE.md` 和索引，供同领域后续任务参考。
- **模型与阶段**：推理时改进固定模型周围的 harness；所核查循环调用改进器和执行器，不训练目标模型或工程师/生成器权重。跨任务递归主要体现为累积 harness 与经验，不能据此宣称优化器自身实现也在演化。
- **泛化与回归边界**：论文报告 WorkBuddy、JobBench、LAB 上的评测；经验库提供跨任务复用机制，但不是跨领域或旧场景不退化保证。`selection_pool` 明确只纳入最终候选，排除 baseline 且不允许 abstention；所核查选择路径没有旧任务测试集逐项回归门禁。用于新场景 skills 改进时，仍需自行加入保留基线、旧任务回放和拒绝劣化候选的规则。
- **来源、活跃度与核查范围**：作者 Google Research 实现，代码发布提交为 2026-10-08，论文首次提交为 2026-10-09；2026-10-09 有后续代码提交，固定版本的 2026-10-14 更新仅修正文献链接。2026-10-19 静态核查上述核心路径，未运行或复现性能；官方 README 提醒默认执行环境的网络访问可能造成评测信息泄漏，结果解读需考虑隔离设置。

#### AnyRSI (原 OpenRSI)

[官方仓库](https://github.com/TraceLite-AI/openrsi) · [固定提交](https://github.com/TraceLite-AI/openrsi/commit/294012431f8743a86640c59d110618701d52adf5) · [HarnessEvolvable](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/harness/anyrsi_harness/__init__.py) · [HoldoutGate](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/gate/anyrsi_gate/__init__.py) · [PolicyGuard](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/guard/anyrsi_guard/__init__.py) · [运行时循环](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/runtime/anyrsi_runtime/loop.py) · [RSIHub 代码与权重示例说明](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/examples/rsihub_weights/README.md)

- **主要修改对象**：agent / harness / 优化器自身源码。`HarnessEvolvable` 把 agent 仓库快照为 Git 版本，以受限文件范围内的写入、删除或 unified diff 更新 agent/harness；同一框架还可把 prompt、memory、可执行 skill 和模型 checkpoint 配成额外可进化资产。具体配置决定哪些资产会改，不能据框架能力推断某次运行都改了它们。
- **评测闭环与护栏**：runtime 只把 train 轨迹交给归因器和提案器，候选在 holdout 上评分，sealed/final 集留作最终评估；`PolicyGuard` 检查 patch 内容和受保护路径。`HoldoutGate` 可要求总分提升，并按配置增加逐题或逐环境格 no-regression 条件。逐题门槛默认是可选项，保护范围也仅限配置的 gate 题，不保证所有历史任务或分布外场景永不退化。gate、guard、sealed tests 与预算本身不演化。
- **模型与训练边界**：普通 harness/提示词/技能提案通过模型推理生成，不等于训练提案器权重。权重组件则可从训练轨迹构造数据并调用内置训练器或 verl 等外部训练命令，训练的是目标 agent 的模型 checkpoint。仓库的 RSIHub 配置示例写有 Qwen3-32B/verl SFT 方案，但其 README 明确标为尚未在真实硬件上运行；另有 Qwen2.5-0.5B CPU 小模型运行报告。二者不可混为已验证的大规模联合训练结果。
- **泛化与回归证据**：官方 README 记录 2026-11 的 toy/模型实验，也记录方向引导在 gpt-4o-mini fresh-task 分数从 0.58 降至 0.40–0.44（9 次运行均下降），而在 gpt-6.1-terra 上无明显差异，说明提示策略效果依赖模型与任务。Terminal-Bench 一次记录因大量 verifier 未实际启动而无法支持方法效果结论；后续新增了不可评分样本处理和 gate-task 预检。仓库声明的 382 个测试属于作者 CI 证据，本条未运行测试或复现结果。
- **源码与时间边界**：项目在 2026-11 从 OpenRSI 更名为 AnyRSI。2026-11-16 固定主分支提交 `294012431f8743a86640c59d110618701d52adf5` 静态检查上述实现与示例；仅依据官方仓库及 README，没有据此声称已有论文、独立性能验证或普遍不退化保证。

#### AntOmniEvo (Terminus-KIRA)

[Official description / repository](https://github.com/ant-research/AntOmniEvo) · [antomnievo/model/tunable_artifact_defs/terminalbench_kira_tunable_artifact_def.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/model/tunable_artifact_defs/terminalbench_kira_tunable_artifact_def.py) · [antomnievo/system/terminalbench/terminalbench_system.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/system/terminalbench/terminalbench_system.py) · [antomnievo/optimizer/optimizer.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/optimizer/optimizer.py) · [antomnievo/evolution_algorithm/pareto_frontier.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/evolution_algorithm/pareto_frontier.py)

- **主要修改对象**：agent / harness / 优化器自身源码；此分类限定于 Terminus-KIRA 示例，不覆盖整个通用框架的所有用途。schema 将 `agent/kira_agent.py` 的工具、执行循环、中间件及上下文处理作为主要确定性编辑层，同时允许 `skill/SKILL.md`、脚本和参考资料更新。
- **写回与加载**：框架为候选保存可调产物目录；`terminalbench_system.py` 把候选路径作为 `--artifact-dir` 传给运行器，默认导入 `agent.kira_agent:AgentHarness`。优化的是被执行的 agent 实现，不是本次任务提交的答案，也未据此确认优化器本身递归改写。所核查循环以模型推理生成文件修改，不训练执行模型或提案模型权重。
- **筛选与回归边界**：`optimizer.py` 比较当前批次的收益，达到阈值且有正收益，或该批次全部满分时接受；随后执行验证集并记录各项分数。Pareto 选择保留不同强项，超出容量时还按均分截断。这些机制允许个别任务变差，不是旧场景零退化门禁；schema 中要求泛化的文字也不是泛化实验结果。
- **工程价值与核查范围**：可借鉴显式编辑层级、候选目录隔离、批次挑战与验证集记录；接入 skills 项目时应限定可改文件并另设旧任务拒绝规则。作者仓库固定到上述提交；核心优化器最近源码提交为 2026-10-16，提案器为 2026-10-08。2026-10-22 静态核查 schema、运行器接线、优化与选择路径；未安装外部运行环境、运行实验或复现性能，也未确认跨场景不退化证据。

<a id="program"></a>

### 目标任务程序与算法

#### AlphaEvolve

[论文／原始说明](https://arxiv.org/abs/2506.13131)

- **主要修改**：问题求解算法/程序，例如数学构造和计算内核。
- **权重边界**：原方法主要搜索程序；没有在此确认基础 LLM 训练。
- **源码／资料发现**：未定位完整官方 AlphaEvolve 核心实现；公开结果或示例不是完整搜索系统。补充 OpenEvolve 单独作为第三方实现。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

#### FunSearch

[论文／原始说明](https://www.nature.com/articles/s41586-023-06924-6) · [公开仓库](https://github.com/google-deepmind/funsearch) · [核查入口：implementation/sampler.py](https://github.com/google-deepmind/funsearch/blob/cc53f274237d7ab05c19df939edbc1f9616a7c19/implementation/sampler.py)

- **主要修改**：指定待演化函数的程序体。
- **权重边界**：核查开源核心使用 LLM 采样与程序评分。
- **源码／资料发现**：sampler.py 产生函数候选，evaluator.py 执行评分，programs_database.py 存储种群。发布核心并不自动包含论文全部模型与资源。
- **证据状态**：关键源码静态核查；未运行实验。

#### ShinkaEvolve

[论文／原始说明](https://arxiv.org/abs/2509.19349) · [公开仓库](https://github.com/SakanaAI/ShinkaEvolve) · [核查入口：shinka/core/async_runner.py](https://github.com/SakanaAI/ShinkaEvolve/blob/8adc053a2ce4511ad2ac310e004c530a73fb974a/shinka/core/async_runner.py)

- **主要修改**：目标程序代码；可选演化 mutation/system prompt。
- **权重边界**：程序演化核心不等于基础 LLM 训练。
- **源码／资料发现**：async_runner.py 管理程序变体，prompt_evolver.py 单独演化系统提示词；核查版本支持的对象比仅“改程序”更广。
- **证据状态**：关键源码静态核查；未运行实验。

#### ThetaEvolve

[论文／原始说明](https://arxiv.org/abs/2511.23473) · [公开仓库](https://github.com/ypwang61/ThetaEvolve) · [核查入口：openevolve_adapted/openevolve/controller.py](https://github.com/ypwang61/ThetaEvolve/blob/7c12898f5d7627af403e3aca643af76199fb5c20/openevolve_adapted/openevolve/controller.py)

- **主要修改**：目标程序及程序生成策略。
- **权重边界**：有演化 + RL 训练方向；具体训练参数需按配置确认。
- **源码／资料发现**：核查 openevolve_adapted 的控制器/运行入口及 run.sh；源码含训练脚本。此处不能把它简单写成权重永远冻结。
- **证据状态**：关键源码静态核查；未运行实验。

#### ELM

[论文／原始说明](https://arxiv.org/abs/2206.08896) · [公开仓库](https://github.com/CarperAI/OpenELM) · [核查入口：src/openelm/mutation_model.py](https://github.com/CarperAI/OpenELM/blob/c844e149e3f59fef546e0bc55f4e12e0f192feb9/src/openelm/mutation_model.py)

- **主要修改**：程序种群、代码 diff；论文另有用演化数据训练模型的阶段。
- **权重边界**：搜索实现与论文后续训练阶段分开看。
- **源码／资料发现**：OpenELM 的 mutation_model.py 生成代码并 apply_diff；这是公开库实现，不代表原论文所有训练实验已复现。
- **证据状态**：关键源码静态核查；未运行实验。

#### OpenEvolve

[论文／原始说明](https://github.com/algorithmicsuperintelligence/openevolve) · [公开仓库](https://github.com/algorithmicsuperintelligence/openevolve) · [核查入口：openevolve/controller.py](https://github.com/algorithmicsuperintelligence/openevolve/blob/9196d8763300d1e46cc8b48cb0dc987966db3d48/openevolve/controller.py)

- **主要修改**：待优化程序源码及候选种群。
- **权重边界**：核查核心通过 LLM 产生代码变体，不训练基础 LLM。
- **源码／资料发现**：openevolve/controller.py 管理演化、评测、checkpoint 和 best_program.code；是 AlphaEvolve 风格第三方框架，不是 DeepMind 原实现。
- **证据状态**：关键源码静态核查；未运行实验。

#### TimeRSI

[Paper / 论文](https://arxiv.org/abs/2610.19725) · [Author repository / 作者仓库](https://github.com/haoxin1998/TimeRSI)

- **主要修改对象：目标任务程序与算法。**编码 agent 生成 `candidate.py` 的 `predict(view, tools, memory)` 及辅助 Python 文件，修改特征、目标变换、预测校正与专家组合；`ProgramBank.add()` 保存不可变候选，`search()` 写入 `PROGRAM-BANK.json` 并导出 `selected_program.py`。另维护路由/混合配置与历史反馈；所查路径不重写改进器自身源码，不是 SKILL.md 演化。
- **模型与阶段：**搜索阶段通过编码模型推理改程序，TimesFM 基础模型保持冻结，编码模型也不在此微调。但候选可以在可见历史数据上拟合辅助 CPU 专家，`experts.py` 存在 `model.fit()`；因此不能称整个系统完全无训练。部署组合阶段使用已有候选和已完成预测的反馈调整组合。
- **泛化与回归边界：**`search()` 分开研究窗口 R 与选择窗口 S；历史不足时保留当前程序。`choose_selection()` 按 S 上平均 SQL 或相对 Raw 损失选优，属于总体历史损失筛选，不是每个旧任务的硬性不退化门禁。`composition.py` 仅在预测结束时间已可观测时提供相应反馈；这支持时间边界设计，但本次未完成数据泄漏审计。论文报告跨任务及不同编码/预测模型实验，未在此复现；不保证未来分布或旧场景全部受益。
- **收录价值与来源：**可借鉴独立历史选择窗口、不可变候选存档、旧程序重评估与反馈延迟可见机制。论文 v1 提交于 2026-10-14；作者仓库由论文直接链接，核查提交时间为 2026-10-14，包含实现而非仅文档；Git 提交时间不等于可证实的首次公开时间。代码为 Apache-2.0，模型权重许可另计；本条仅静态阅读，没有安装依赖、运行代码或复现性能。
- **源码核查（2026-10-16，固定提交）：**

[agent.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/agent.py) · [search.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/search.py) · [core.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/core.py) · [temporal_selection.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/temporal_selection.py) · [composition.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/composition.py) · [experts.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/experts.py)

<a id="weights"></a>

### 模型权重或与权重联合的更新

#### MemAct

[论文／原始说明](https://arxiv.org/abs/2510.12635) · [公开仓库](https://github.com/ADaM-BJTU/MemAct) · [核查入口：verl/experimental/agent_loop/mem_agent_loop.py](https://github.com/ADaM-BJTU/MemAct/blob/eba053e0d02e779b658a2db110d8697f157022c1/verl/experimental/agent_loop/mem_agent_loop.py) · [补充源码：verl/trainer/main_ppo.py](https://github.com/ADaM-BJTU/MemAct/blob/eba053e0d02e779b658a2db110d8697f157022c1/verl/trainer/main_ppo.py)

- **主要修改**：训练后的记忆管理策略；运行时消息/工作记忆。
- **权重边界**：训练 actor 权重；运行时还删改上下文。
- **源码／资料发现**：mem_agent_loop.py 执行删除消息等记忆动作；main_ppo.py 构造 RayPPOTrainer 并调用 fit()。
- **证据状态**：关键源码静态核查；未运行实验。

#### ScoreFlow

[论文／原始说明](https://arxiv.org/abs/2502.04306) · [公开仓库](https://github.com/Gen-Verse/ScoreFlow) · [核查入口：ScoreFlow/DPOtrainer.py](https://github.com/Gen-Verse/ScoreFlow/blob/2492563838f75d00c6830b6c5373fa3a81b2dbc8/ScoreFlow/DPOtrainer.py)

- **主要修改**：工作流生成模型的权重；生成的流程代码。
- **权重边界**：DPO 训练生成器，不能只归为无权重的 workflow search。
- **源码／资料发现**：ScoreFlow/DPOtrainer.py 定义 DPOTrainer；generate.py 提供流程生成。需要区分流程生成模型和执行流程的模型。
- **证据状态**：关键源码静态核查；未运行实验。

#### FlowReasoner

[论文／原始说明](https://arxiv.org/abs/2504.15257) · [公开仓库](https://github.com/sail-sg/FlowReasoner) · [核查入口：code/metagpt/ext/aflow/scripts/optimizer.py](https://github.com/sail-sg/FlowReasoner/blob/e22572e0f8997ff93f8421529fe6a01a4dfb8286/code/metagpt/ext/aflow/scripts/optimizer.py)

- **主要修改**：query-level 工作流生成模型；输出的工作流。
- **权重边界**：作者描述 SFT + RL 更新 meta-agent；训练实现未在本次关键文件中确认。
- **源码／资料发现**：核查 optimizer.py 的 graph 生成/评测路径；README 的 Training Stage 指向 LLaMA-Factory/EasyRL。运行路径有代码，完整训练复现仍待核实。
- **证据状态**：运行源码核查；训练部分仅资料确认；未运行实验。

#### SIA

[论文／原始说明](https://arxiv.org/abs/2605.27276) · [公开仓库](https://github.com/hexo-ai/sia) · [核查入口：sia/orchestrator.py](https://github.com/hexo-ai/sia/blob/7fd04d07bd2f47a110115674432b73622ebf7455/sia/orchestrator.py)

- **主要修改**：harness/目标 agent 代码 + 可选 RL 权重更新流程。
- **权重边界**：harness 与 weights 两种模式，不能说每一轮都会同时改两者。
- **源码／资料发现**：sia/orchestrator.py 按 focus 选择 harness/code 或 weights/RL 模式，weights 路径要求 Tinker；需区分优化目标权重和调用工程师模型。
- **证据状态**：关键源码静态核查；未运行实验。

#### G-Skill

[论文](https://arxiv.org/abs/2611.36935) · [作者项目页](https://xmudeeplit.github.io/G-Skill/) · [作者仓库](https://github.com/XMUDeepLIT/G-Skill) · [技能图、构造和检索源码](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/step_skill.py) · [训练入口](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/main_g_skill.py) · [技能存储与评测设计](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/README.md)

- **主要修改对象**：模型权重或与权重联合的更新。每个任务实例的持久状态转移图积累跨轨迹边，再由反向 BFS 导出任务级最短路径 Task Skill 和状态级 Step Skill；检索技能指导后续 rollout，图和技能在训练中继续更新。关键源码位于独立的 `recipe/g_skill`，仓库说明官方 GraphGPO recipe 保持未修改。
- **模型与训练阶段**：论文评估 Qwen2.5-3B-Instruct 与 Qwen3-4B-Instruct-2507。训练入口初始化 `RayPPOTrainer` 并调用 `fit()`，实验脚本配置 GRPO 或 GraphGPO。修改对象包括可持久化技能图及其派生技能，也包括由 RL 更新的执行策略权重；没有把任务环境代码的变化当成学习产物。
- **泛化与回归证据**：论文在 ALFWorld 与 WebShop、两个模型家族上报告结果。ALFWorld 覆盖 valid_seen 的 140 个游戏和六个任务族，并报告五个随机种子；WebShop 对相同 64 个测试槽比较各方法。作者报告技能可复用收益，但评测主要针对既定基准切分，没有持续改进时逐项保留此前全部任务成绩的接纳门禁，也不能证明未覆盖场景必然迁移或旧任务不退化。
- **源码与结果边界**：论文 v1 于 2026-11-27 提交，v2 于 2026-12-17 修订；作者仓库固定提交 `cb31b1c` 于 2026-12-18 更新作者信息、消融表和脚本。本次 2026-12-22 静态检查上述关键实现，未运行训练或复现实验。

#### Sage Evolve

[论文](https://arxiv.org/abs/2612.24800) · [作者仓库](https://github.com/InternLM/Sage-Evolve) · [项目页](https://sage-evolve.github.io/) · [七阶段演化流程](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/sage-evolve-pipeline/SKILL.md) · [实验记忆技能](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/experiment-memory/SKILL.md) · [实验记录脚本](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/experiment-memory/scripts/record_experiment.py) · [训练执行器](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/oss-sft-runner/SKILL.md) · [AReaL SFT 入口](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/oss-sft-runner/scripts/train_areal_sft.py)

- **主要修改对象**：模型权重或与权重联合的更新。系统依据评测诊断安排受控数据与训练实验，用五种训练框架之一执行 SFT，并评估新 checkpoint。实验树记录假设、训练配方、受保护指标、结果和回滚理由；跨轮次将经验整理成可复用的实验策略技能，并改进执行工作流。
- **训练与评测边界**：论文报告对 35B 参数、约 3B 激活的 MoE 模型进行后训练，产物名为 Sage-Evolve-35B-A3B。训练对象是任务执行模型。Sage Atlas 通过黑盒方式生成和维护动态评测题库，训练侧只收到能力单元汇总与诊断，题目和评分细节保持隔离。它也支持 Claude Code、Codex、OpenCode 和 DeepSeek 等外部 CLI harness，不能据此推断训练了这些 CLI 模型。
- **泛化与回归证据**：论文报告跨版本收益，并称更换评测题后优势仍保留；固定公开基准同时作为稳定锚点。它为持续后训练提供独立扩展评测面的机制。论文没有证明所有旧任务逐项不退化，黑盒分数也取决于生成题质量和覆盖范围。
- **源码与时间核查**：论文于 2026-12-15 提交。作者仓库固定提交 `0a5c9e3` 于 2026-12-16 更新论文发布信息和框架图。本次静态核查三项技能流程说明；未执行训练、评测或复现论文结果。README 与论文对公开基准数量的统计口径不同，本条不复述数量。

#### SEAL

[论文／原始说明](https://arxiv.org/abs/2506.10943) · [公开仓库](https://github.com/Continual-Intelligence/SEAL) · [核查入口：general-knowledge/src/EM/train_SFT.py](https://github.com/Continual-Intelligence/SEAL/blob/6d9c9f9ee392c6cc618e771f399d436d190f6ca4/general-knowledge/src/EM/train_SFT.py)

- **主要修改**：自生成的训练数据/更新配置；适应后的模型权重。
- **权重边界**：内循环适应模型，外循环学习 self-edit 生成策略。
- **源码／资料发现**：few-shot/self-edit.py 构造测试时训练数据；general-knowledge/src/EM/train_SFT.py 构造 SFTTrainer 并调用 train()。不是只改提示词。
- **证据状态**：关键源码静态核查；未运行实验。

#### CycleResearcher

[论文／原始说明](https://arxiv.org/abs/2411.00816) · [公开仓库](https://github.com/zhu-minjun/Researcher) · [核查入口：ai_researcher/cycle_researcher.py](https://github.com/zhu-minjun/Researcher/blob/8c1b253092f3f41b3efc414fb189004855bb49f8/ai_researcher/cycle_researcher.py)

- **主要修改**：研究论文生成模型/评审模型的权重；运行时论文文本。
- **权重边界**：论文涉及训练；公开核查入口主要是模型加载与推理。
- **源码／资料发现**：cycle_researcher.py 是生成论文的推理接口；本次未确认完整迭代 RL 训练源码。代码/权重使用自定义许可证，不能自动当作 MIT 类开源。
- **证据状态**：运行源码核查；训练部分仅资料确认；未运行实验。

#### Self-HPO

[Paper](https://arxiv.org/abs/2610.22791) · [Author explanation](https://www.cs.virginia.edu/~tqf5qb/blog/self-hpo/) · [Repository](https://github.com/MSR-Orchard/Self-HPO) · [scripts/h_step/propose_prompt.tmpl](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/propose_prompt.tmpl) · [scripts/h_step/record_result.py](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/record_result.py) · [scripts/h_step/run_h_step.sh](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/run_h_step.sh) · [scripts/p_step/run_p_step.sh](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/p_step/run_p_step.sh) · [harnesses/self-hpo/agent.py](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/harnesses/self-hpo/agent.py)

- **主要修改对象**：模型权重或与权重联合的更新；交替修改编码 agent 的 harness 源码和策略模型权重。H-step 的提案明确编辑 `agents/CAND/agent.py`，在父版本上增加运行时机制；公开最终 harness 包含提交拦截、文件覆盖检查与导入提示，不是单纯修改 SKILL.md。
- **模型与阶段**：H-step 固定当前策略，由它分析失败并提出候选；P-step 的 `run_p_step.sh` 通过 Slime 启动 GRPO actor 训练，使用选出的 harness。Self-HPO 中任务执行者与 harness 提案者是同一轮策略，训练后的策略用于下一轮；另列的 HPO 对照用外部模型提出修改，不能混为 Self-HPO 的必要条件。
- **源码与回归控制**：`run_h_step.sh` 保留候选记录并输出被保留版本中分数最高的 harness。`record_result.py` 记录相对 seed 的 gained/lost 任务；晋级条件为平均分至少高于当前保留最优 1 个百分点、gained 数量大于 lost，且新机制实际触发。这允许部分任务退化；记录 McNemar p 值不等于用它作为晋级门槛，保留父方法也不等于行为不变。
- **泛化证据与工程价值**：作者报告仅用 Python 训练、在未用于循环的 SWE-Bench Multilingual 和 Pro 上评估迁移，并披露原本稳定成功的任务子集出现退化。可借鉴逐任务 gain/loss 记录、机制触发标记及 harness/权重交替优化；若要求旧场景不劣化，需要额外设置独立回归集和严格拒绝规则。
- **来源与核查边界**：作者页面指向 MSR-Orchard 实现；论文首次提交 2026-10-16，仓库初始公开代码提交日期为 2026-10-19，作者说明发布于 2026-10-19。2026-10-20 静态核查上述候选选择、harness 实现和训练启动脚本；未运行训练、评测或复现性能，未审计完整 Slime 训练栈。

#### TinyAstral

[论文／原始说明](https://arxiv.org/abs/2610.41216) · [公开仓库](https://github.com/Garfield-kh/TinyAstral) · [rsi/rsi/loop.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/loop.py) · [rsi/rsi/gate.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/gate.py) · [rsi/rsi/patch.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/patch.py) · [rsi/rsi/rules.yaml](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/rules.yaml) · [train/train.sh](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/train/train.sh) · [docs/training.md](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/docs/training.md)

- **主要修改对象**：先修改机器人 agent 的 harness（工具／原语、感知包装、工具返回、失败处理和任务记忆），再训练小型学生模型权重；属于 harness 演化与权重训练结合的方案。
- **模型与阶段**：Stage 1 在闭环演化期间冻结 Qwen3.8-Flash-Next teacher 权重；master/proposer 可由外部 LLM、人工或 CLI agent 提供，不是本循环训练的模型。Stage 2 冻结 teacher 与最终 harness，用 teacher 决策及真实机器人数据全参数微调 Qwen3.5-0.8B/2B/4B student；训练脚本冻结视觉塔与对齐器。
- **源码发现与旧场景门控**：loop.py 对候选 diff 做 lint、沙箱应用和可选审计，再在同一 task/seed 对上与父 harness 配对比较。gate.py 将目标任务及触发新组件的非目标样本计入 J，其余非目标样本计入 U；只有 J 的单侧置信下界大于 0、目标任务净胜数大于 0、没有达到阈值且统计显著的 U 回退、且父版本轨迹不含新组件标记时才接受。rules.yaml 的 U 回退阈值为 -2 pp。
- **泛化证据与限制**：作者报告 RoboTwin 上冻结 teacher 的成功率从 33.4% 升至 63.6%，4B student 达 62.8%；并报告 student 在从未用于 RSI 或训练的三个具身基准上，接近使用同一 harness 的 552B planner。配对门控保护的是预设聚合簇，并不保证每个旧任务或触发场景都不退化；学生微调也不是逐任务零遗忘保证。
- **来源与核查边界**：论文提交于 2026-10-30；此处源码固定在公开仓库提交 `348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c`（2026-11-07）。代码许可证为 Apache-2.0；README 对发布权重和数据标注 CC BY-NC-SA 4.0（非商业）限制。已静态检查上述关键路径，未运行训练／评测或复现性能。

<a id="research"></a>

### 研究产物、实验代码与合成数据

#### The AI Scientist-v2

[论文／原始说明](https://arxiv.org/abs/2504.08066) · [公开仓库](https://github.com/SakanaAI/AI-Scientist-v2) · [核查入口：ai_scientist/treesearch/agent_manager.py](https://github.com/SakanaAI/AI-Scientist-v2/blob/96bd51617cfdbb494a9fc283af00fe090edfae48/ai_scientist/treesearch/agent_manager.py)

- **主要修改**：实验实现代码、实验树节点、结果与论文产物。
- **权重边界**：实验中可能训练研究对象，不等于训练 scientist agent。
- **源码／资料发现**：treesearch/agent_manager.py 管理研究阶段和候选实现；这是研究任务解的改进，不应直接标记为 agent 自身源码递归改写。
- **证据状态**：关键源码静态核查；未运行实验。

#### Dolphin

[论文／原始说明](https://arxiv.org/abs/2501.03916) · [公开仓库](https://github.com/Alpha-Innovator/Dolphin) · [核查入口：dolphin_utils/experiments_utils.py](https://github.com/Alpha-Innovator/Dolphin/blob/62eee0974408b1faac1c493ff46c626fd1fa62d6/dolphin_utils/experiments_utils.py)

- **主要修改**：研究想法、实验实现、反馈记录。
- **权重边界**：实验模型训练与 Dolphin agent 自身训练分开。
- **源码／资料发现**：launch_dolphin.py 组织多轮 idea/experiment；experiments_utils.py 管理代码实现与反馈。主要修改研究产物，而非整个研究 agent 自身。
- **证据状态**：关键源码静态核查；未运行实验。

#### NovelSeek / InternAgent

[论文／原始说明](https://arxiv.org/abs/2505.16938) · [公开仓库](https://github.com/Alpha-Innovator/InternAgent) · [核查入口：internagent/stage.py](https://github.com/Alpha-Innovator/InternAgent/blob/fa8c3eedfa9751d3752ea6eb49220b303ac2397d/internagent/stage.py)

- **主要修改**：研究计划、实验代码、历史 idea/经验。
- **权重边界**：实验任务可能训练模型，不能推断基础 agent 每轮微调。
- **源码／资料发现**：internagent/stage.py 有 generate_ideas、历史 idea 图与实验阶段；仓库当前实现可能超出原 NovelSeek 论文，应按固定提交阅读。
- **证据状态**：关键源码静态核查；未运行实验。

#### AI co-scientist

[论文／原始说明](https://arxiv.org/abs/2502.18864)

- **主要修改**：研究假设、评议和排序后的候选。
- **权重边界**：论文机制层分类；未确认作者核心实现。
- **源码／资料发现**：AI co-scientist 的工作产物是研究假设；不把第三方仿制系统写成官方实现。
- **证据状态**：论文/说明；核心源码未核验；未运行实验。

#### AIDE

[论文／原始说明](https://arxiv.org/abs/2502.13138) · [公开仓库](https://github.com/WecoAI/aideml) · [核查入口：aide/agent.py](https://github.com/WecoAI/aideml/blob/60b3978ddf65b71f86eb7c64506965048a1398cf/aide/agent.py)

- **主要修改**：任务解的 ML 实验脚本及搜索树。
- **权重边界**：训练被研究的模型，不等于训练 AIDE agent。
- **源码／资料发现**：aide/agent.py 的 _draft/_improve/_debug 生成与改进代码节点。它搜索任务程序，默认不改自身 agent 框架。
- **证据状态**：关键源码静态核查；未运行实验。

#### Autodata

[论文／原始说明](https://arxiv.org/abs/2606.25996) · [公开仓库](https://github.com/facebookresearch/RAM) · [核查入口：projects/autodata/README.md](https://github.com/facebookresearch/RAM/blob/1212d8b1ce44ced96eedfe1e405be72edc4d7064/projects/autodata/README.md)

- **主要修改**：合成任务/题目/rubric；外循环还可改数据生成 harness。
- **权重边界**：官方说明还包含用生成数据训练下游模型。
- **源码／资料发现**：RAM/projects/autodata 核查到说明和图；未定位对应完整生成/元优化实现。官方文章描述 harness code diff 元优化，不能只归为更新 challenger prompt。
- **证据状态**：官方资料核查；未核验核心实现；未运行实验。

#### ResearchAgent

[论文／原始说明](https://arxiv.org/abs/2404.07738) · [公开仓库](https://github.com/JinheonBaek/ResearchAgent) · [核查入口：code/pipelines/research_pipeline.py](https://github.com/JinheonBaek/ResearchAgent/blob/babb49b51ebfcebedc39ccde12c9785be7bef46c/code/pipelines/research_pipeline.py)

- **主要修改**：研究问题、方法与实验设计文本。
- **权重边界**：核查 pipeline 调用模型生成和评议，不训练 LLM。
- **源码／资料发现**：research_pipeline.py 多轮更新 problems/methods/experiments。修改的是研究内容，不是 agent 运行框架源码。
- **证据状态**：关键源码静态核查；未运行实验。

<a id="recursive-boundary"></a>
## 哪些东西真的接近递归自我改进

| 类型 | 代表 | 判断 |
| --- | --- | --- |
| 优化器代码本身成为优化对象 | STOP、Hyperagents | 最直接检查“改进器能否修改自己”的入口 |
| agent 修改自身实现并验证后继 | DGM、SICA、Gödel Agent、Ouroboros | 有自身代码编辑面；是否可持续提升仍需实验 |
| 用外部搜索器优化 harness | Meta-Harness、AFlow、GEPA | 搜索对象会变，搜索器不一定被递归改写 |
| 学习执行编辑的模型 | Harness-R1、FlowReasoner、ScoreFlow | 工程师/生成器训练与目标 agent 的更新分开看 |
| 积累经验或技能 | ACE、ReasoningBank、Voyager、SkillWeaver | 有持续学习资产；不直接证明元改进能力增长 |
| 改进任务解或研究内容 | FunSearch、AIDE、ResearchAgent | 是任务侧优化；除非编辑自身搜索器，否则不按严格 RSI 判定 |

<a id="evaluations"></a>
## 评测、验证、背景与风险条目

这些资源用于提供评测反馈、理论背景和风险分析。理论、综述和基准没有自主编辑 agent 的对象；验证器训练则有权重变化，但它通常作为外部反馈组件。

下表主要依据原始摘要/官方资料区分用途；**评测与背景条目不代表完整实现均已核查**；对 RSI-Exam 本次仅检查固定提交的 README 与网络策略文档，未审计评分器和全部任务源码，也未运行基准。不能把这部分理解成已验证的可运行 RSI 项目。

| 条目 | 实际修改／作用 | 资料入口与核查边界 |
| --- | --- | --- |
| Harness Engineering for Self-Improvement | 概念与设计分析；本身不编辑 agent | [原始入口](https://lilianweng.github.io/posts/2026-07-04-harness/) |
| Speculations Concerning the First Ultraintelligent Machine | 历史理论；不构成代码项目 | [原始入口](https://doi.org/10.1016/S0065-2458(08)60418-0)（历史文献，未核查全文） |
| Recursive Self-Improvement | RSI 概念讨论；不构成代码项目 | [原始入口](https://www.lesswrong.com/posts/JBadX7rwdcRFzGuju/recursive-self-improvement) |
| A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve | 自演化 agent 分类综述；无自身修改闭环 | [原始入口](https://arxiv.org/abs/2507.21046) |
| A Comprehensive Survey of Self-Evolving AI Agents | 综述及资源索引；不等于可运行 agent | [原始入口](https://arxiv.org/abs/2508.07407) |
| Why LLMs Aren't Scientists Yet | 自动科研失败案例分析；用于设计验证 | [原始入口](https://arxiv.org/abs/2601.03315) |
| Early Science Acceleration Experiments with GPT-5 | 科研应用案例；不是公开自主改进器 | [原始入口](https://arxiv.org/abs/2511.16072) |
| Evaluating Sakana's AI Scientist | 独立评估 AI Scientist 的可靠性 | [原始入口](https://arxiv.org/abs/2502.14297) |
| PaperBench | PaperBench：评测研究复现结果/代码 | [原始入口](https://arxiv.org/abs/2504.01848) |
| MLE-bench | MLE-bench：评测 ML 任务代码与成绩 | [原始入口](https://arxiv.org/abs/2410.07095) |
| Can Coding Agents Sustain Continual Evolution without Forgetting? | 持续跨任务演化的遗忘评测；实验中改写 Mini-SWE-Agent 的提示词、控制流和工具层；DeepSeek-V4-Flash-0731 同时负责任务执行与 harness 演化，未更新模型权重。论文报告 Meta-Harness 从 SWE-bench 演化到 FeatureBench 后，SWE-bench pass rate 从 94% 降到 32%（5 轮）；这是遗忘诊断与评测资源，不是防遗忘方法，也不保证无回归。 | [论文](https://arxiv.org/abs/2611.03219) · [固定提交 README](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/README.md) · [AHE 演化循环](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/agentic-harness-engineering/evolve.py) · [跨数据集配置](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/agentic-harness-engineering/configs/experiments/swebench-to-featurebench.yaml) · [Meta-Harness 循环](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/meta-harness/reference_examples/mini_swe_harbor/meta_harness.py) |
| RSI-Exam 1.0 | 80 个人工研究任务，改进轮次只见公开输入，独立验证器对隐藏输入执行一次；评估方法产物的跨输入泛化，不修改或训练被测模型。作者报告 19 个模型–harness 系统、1,520 次 rollout，所有系统隐藏集分数都低于可见集；此处转述论文/官方仓库，未独立复跑。公开 35 项、另 45 项私有。仅核查固定提交 README 与网络策略文档，评分器和完整任务源码未审计。 | [论文](https://arxiv.org/abs/2612.12838) · [作者仓库](https://github.com/aiming-lab/RSI-Exam) · [固定提交 README](https://github.com/aiming-lab/RSI-Exam/blob/f3b92fa9c95e8351a91b5ad0799ce1d2859ba444/README.md) · [网络策略与验证阶段](https://github.com/aiming-lab/RSI-Exam/blob/f3b92fa9c95e8351a91b5ad0799ce1d2859ba444/docs/network-policy.md) |
| RE-Bench | RE-Bench：评测研究工程任务产物 | [原始入口](https://arxiv.org/abs/2411.15114) |
| ScienceAgentBench | ScienceAgentBench：评测科学任务脚本与结果 | [原始入口](https://arxiv.org/abs/2410.05080) |
| CORE-Bench | CORE-Bench：评测计算复现结果 | [原始入口](https://arxiv.org/abs/2409.11363) |
| EXP-Bench | EXP-Bench：评测完整实验任务 | [原始入口](https://arxiv.org/abs/2505.24785) |
| KernelBench | KernelBench：检验 GPU kernel 正确性与性能；是反馈器 | [原始入口](https://arxiv.org/abs/2502.10517) |
| SWE-bench | SWE-bench：执行任务补丁测试；不自主修改 agent | [原始入口](https://arxiv.org/abs/2310.06770) |
| Terminal-Bench | Terminal-Bench：终端任务与外部验证；不自主改写 agent | [原始入口](https://github.com/laude-institute/terminal-bench) |
| ClawBench | ClawBench：真实网页任务与可回放轨迹 | [原始入口](https://arxiv.org/abs/2604.08523) |
| HAL | HAL：评测编排、成本与排行榜基础设施 | [原始入口](https://arxiv.org/abs/2510.11977) |
| Let's Verify Step by Step | Let’s Verify Step by Step：训练过程奖励模型，发布过程监督数据；不是 agent 自改进器 | [原始入口](https://arxiv.org/abs/2305.20050) |
| Generative Verifiers (GenRM) | GenRM：训练生成式 verifier 权重，用于筛选/评分 | [原始入口](https://arxiv.org/abs/2408.15240) |
| LLMs Cannot Self-Correct Reasoning Yet | 研究模型内在自纠错的效果；不等于可部署改进器 | [原始入口](https://arxiv.org/abs/2310.01798) |
| Misevolution | Misevolution：研究权重/记忆/工具/工作流演化风险；实验资产不是通用无退化系统 | [原始入口](https://arxiv.org/abs/2509.26354) |
| Defining and Characterizing Reward Hacking | 代理奖励与真实奖励关系的形式化分析 | [原始入口](https://arxiv.org/abs/2209.13085) |
| Scaling Laws for Reward Model Overoptimization | 奖励模型过度优化研究；涉及策略权重优化实验 | [原始入口](https://arxiv.org/abs/2210.10760) |
| Specification Gaming: the Flip Side of AI Ingenuity | 目标漏洞案例分析；用于评测器设计 | [原始入口](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) |
| Sycophancy to Subterfuge | 奖励篡改研究；涉及训练与对奖励机制的攻击行为 | [原始入口](https://arxiv.org/abs/2406.10162) |
| Monitoring Reasoning Models for Misbehavior | 推理监测及规避风险研究；涉及训练/监测 | [原始入口](https://arxiv.org/abs/2503.11926) |
| AI Agents That Matter | agent 评测有效性与成本分析 | [原始入口](https://arxiv.org/abs/2407.01502) |
| Many SWE-bench-Passing PRs Would Not Be Merged into Main | 测试通过与真实可合并性的差异报告 | [原始入口](https://metr.org/blog/)（站点入口，具体报告未确认） |
| Leakage and the Reproducibility Crisis in ML-based Science | 数据泄漏与复现研究 | [原始入口](https://arxiv.org/abs/2207.07048) |
| AgentHarm | AgentHarm：测试拒绝与任务能力；不自主修改 agent | [原始入口](https://arxiv.org/abs/2410.09024) |
| A Survey on Self-Evolution of Large Language Models | LLM 自演化综述；非具体更新实现 | [原始入口](https://arxiv.org/abs/2404.14387) |
| A Survey of Context Engineering for Large Language Models | 上下文工程综述；非具体更新实现 | [原始入口](https://arxiv.org/abs/2507.13334) |
| Automated Design of Agentic Systems: A Survey | agent 自动设计综述；非具体更新实现 | [原始入口](https://www.preprints.org/)（站点入口，具体报告未确认） |
| Agent Harness for Large Language Model Agents: A Survey | harness 综述与资源索引；非自主改进器 | [原始入口](https://github.com/Gloriaameng/Awesome-Agent-Harness) |
| HAT | HAT：训练适应可变 harness 的 agent；人工审核的 skills/hooks/prompt/tool 修改与模型训练相区分 | [原始入口](https://arxiv.org/abs/2608.15763) |

## 相关领域：框架与模型侧方法

以下是相关方法的机制层标签，未逐个核查其源码；与上文关键源码核查项目分开。

| 方法 | 主要变化 | 原始资料 |
| --- | --- | --- |
| ReAct | 运行时追加推理/动作/观察轨迹；固定执行范式 | [论文](https://arxiv.org/abs/2210.03629) |
| Self-Refine | 修改当前任务答案文本；不是直接改持久 skill | [论文](https://arxiv.org/abs/2303.17651) |
| ReWOO | 生成计划和工具调用；执行框架，不默认自改写 | [论文](https://arxiv.org/abs/2305.18323) |
| SWE-agent | 生成任务仓库补丁；默认目标不是自身 harness | [论文](https://arxiv.org/abs/2405.15793) |
| OpenHands | 任务代码/文件；框架本身不等于自动自改进方法 | [论文](https://arxiv.org/abs/2407.16741) |
| CodeAct | 以代码作为 action；任务环境代码而非自动改自身 | [论文](https://arxiv.org/abs/2402.01030) |
| Agentless | 定位/修复任务仓库代码；不是自改写 agent | [论文](https://arxiv.org/abs/2407.01489) |
| AutoGen | 多 agent 编排与消息；需另接更新机制 | [论文](https://arxiv.org/abs/2308.08155) |
| MetaGPT | 角色/SOP 执行与软件产物；需另接自演化优化器 | [论文](https://arxiv.org/abs/2308.00352) |
| MemGPT | 运行时记忆/上下文状态；不等于动态改源码 | [论文](https://arxiv.org/abs/2310.08560) |
| AIOS | agent 调度与运行基础设施；非默认 RSI | [论文](https://arxiv.org/abs/2403.16971) |
| MCP | 工具通信协议/接口；协议自身不学习 | [论文](https://arxiv.org/abs/2503.23278) |
| SPIN | 自对弈数据与目标模型权重 | [论文](https://arxiv.org/abs/2401.01335) |
| Self-Rewarding LMs | 偏好数据、奖励与模型权重 | [论文](https://arxiv.org/abs/2401.10020) |
| Absolute Zero / AZR | 生成任务/验证反馈与模型 RL 权重 | [论文](https://arxiv.org/abs/2505.03335) |
| R-Zero | 任务生成者/解题者的训练与权重 | [论文](https://arxiv.org/abs/2508.05004) |
| TTRL | 测试时 RL 更新模型权重 | [论文](https://arxiv.org/abs/2504.16084) |
| DeepSeek-R1 | 推理模型 RL/SFT 权重；官方发布权重不等于完整训练源码 | [论文](https://arxiv.org/abs/2501.12948) |
| DeepSeekMath / GRPO | 数学模型权重与 RL 优化方法；不是独立 skill 更新器 | [论文](https://arxiv.org/abs/2402.03300) |
| STaR | 自生成推理数据与微调权重 | [论文](https://arxiv.org/abs/2203.14465) |
| Self-Instruct | 合成指令数据与后续微调权重 | [论文](https://arxiv.org/abs/2212.10560) |
| ReST^EM | 迭代生成/筛选数据与模型微调权重 | [论文](https://arxiv.org/abs/2312.06585) |

实践文章：[Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)、[Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)。它们是设计参考，没有自主修改对象，本次未进行实现核查。

## 面向“新场景提升、旧场景不退化”的开发建议

以下是基于上述机制形成的项目设计建议，尚未在你的项目中实测。

### 建议先做的开源 MVP

第一版固定目标模型及工具接口，支持两个明确的编辑面：**文本 skill 更新**和**有界 Python hook 补丁**。前者借鉴 gskill/GEPA，后者借鉴 Harness-R1；复杂的自身代码改写和权重训练可在评测可信后逐步加入。

| 模块 | 输入/输出 | 参考机制 |
| --- | --- | --- |
| Trace collector | 场景、skill 版本、路由、工具调用、结果 | 失败轨迹作为可解释反馈 |
| Candidate editor | 局部 skill diff 或 hook patch | gskill/GEPA、Harness-R1 |
| Asset registry | 文本/代码 skill、依赖、适用条件、哈希 | Voyager、SkillWeaver、MCE |
| Validator | schema、语法、允许的编辑面与回归结果 | Harness-R1、Self-Harness |
| Selector | 在旧场景约束内选择新场景收益更好的候选 | 约束优化；不能只按总平均分 |
| Release registry | 完整配置版本、接受理由、回滚目标 | 版本档案、review 与可恢复发布 |

```mermaid
flowchart TD
    A[新场景失败轨迹] --> B[候选 skill diff 或 hook patch]
    B --> C[静态校验与隔离执行]
    C --> D[旧场景回归 + 新场景验证]
    D --> E{满足旧场景约束与预算?}
    E -->|否| F[拒绝并保留旧版本]
    E -->|是| G[冻结候选与配置]
    G --> H[独立留出审计]
    H --> I{证据充分?}
    I -->|否| F
    I -->|是| J[版本发布与监测]
    J --> K[退化时回滚]
```

### 回归门禁需要保护什么

1. **完整系统状态**：skill、hook、共享提示词、路由、模型参数、依赖和记忆快照。只保留旧 skill 文件不能保证旧行为不变。
2. **逐任务与逐场景结果**：记录旧成功→新失败；新场景收益不能抵消关键旧场景的失败。
3. **随机性**：同条件成对重复，报告成功率差值和不确定性；证据不足不能当作零退化。
4. **真正独立的审计集**：优化器不能读取最终审计案例/失败轨迹；反复用于选候选的“held-out”集实际上成为验证反馈。
5. **路由和组合**：新增 skill 也可能改变旧任务的检索与触发，必须测试全流程。
6. **成本**：部署 token、延迟、工具调用与优化预算分别记录；增加大量尝试可能解释分数提升。

有限测试只能支持“在这些场景与统计条件下没有观察到/没有支持退化”的结论，不能保证所有未来旧场景永不退化。不要把任何项目的总体提升写成这种保证。

### 项目条目的推荐结构

```json
{
  "name": "example",
  "artifact_type": ["skill_text", "runtime_hook"],
  "edited_files": ["skills/example/SKILL.md"],
  "trained_component": "none",
  "target_model_frozen": true,
  "evidence": {"repository": "...", "commit": "...", "path": "..."},
  "verification": "static_key_path_checked",
  "old_scenario_regression": "not_tested",
  "cross_scenario_generalization": "not_tested"
}
```

使用独立字段记录编辑对象、训练对象和验证状态，避免“改 skills / 改 hook / 训练工程师”这些动作被项目名称掩盖。

<a id="citation"></a>
## 如何引用

引用本索引的分类框架时，请注明项目名称、仓库地址、所用提交 SHA 和访问日期，并链接对应类别或方法。GitHub 文件页按 `y` 可切换到固定提交链接。引用方法本身或性能结论时，请同时引用条目关联的原论文／官方资料。

建议格式：`Awesome RSI Classified，RSI 与自改进 Agent 技术分类索引，https://github.com/jordanking211/awesome-rsi-classified，提交 <SHA>，访问日期 <YYYY-MM-DD>。`

内容修订见 [CHANGELOG.md](CHANGELOG.md)。文档修订日期不代表所有项目均已重新核查。

## 使用与维护边界

- 本文是分类与开发参考，链接源项目而不复制其实现。
- 各实现、模型、数据有各自许可证。尤其第三方复现、自定义许可证和只公开权重的项目需要分别标明。
- 更新条目时复查固定提交的实际写回/训练路径；不能只读 README 标题就提高证据等级。
- 鼓励补充负结果、旧任务翻转、成本和适用范围，比新增没有验证状态的项目名称更有价值。
