# Awesome RSI Classified — A Taxonomy of RSI and Self-Improving Agents

[中文](README.md) | **English**

> An index of Recursive Self-Improvement (RSI) and related self-improving agent methods, classified by what systems actually modify, with papers and source evidence.

This maintained taxonomy and research index maps current self-improvement approaches, representative methods, and their boundaries. Its nine modification targets cover prompts, memory, skills, workflows, hooks, agent source code, task programs, model weights, and research artifacts. Engineering and regression-evaluation guidance is supplementary reading.

Initial review date: 2026-10-07. Later additions and re-inspections use the review dates and pinned commits stated in their entries. Projects are organized by the objects they modify, using key source paths and original papers/official materials as classification evidence.

## Start with your question

| Question | Where to look and what to check |
| --- | --- |
| Can an agent improve without training model weights? | Explore [prompts](#prompt), [memory](#memory), [skills](#skills), and [workflows](#workflow). Check each entry's modification target and weight boundary; effectiveness requires separate evaluation evidence. |
| How does changing an agent's own code differ from generating a better task program? | Compare [self-modification](#selfcode) with [task-program evolution](#program): the former changes the execution or improvement system, while the latter changes a task solution. Establishing recursion also requires examining subsequent improvement. |
| How reliable is a method's classification or claimed improvement? | Read its source findings and inspection boundaries, then follow the original sources. The [review methodology](#coverage) and [evaluation resources](#evaluations) distinguish classification evidence from effectiveness evidence. |

## Reading guide

- [Classification method and RSI scope](#taxonomy-method)
- [Classification guide: prompts, memory, skills, and recursion](docs/CLASSIFICATION_GUIDE.en.md)
- [Coverage and review methodology](#coverage)
- [Nine modification targets and their meanings](#taxonomy)
- [Method overview and evidence status](#overview)
- [Which methods approach recursive self-improvement?](#recursive-boundary)
- [Evaluation, verification, and risk resources](#evaluations)
- [How to cite](#citation) · [Contributions and corrections](CONTRIBUTING.md)

<a id="taxonomy-method"></a>
## Classification method and RSI scope

**This index first asks what a system actually changes.** This is a lens for comparing implementation mechanisms, not a universal definition of RSI, a capability ranking, or a claim of exhaustive coverage. The nine categories are not successive levels of capability.

- **The unit of classification is a method and the inspected implementation path.** A framework may contain multiple optimizers; findings about one optimizer do not apply to the entire framework.
- **The primary modification target determines placement.** When several assets change, retain one primary category and document the others in the entry. Distinguish training-time changes from runtime changes.
- **Self-improvement does not automatically establish recursive self-improvement.** Prompt updates, skill accumulation, and task-program evolution are included as related techniques. Assessing recursion also requires checking whether the improver changes and whether the changed improver participates in later improvement. Self-modifying code alone does not demonstrate sustained capability gains.
- **Classification evidence and effectiveness evidence are separate.** Source write-back locations can support a modification-target classification, but cannot alone establish performance gains, cross-task generalization, or absence of regressions.

Feedback sources, optimization stages, weight training, and evaluation loops are additional comparison dimensions rather than the same classification axis. Consult each entry's inspection boundaries and original sources for specific conclusions.

<a id="coverage"></a>

## Coverage and review methodology

- Includes **83 method entries and 38 evaluation/background entries**, plus **22 related methods and 2 practical articles**.
- Different methods in the same repository are described separately; repository counts and method counts are distinct.
- Where an implementation could be located, key functions, edit/write-back locations, training entry points, or candidate-execution code were read at pinned commits. “Source inspection” means checking key static paths, **rather than a complete code audit or experimental reproduction**.
- Source was only downloaded/read. Projects were not installed, agents were not executed, models were not trained, and performance was not reproduced. A directory, a README claiming open source, or released model weights does not establish that complete training/search code is available.
- Entries without a confirmed author implementation retain paper-level classifications and are marked unverified. This describes the outcome of this review, rather than asserting that no code exists anywhere.
- A method can modify several objects. Each is placed in one primary group by its main deployment/optimization artifact; additional objects remain documented. Training-time and runtime changes are recorded separately.

<a id="taxonomy"></a>
## Engineering meaning of modification targets

| Category | Assets that actually change | Common stored forms | Distinctions to preserve |
| --- | --- | --- | --- |
| Prompts, instructions, and examples | Instructions, examples, text parameters | Prompts, configuration strings | Language gradients do not necessarily update LLM weights |
| Context, experience, and procedural memory | Experience rules, reflections, procedure descriptions, retrieval entries | JSON, text, vector stores | Workflow memory is not necessarily an executable workflow |
| Skill files, executable skills, and tool libraries | Skill descriptions or reusable functions/APIs | SKILL.md, Python/JS, tool schemas | Label textual and executable skills separately |
| Workflows, module composition, and graph/controller parameters | Control flow, nodes, topology, module combinations, routing parameters | graph.py, DAGs, controller checkpoints | Graph parameters are distinct from base LLM weights |
| Runtime hooks, action validation, and intervention | Intervention functions executed during lifecycle events | Python hooks, patch JSON | Generating hints is only one possible hook function |
| Agent / harness / optimizer source code | Agent, harness, or improver implementation | Git diffs, function replacements, versioned commits | Changing a task solution is distinct from modifying oneself |
| Target-task programs and algorithms | Algorithms/implementations solving the target task | Functions, scripts, compute kernels | Program evolution does not necessarily constitute recursive self-improvement |
| Model weights and updates coupled with weight training | Model weights and code/data updates coupled with weight training | Checkpoints, adapters, training data | Graph/controller parameters belong to the workflow category; identify which model is trained |
| Research artifacts, experiment code, and synthetic data | Hypotheses, experiments, papers, questions/data | Code, reports, datasets | A research loop does not necessarily rewrite the research agent |

RSI means Recursive Self-Improvement here. Prompt optimization, skill accumulation, and automatic agent design are useful references, but they do not all demonstrate a recursive loop in which the optimizer itself becomes increasingly capable.

<a id="overview"></a>
## Project overview

The Category column uses exactly the same names as the table above and the detailed section headings below. Specific modified objects describes the actual changing assets. Projects may involve several objects; the primary artifact determines the category, while other changes appear in the remaining columns and project details.

| Project | Category | Specific modified objects | Weight changes / inspection boundary | Evidence status |
| --- | --- | --- | --- | --- |
| APE | [Prompts, instructions, and examples](#prompt) | Task-instruction strings | Prompt generation and evaluation do not fine-tune the target model | Key source paths statically inspected |
| OPRO | [Prompts, instructions, and examples](#prompt) | Natural-language instruction candidates | Instruction search uses model inference rather than gradient-based LLM training | Key source paths statically inspected |
| EvoPrompt | [Prompts, instructions, and examples](#prompt) | A population of prompts | The inspected evolution loop updates a population of strings | Key source paths statically inspected |
| Promptbreeder | [Prompts, instructions, and examples](#prompt) | Task prompts and mutation prompts that modify task prompts | The inspected third-party implementation does not train the LLM | Key source paths in a third-party implementation inspected |
| ProTeGi | [Prompts, instructions, and examples](#prompt) | Task prompts | Textual gradients are language feedback rather than target LLM parameter gradients | Key source paths statically inspected |
| DSPy | [Prompts, instructions, and examples](#prompt) | Module instructions, signature instructions, and few-shot demonstrations | This inspection covers MIPROv2; DSPy also has other training-based optimizers | Key source paths statically inspected |
| MIPROv2 | [Prompts, instructions, and examples](#prompt) | Combinations of multi-module instructions and few-shot examples | The inspected version searches candidates with Bayesian optimization without training the task LLM | Key source paths statically inspected |
| TextGrad | [Prompts, instructions, and examples](#prompt) | Text Variables with requires_grad, such as prompts, answers, or code strings | Textual gradients are distinct from LLM weight gradients | Key source paths statically inspected |
| GEPA | [Prompts, instructions, and examples](#prompt) | Text components in candidate dictionaries; adapters can interpret them as prompts, skills, code, etc. | The reflective-search core does not perform gradient updates to the task LLM | Key source paths statically inspected |
| Siwah | [Prompts, instructions, and examples](#prompt) | Automatic candidates can edit prompts, tool guidance, skills, configuration and other harness data. A separate gate accepts externally supplied core-code patches | The configured model proposes candidates by inference. No weight training found in this path | Author source statically inspected; evaluation not run |
| Reflexion | [Context, experience, and procedural memory](#memory) | Reflection text and episodic experience context | The inspected path uses LLM inference without training the target model | Key source paths statically inspected |
| ExpeL | [Context, experience, and procedural memory](#memory) | Experience rules, historical trajectories, and retrieved examples | The experience-learning path does not update target LLM weights | Key source paths statically inspected |
| Dynamic Cheatsheet | [Context, experience, and procedural memory](#memory) | Dynamic cheatsheet text | Test-time text-memory updates are distinct from fine-tuning | Key source paths statically inspected |
| ACE | [Context, experience, and procedural memory](#memory) | Playbook experience entries and metadata | The inspected curator uses API inference | Key source paths statically inspected |
| ReasoningBank | [Context, experience, and procedural memory](#memory) | Reasoning experience induced from successes and failures | The inspected induction path uses inference calls | Key source paths statically inspected |
| Agent Workflow Memory (AWM) | [Context, experience, and procedural memory](#memory) | Natural-language workflow memory | Induction and retrieval do not train the target LLM | Key source paths statically inspected |
| Memp | [Context, experience, and procedural memory](#memory) | Procedural-memory documents: steps, strategies, and trajectory summaries | The inspected memory path does not update target LLM weights | Key source paths statically inspected |
| AgentRxiv | [Context, experience, and procedural memory](#memory) | A shared paper repository, retrieval context, and research reports | The shared-knowledge path was inspected; it does not train agent weights | Key source paths statically inspected |
| MCE | [Skill files, executable skills, and tool libraries](#skills) | A context-engineering SKILL.md and the context files/code produced by its execution | The inspected path edits files through an external agent, without training the base model here | Key source paths statically inspected |
| Alita | [Skill files, executable skills, and tool libraries](#skills) | Dynamic MCP tool code and a reusable tool library described in the paper | Paper-level mechanism classification; implementation unconfirmed | Paper/documentation; core source unverified |
| ALTK-Evolve | [Context, experience, and procedural memory](#memory) | Trajectory-derived guideline memory, consolidation and task-based retrieval | No model weight training in inspected path | Key source paths inspected; no per-task non-regression guarantee |
| S-Code | [Context, experience, and procedural memory](#memory) | Experiences distilled from checks that pass after edits; optional shared Skills | Fixed models and agent code; approval or evaluation controls retrieval | Author integration branches statically inspected; limited regression gate |
| MixUA | [Context, experience, and procedural memory](#memory) | Lessons distilled from user-agent trajectories, each stored under a user-agent pair, user, agent, or global scope | The paper updates memory without retraining the base LLM; no author implementation is public yet | Paper/documentation; core source unverified |
| Voyager | [Skill files, executable skills, and tool libraries](#skills) | Executable JavaScript skills, skill descriptions, and a retrieval library | The skill-accumulation path does not fine-tune the LLM | Key source paths statically inspected |
| SkillWeaver | [Skill files, executable skills, and tool libraries](#skills) | Python/API skill functions for web interaction and a knowledge base | The inspected exploration/storage path generates code through inference | Key source paths statically inspected |
| CORAL | [Skill files, executable skills, and tool libraries](#skills) | Research-attempt code, shared notes, and reusable skill directories | Inspected skill sharing does not imply LLM weight updates | Key source paths statically inspected |
| gskill | [Skill files, executable skills, and tool libraries](#skills) | Skill-description text in best_skills.txt, injectable into prompts/skill files | GEPA searches text rather than fine-tuning the target coding agent | Key source paths statically inspected |
| SkillHone | [Skill files, executable skills, and tool libraries](#skills) | Whole skill bundles and tests; additional decision history | External editor inference; no weight training in inspected paths | Key source paths statically inspected (2026-10-10) |
| skill-up / skill-upper | [Skill files, executable skills, and tool libraries](#skills) | SKILL.md, supporting files, and evaluation cases | External agent editing; no weight training in inspected paths | Key source paths statically inspected (2026-10-11) |
| SkillAdam | [Skill files, executable skills, and tool libraries](#skills) | One SKILL.md; auxiliary optimization memory and edit budget | Inference edits text; not Adam training of model weights | Key source paths statically inspected (2026-10-12) |
| EviSkill | [Skill files, executable skills, and tool libraries](#skills) | Markdown skills; auxiliary evidence cards and provisional edits | Inference edits skills; action/editor weights unchanged | Key source statically inspected; license unconfirmed (2026-10-14) |
| Cortex | [Skill files, executable skills, and tool libraries](#skills) | SKILL.md and text rules; auxiliary loading scopes | Inference, no weight training; repeated controls and per-task regression gates | Key source paths statically inspected (2026-10-17) |
| EvoSkill v2 | [Skill files, executable skills, and tool libraries](#skills) | SKILL.md and optional scripts; persistent evolver session and version-bound rollouts | No model weight training | Key source paths inspected; no score-based rejection |
| The Trinity | [Skill files, executable skills, and tool libraries](#skills) | Versioned capability modules: prompts and JavaScript functions; pre-evaluation text skills | No weight training in inspected paths | Key source inspected; no local performance rejection gate |
| SkillOpt | [Skill files, executable skills, and tool libraries](#skills) | Bounded edits to one skill document; best version saved | Executor and optimizer weights stay fixed | Author code inspected; aggregate validation gate |
| Hermit (ASPIRE adapter) | [Skill files, executable skills, and tool libraries](#skills) | Markdown entries in a shared robot skill library, revised by an Evolver and verifier | Third-party ASPIRE adaptation; example uses Codex/GLM 5.3 Flash inference, with no model-weight training | Pinned source statically inspected; experiments not reproduced |
| Hermes Agent | [Skill files, executable skills, and tool libraries](#skills) | Agent-created/edited SKILL.md and supporting files; curator tracks usage, lifecycle states, and recoverable archives | Inference with the user-configured model; no weight training in the skill-learning/curator path | Official source statically inspected (v0.23.1); no functional regression experiments |
| yoyo-evolve | [Skill files, executable skills, and tool libraries](#skills) | Revision, creation and retirement of agent-authored SKILL.md files and skill journal | Model inference edits files. No weight training found | Author source statically inspected; experiments not run |
| ADAS / Meta Agent Search | [Workflows, module composition, and graph/controller parameters](#workflow) | Implementation code for a new agent's forward() method | The inspected Meta Agent Search uses fixed models to generate code | Key source paths statically inspected |
| AFlow | [Workflows, module composition, and graph/controller parameters](#workflow) | Workflow graph.py and node prompts | Workflow search does not fine-tune the target LLM | Key source paths statically inspected |
| GPTSwarm | [Workflows, module composition, and graph/controller parameters](#workflow) | Node prompts and edge-connection probabilities/graph parameters | Graph-structure parameters receive gradient updates; these are distinct from base LLM weights | Key source paths statically inspected |
| AgentSquare | [Workflows, module composition, and graph/controller parameters](#workflow) | Code and combinations of planning, reasoning, memory, and tool-use modules | The inspected search generates candidate modules through inference | Key source paths statically inspected |
| MaAS | [Workflows, module composition, and graph/controller parameters](#workflow) | Query-conditioned architecture-controller parameters and agentic operators | Controller/architecture-distribution parameters are trained, rather than base task LLM weights | Key source paths statically inspected |
| MASS | [Workflows, module composition, and graph/controller parameters](#workflow) | Local/global prompts and multi-agent topology | The paper describes joint search; an author implementation was not located in this review | Paper/documentation; core source unverified |
| EvoAgent | [Workflows, module composition, and graph/controller parameters](#workflow) | Agent role/function configurations, prompts, and population composition | The inspected example generates agent configurations through inference | Key source paths statically inspected |
| Agent Symbolic Learning | [Workflows, module composition, and graph/controller parameters](#workflow) | Node prompts, SOP/workflows, and symbolic toolkit configurations | Language feedback optimizes symbolic components rather than automatically training the base LLM | Key source paths statically inspected |
| AutoHarness | [Runtime hooks, action validation, and intervention](#hooks) | Environment-specific action-legality check functions or direct action-policy code | The paper concerns harness synthesis; future base-model distillation is a subsequent direction | Paper/documentation; core source unverified |
| Harness-R1 | [Runtime hooks, action validation, and intervention](#hooks) | Python lifecycle hooks | The engineer model is trained with SFT/GRPO; the target agent is frozen within the same stage | Key source paths statically inspected |
| STOP | [Agent / harness / optimizer source code](#selfcode) | Source code of the improve_algorithm optimizer itself | Recursive code improvement, with model inference weights kept external | Key source paths statically inspected |
| Gödel Agent | [Agent / harness / optimizer source code](#selfcode) | Runtime Python function, class, or module logic | The inspected self-modification path does not train the LLM | Key source paths statically inspected |
| Darwin Gödel Machine (DGM) | [Agent / harness / optimizer source code](#selfcode) | The coding agent's own source, tools, and control logic | The inspected self-improvement path changes code without base LLM training | Key source paths statically inspected |
| SICA | [Agent / harness / optimizer source code](#selfcode) | The current coding agent's codebase | The inspected loop selects agent versions and then improves/evaluates code | Key source paths statically inspected |
| Meta-Harness | [Agent / harness / optimizer source code](#selfcode) | Harness source around a fixed model: context, retrieval, execution flow, etc. | The inspected example keeps the base model fixed and searches wrapper code | Key source paths statically inspected |
| Self-Harness | [Agent / harness / optimizer source code](#selfcode) | Prompts, skills, subagents, runtime recovery, and other components exposed by repo_baseline.py | The public description keeps the model and evaluator fixed | Key source paths statically inspected |
| Hyperagents | [Agent / harness / optimizer source code](#selfcode) | Task-agent and meta-agent codebases | The inspected path edits code through model tool calls | Key source paths statically inspected |
| Ouroboros | [Agent / harness / optimizer source code](#selfcode) | Agent core source and reviewed successor versions | The inspected evolution mechanism updates code/commits | Key source paths statically inspected |
| Harness² | [Agent / harness / optimizer source code](#selfcode) | Restricted harness tree: instructions, skills/scripts, subagents, hooks/plugins, plus accumulated experience | Inference-time component edits; no target-model or improver weight training | Key source paths statically inspected; baseline excluded from final selection |
| AnyRSI (formerly OpenRSI) | [Agent / harness / optimizer source code](#selfcode) | Versioned agent-harness code; optionally coupled with prompts, memory, executable skills, and target-model checkpoints | Proposers can edit the harness; weight training is an optional separate component; gates/guards/splits are not evolved | Official source statically inspected at a pinned commit; recent experiments not reproduced |
| AntOmniEvo (Terminus-KIRA) | [Agent / harness / optimizer source code](#selfcode) | Terminus-KIRA agent source, with coupled skill/script edits | Inference-based file edits without weight training | Key source paths inspected; classification scoped to example |
| AlphaEvolve | [Target-task programs and algorithms](#program) | Problem-solving algorithms/programs, such as mathematical constructions and compute kernels | The original method primarily searches programs; base LLM training was not confirmed here | Paper/documentation; core source unverified |
| FunSearch | [Target-task programs and algorithms](#program) | The body of a designated function to evolve | The inspected open core uses LLM sampling and program scoring | Key source paths statically inspected |
| ShinkaEvolve | [Target-task programs and algorithms](#program) | Target program code; optional evolution of mutation/system prompts | The program-evolution core is distinct from base LLM training | Key source paths statically inspected |
| ThetaEvolve | [Target-task programs and algorithms](#program) | Target programs and the program-generation policy | Includes evolution and RL-training directions; actual trained parameters depend on configuration | Key source paths statically inspected |
| ELM | [Target-task programs and algorithms](#program) | Program populations and code diffs; the paper also has a phase training models on evolved data | Separate the search implementation from subsequent training phases in the paper | Key source paths statically inspected |
| OpenEvolve | [Target-task programs and algorithms](#program) | Source of the program being optimized and its candidate population | The inspected core generates code variants through LLM calls without base LLM training | Key source paths statically inspected |
| TimeRSI | [Target-task programs and algorithms](#program) | Forecast programs and helpers; auxiliary routing/blend configurations | TimesFM and coding model frozen; CPU experts may fit historical data | Key source paths statically inspected (2026-10-16) |
| MemAct | [Model weights and updates coupled with weight training](#weights) | A trained memory-management policy; runtime messages and working memory | Actor weights are trained; runtime actions also edit/prune context | Key source paths statically inspected |
| ScoreFlow | [Model weights and updates coupled with weight training](#weights) | Workflow-generator model weights and generated workflow code | The generator is trained with DPO; this is more than workflow search without weight updates | Key source paths statically inspected |
| FlowReasoner | [Model weights and updates coupled with weight training](#weights) | A query-level workflow-generator model and its generated workflows | The authors describe SFT and RL updates to the meta-agent; training implementation was not confirmed in the inspected key files | Runtime source inspected; training supported by documentation only |
| SIA | [Model weights and updates coupled with weight training](#weights) | Harness/target-agent code and optional RL weight-update processes | Harness and weights are separate modes; both need not change in every round | Key source paths statically inspected |
| G-Skill | [Model weights and updates coupled with weight training](#weights) | Persistent state-transition graphs that derive Task/Step Skills plus RL policy weights | Evolves the skill graph and trains the acting policy with GRPO/GraphGPO | Author source inspected (2026-12-22); no old-task non-regression guarantee |
| SEAL | [Model weights and updates coupled with weight training](#weights) | Self-generated training data/update configurations and adapted model weights | The inner loop adapts the model; the outer loop learns a self-edit generation policy | Key source paths statically inspected |
| CycleResearcher | [Model weights and updates coupled with weight training](#weights) | Research-paper generator/reviewer model weights; paper text at runtime | The paper involves training; the inspected public entry point primarily loads models and runs inference | Runtime source inspected; training supported by documentation only |
| Self-HPO | [Model weights and updates coupled with weight training](#weights) | Runtime mechanisms in agent.py and policy model weights | The same policy proposes harness edits and is then trained with GRPO | Key source paths statically inspected; some task regressions allowed |
| TinyAstral | [Model weights and updates coupled with weight training](#weights) | Distills 0.8B–4B students after teacher-harness evolution | Qwen3.8-Flash-Next teacher frozen during evolution; then full fine-tuning of Qwen3.5 students (vision tower/aligner frozen) | Pinned source inspection (2026-11-09) |
| Sage Evolve | [Model weights and updates coupled with weight training](#weights) | Training checkpoints, experiment tree and memory, evaluation items, execution-strategy skills | Acting model receives SFT; evaluation side expands independently from black-box aggregate feedback | Author source inspected (2026-12-23); cross-version gains do not guarantee zero regression per task |
| The AI Scientist-v2 | [Research artifacts, experiment code, and synthetic data](#research) | Experiment implementation code, experiment-tree nodes, results, and paper artifacts | Experiments may train the research subject, which is distinct from training the scientist agent | Key source paths statically inspected |
| Dolphin | [Research artifacts, experiment code, and synthetic data](#research) | Research ideas, experiment implementations, and feedback records | Separate experiment-model training from training the Dolphin agent itself | Key source paths statically inspected |
| NovelSeek / InternAgent | [Research artifacts, experiment code, and synthetic data](#research) | Research plans, experiment code, and historical ideas/experience | Research tasks may train models; this does not imply fine-tuning the base agent in every round | Key source paths statically inspected |
| AI co-scientist | [Research artifacts, experiment code, and synthetic data](#research) | Research hypotheses, reviews, and ranked candidates | Paper-level mechanism classification; the author's core implementation is unconfirmed | Paper/documentation; core source unverified |
| AIDE | [Research artifacts, experiment code, and synthetic data](#research) | ML experiment scripts for task solutions and a search tree | It trains the model under study, rather than the AIDE agent | Key source paths statically inspected |
| Autodata | [Research artifacts, experiment code, and synthetic data](#research) | Synthetic tasks/questions/rubrics; the outer loop can also modify the data-generation harness | Official descriptions also include downstream model training on generated data | Official materials reviewed; core implementation unverified |
| ResearchAgent | [Research artifacts, experiment code, and synthetic data](#research) | Research-problem, method, and experiment-design text | The inspected pipeline generates and reviews through model calls without LLM training | Key source paths statically inspected |

## Details by modification target

[Prompts, instructions, and examples](#prompt) · [Context, experience, and procedural memory](#memory) · [Skill files, executable skills, and tool libraries](#skills) · [Workflows, module composition, and graph/controller parameters](#workflow) · [Runtime hooks, action validation, and intervention](#hooks) · [Agent / harness / optimizer source code](#selfcode) · [Target-task programs and algorithms](#program) · [Model weights and updates coupled with weight training](#weights) · [Research artifacts, experiment code, and synthetic data](#research)

<a id="prompt"></a>

### Prompts, instructions, and examples

#### APE

[Paper / original description](https://arxiv.org/abs/2211.01910) · [Public repository](https://github.com/keirp/automatic_prompt_engineer) · [Inspected entry: automatic_prompt_engineer/ape.py](https://github.com/keirp/automatic_prompt_engineer/blob/eac521c79a78965245ce7745dcc9f6b0792c7ec7/automatic_prompt_engineer/ape.py)

- **Primary modification**: Task-instruction strings.
- **Weight boundary**: Prompt generation and evaluation do not fine-tune the target model.
- **Source / material findings**: ape.py calls generate_prompts and then evaluates candidate instructions.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### OPRO

[Paper / original description](https://arxiv.org/abs/2309.03409) · [Public repository](https://github.com/google-deepmind/opro) · [Inspected entry: opro/optimization/optimize_instructions.py](https://github.com/google-deepmind/opro/blob/a76bdce2cbf6d4a0d1e570a6fcfe17be9c2abdd7/opro/optimization/optimize_instructions.py)

- **Primary modification**: Natural-language instruction candidates.
- **Weight boundary**: Instruction search uses model inference rather than gradient-based LLM training.
- **Source / material findings**: optimize_instructions.py configures scorer/optimizer models and instruction search. The repository also contains numerical optimization examples; this classification concerns its prompt method.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### EvoPrompt

[Paper / original description](https://arxiv.org/abs/2309.08532) · [Public repository](https://github.com/beeevita/EvoPrompt) · [Inspected entry: evoluter.py](https://github.com/beeevita/EvoPrompt/blob/94caff336555df99acc5c338c7930c40cc550ad9/evoluter.py)

- **Primary modification**: A population of prompts.
- **Weight boundary**: The inspected evolution loop updates a population of strings.
- **Source / material findings**: evoluter.py generates new_pop and replaces or selects population members after evaluation.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Promptbreeder

[Paper / original description](https://arxiv.org/abs/2309.16797) · [Public repository](https://github.com/dylski/promptbreeder) · [Inspected entry: mutator.py](https://github.com/dylski/promptbreeder/blob/e707e1e71fa89c27c26728b1af44836d700214d9/mutator.py)

- **Primary modification**: Task prompts and mutation prompts that modify task prompts.
- **Weight boundary**: The inspected third-party implementation does not train the LLM.
- **Source / material findings**: mutator.py accepts current_task_prompt/current_mutation_prompt and includes hypermutation. This is a minimal third-party reproduction, rather than author code.
- **Evidence status**: Key source paths in a third-party implementation inspected; no experiments were run.

#### ProTeGi

[Paper / original description](https://arxiv.org/abs/2305.03495) · [Public repository](https://github.com/microsoft/LMOps) · [Inspected entry: prompt_optimization/optimizers.py](https://github.com/microsoft/LMOps/blob/6f53ef41c951de0962bbf27fe3f5819eabc8ce0e/prompt_optimization/optimizers.py)

- **Primary modification**: Task prompts.
- **Weight boundary**: Textual gradients are language feedback rather than target LLM parameter gradients.
- **Source / material findings**: prompt_optimization/optimizers.py expands new_prompts using error feedback; main.py searches and evaluates candidates.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### DSPy

[Paper / original description](https://arxiv.org/abs/2310.03714) · [Public repository](https://github.com/stanfordnlp/dspy) · [Inspected entry: dspy/teleprompt/mipro_optimizer_v2.py](https://github.com/stanfordnlp/dspy/blob/bc8af7ed3d5ee0b892211e5c03274396442a413c/dspy/teleprompt/mipro_optimizer_v2.py)

- **Primary modification**: Module instructions, signature instructions, and few-shot demonstrations.
- **Weight boundary**: This inspection covers MIPROv2; DSPy also has other training-based optimizers.
- **Source / material findings**: The compiler sets predictor instructions and demos. One optimizer's behavior cannot be generalized to the entire DSPy framework.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### MIPROv2

[Paper / original description](https://arxiv.org/abs/2406.11695) · [Public repository](https://github.com/stanfordnlp/dspy) · [Inspected entry: dspy/teleprompt/mipro_optimizer_v2.py](https://github.com/stanfordnlp/dspy/blob/bc8af7ed3d5ee0b892211e5c03274396442a413c/dspy/teleprompt/mipro_optimizer_v2.py)

- **Primary modification**: Combinations of multi-module instructions and few-shot examples.
- **Weight boundary**: The inspected version searches candidates with Bayesian optimization without training the task LLM.
- **Source / material findings**: _optimize_prompt_parameters() searches instruction/demo indices and assigns predictor.demos. It shares the DSPy repository.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### TextGrad

[Paper / original description](https://arxiv.org/abs/2406.07496) · [Public repository](https://github.com/zou-group/textgrad) · [Inspected entry: textgrad/optimizer/optimizer.py](https://github.com/zou-group/textgrad/blob/75e912e210864b61999781778cdf756d4468120f/textgrad/optimizer/optimizer.py)

- **Primary modification**: Text Variables with requires_grad, such as prompts, answers, or code strings.
- **Weight boundary**: Textual gradients are distinct from LLM weight gradients.
- **Source / material findings**: TextualGradientDescent.step() generates new_value and calls parameter.set_value(new_value). The caller-provided Variable determines what is modified.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### GEPA

[Paper / original description](https://arxiv.org/abs/2507.19457) · [Public repository](https://github.com/gepa-ai/gepa) · [Inspected entry: src/gepa/proposer/reflective_mutation/reflective_mutation.py](https://github.com/gepa-ai/gepa/blob/fb1ed589fd83372caef499cffc2c73173d3b096b/src/gepa/proposer/reflective_mutation/reflective_mutation.py)

- **Primary modification**: Text components in candidate dictionaries; adapters can interpret them as prompts, skills, code, etc..
- **Weight boundary**: The reflective-search core does not perform gradient updates to the task LLM.
- **Source / material findings**: ReflectiveMutationProposer builds reflection data and calls propose_new_texts or a custom proposer. The adapter defines the actual editable objects.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Siwah

[Author repository](https://github.com/zidanmubarak/siwah) · [Evolution guide](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/docs/EVOLUTION.md) · [Candidate generation](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/adapt/proposer.py) · [Evolution loop](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/evolution.py) · [Gate](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/gate.py) · [Core patch gate](https://github.com/zidanmubarak/siwah/blob/960b5fa424ce29fa56bd44dcc009308833335f23/src/siwah/kernel/level2.py)

- **Primary modification**: The model proposes Level 0/1 harness file contents, including prompts, tool guidance, skills and configuration. Level 2 accepts externally supplied core-code patches and checks them in an isolated worktree. This path does not establish autonomous generation of core patches.
- **Weight boundary**: Candidate generation uses inference with the configured model. No weight training was found in the inspected path. The pinned commit is the 1.7.0 release.
- **Generalization and regression**: The gate compares golden-suite pass rates, checks heldout noninferiority when metrics are supplied, and checks cost and gain. Daemon Level 0/1 canaries can roll back on threshold breaches. Headless runs and Level 2 do not feed that monitor. Aggregate gates can allow individual task regressions. No experiments were run to verify cross-scenario gains or per-task nonregression.

<a id="memory"></a>

### Context, experience, and procedural memory

#### Reflexion

[Paper / original description](https://arxiv.org/abs/2303.11366) · [Public repository](https://github.com/noahshinn/reflexion) · [Inspected entry: hotpotqa_runs/agents.py](https://github.com/noahshinn/reflexion/blob/218cf0ef1df84b05ce379dd4a8e47f17766733a0/hotpotqa_runs/agents.py)

- **Primary modification**: Reflection text and episodic experience context.
- **Weight boundary**: The inspected path uses LLM inference without training the target model.
- **Source / material findings**: reflect() updates reflections and inserts reflections_str into the next prompt.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ExpeL

[Paper / original description](https://arxiv.org/abs/2308.10144) · [Public repository](https://github.com/LeapLabTHU/ExpeL) · [Inspected entry: agent/expel.py](https://github.com/LeapLabTHU/ExpeL/blob/e41ec9a24823e7b560c561ab191441b56d9bcefc/agent/expel.py)

- **Primary modification**: Experience rules, historical trajectories, and retrieved examples.
- **Weight boundary**: The experience-learning path does not update target LLM weights.
- **Source / material findings**: ExpelAgent stores successful and failed trajectories; rule-processing functions add/remove rules and filter them by counts.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Dynamic Cheatsheet

[Paper / original description](https://arxiv.org/abs/2504.07952) · [Public repository](https://github.com/suzgunmirac/dynamic-cheatsheet) · [Inspected entry: dynamic_cheatsheet/language_model.py](https://github.com/suzgunmirac/dynamic-cheatsheet/blob/5cfe3c37e8e52b1d858d0f3df46e7f17c50991b9/dynamic_cheatsheet/language_model.py)

- **Primary modification**: Dynamic cheatsheet text.
- **Weight boundary**: Test-time text-memory updates are distinct from fine-tuning.
- **Source / material findings**: language_model.py generates new_cheatsheet and supplies it as previous cheatsheet in the next round.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ACE

[Paper / original description](https://arxiv.org/abs/2510.04618) · [Public repository](https://github.com/ace-agent/ace) · [Inspected entry: ace/core/curator.py](https://github.com/ace-agent/ace/blob/82709de050e1db6e6ef2f07bcb0393560b94992a/ace/core/curator.py)

- **Primary modification**: Playbook experience entries and metadata.
- **Weight boundary**: The inspected curator uses API inference.
- **Source / material findings**: curator.py generates structured operations. Comments in the inspected version state that ADD is more fully supported; other operations may be incomplete. Do not assume every operation described in the paper is fully implemented.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ReasoningBank

[Paper / original description](https://arxiv.org/abs/2509.25140) · [Public repository](https://github.com/google-research/reasoning-bank) · [Inspected entry: WebArena/induce_memory.py](https://github.com/google-research/reasoning-bank/blob/ed80611788292ea739f1effd31f16c53823b8a0d/WebArena/induce_memory.py)

- **Primary modification**: Reasoning experience induced from successes and failures.
- **Weight boundary**: The inspected induction path uses inference calls.
- **Source / material findings**: induce_memory.py selects different prompts for successful/failed cases and generates memory items; memory_management.py handles retrieval.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Agent Workflow Memory (AWM)

[Paper / original description](https://arxiv.org/abs/2409.07429) · [Public repository](https://github.com/zorazrw/agent-workflow-memory) · [Inspected entry: mind2web/online_induction.py](https://github.com/zorazrw/agent-workflow-memory/blob/8c0ff8cd11d648c8fceb99e4e42f37e3b75381b1/mind2web/online_induction.py)

- **Primary modification**: Natural-language workflow memory.
- **Weight boundary**: Induction and retrieval do not train the target LLM.
- **Source / material findings**: online_induction.py induces workflows from experience and writes them to files. Here, workflow means memory content, rather than rewritten execution-graph source code.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Memp

[Paper / original description](https://arxiv.org/abs/2508.06433) · [Public repository](https://github.com/zjunlp/MemP) · [Inspected entry: ProcedureMem/memory.py](https://github.com/zjunlp/MemP/blob/3066a1b280a39c7433ae37d9a745861903a5d3c4/ProcedureMem/memory.py)

- **Primary modification**: Procedural-memory documents: steps, strategies, and trajectory summaries.
- **Weight boundary**: The inspected memory path does not update target LLM weights.
- **Source / material findings**: ProcedureMem/memory.py provides build/retrieve/update operations and deletes, adds, and saves documents. A script-like procedure description should not automatically be classified as an executable skill.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### AgentRxiv

[Paper / original description](https://arxiv.org/abs/2503.18102) · [Public repository](https://github.com/SamuelSchmidgall/AgentLaboratory) · [Inspected entry: ai_lab_repo.py](https://github.com/SamuelSchmidgall/AgentLaboratory/blob/d9017d90e329112d2a80b7712f37ee9094d2cd27/ai_lab_repo.py)

- **Primary modification**: A shared paper repository, retrieval context, and research reports.
- **Weight boundary**: The shared-knowledge path was inspected; it does not train agent weights.
- **Source / material findings**: The official site's Code link points to AgentLaboratory. The AgentRxiv class in ai_lab_repo.py searches shared reports and writes research PDFs into uploads.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ALTK-Evolve

[Official description / repository](https://github.com/AgentToolkit/altk-evolve) · [altk_evolve/llm/guidelines/guidelines.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/llm/guidelines/guidelines.py) · [altk_evolve/processing/manager.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/processing/manager.py) · [altk_evolve/frontend/client/evolve_client.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/frontend/client/evolve_client.py) · [altk_evolve/llm/guidelines/retrieval.py](https://github.com/AgentToolkit/altk-evolve/blob/7185b4092534a18b22486cd27e48f7e9fcaef8af/altk_evolve/llm/guidelines/retrieval.py)

- **Primary modification target**: Context, experience, and procedural memory. The inspected path generates, persists, consolidates, and retrieves guideline entities with triggers, steps, and provenance. It neither rewrites agent source nor trains model weights; procedural text is not automatically an executable skill.
- **Write-back and reading**: `generate_guidelines` derives guidance from trajectories. `ProcessingManager.persist` uses `prepare_updates` / `commit_prepared`, checking processing checkpoints and changed replacement targets. `EvolveClient` writes merged guidelines before attempting original-record deletion; vetoed originals remain and are excluded from repeated merging. `select_guidelines` combines support-based core guidance with task-similarity retrieval and deduplication for later context.
- **Engineering value and limits**: Reusable patterns include provenance, concurrent-write checks, and core-plus-retrieved memory. Retention/deletion protection and duplicate-processing guards concern data consistency, not old-task performance. No per-task zero-regression acceptance rule was established in the inspected path. Official AppWorld and τ²-bench reports do not imply that every new or old scenario improves.
- **Provenance, activity, and scope**: Official AgentToolkit implementation; substantive 2026-10-23 commits fix consolidation after vetoed deletion and map failed checks. Pinned paths above inspected statically on 2026-10-27. No experiments, performance reproduction, or complete plugin audit performed. This entry covers guideline memory, not every framework processor.

#### S-Code

[Paper](https://arxiv.org/abs/2612.07455) · [Project page](https://al2wang.github.io) · [Author repository](https://github.com/sai-foundation/s-code) · [Experience distillation, retrieval and gate](https://github.com/sai-foundation/s-code/blob/e2ef6b3dac58a079270b7ce39571a6636cb01eee/crates/daemon/src/lib.rs) · [Shared skill gate](https://github.com/sai-foundation/s-code/blob/72817d99ea89c208cc95e116436e6c1b225ba1f8/crates/daemon/src/skills.rs) · [Experience evaluation protocol](https://github.com/sai-foundation/s-code/blob/e2ef6b3dac58a079270b7ce39571a6636cb01eee/tests/benchmarks/harness/evaluate_experience.py)

- **Primary modification**: Context, experience, and procedural memory. A failed check that passes after an edit yields a candidate Experience; approval permits retrieval in later sessions for the same actor and workspace. A shared Skill is an additional artifact, published from an approved experience and verified before shared use.
- **Implementation and weight boundary**: Inspected pinned commits of the `alex/self-evolve-auto-promotion-integration` and `alex/population-skill-shop-integration` branches; this does not establish that the default branch contains the features. Distillation uses model inference and retrieval treats the lesson as untrusted context. The inspected paths do not train the acting or distillation model or rewrite agent source.
- **Regression and transfer**: The gate checks completeness, aggregate passes, severe per-task regression and a poisoning probe. Shared skills also require at least two evaluators other than the publisher. The gate relies on submitted evaluation evidence; manual approval is also available for experiences. The paper reports gains on recurring tasks and smaller gains on adapted tasks; two of three skills were verified and one was held back by the per-task rule. Finite samples and an aggregate tolerance cannot guarantee no regression on all old tasks.
- **Scope**: The paper was submitted on 2026-12-04. The author branches above were statically inspected on 2026-12-18; their commits predate the paper submission. No experiments were run or results reproduced, and the entire repository was not audited.

#### MixUA

[Paper / original description](https://arxiv.org/abs/2611.10439)

- **Primary modification**: Lessons distilled from user-agent trajectories, each stored under a user-agent pair, user, agent, or global scope.
- **Weight boundary**: The paper updates memory without retraining the base LLM; no author implementation is public yet.
- **Source / material findings**: The paper distills independent user-agent trajectories into lessons and picks each lesson's scope by whom it benefits and what it may disclose. This is a paper-level classification, without a source-verification claim.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

<a id="skills"></a>

### Skill files, executable skills, and tool libraries

#### MCE

[Paper / original description](https://arxiv.org/abs/2601.21557) · [Public repository](https://github.com/metaevo-ai/meta-context-engineering) · [Inspected entry: mce/meta_agent.py](https://github.com/metaevo-ai/meta-context-engineering/blob/c4b7a7c2ce3ffc4bf4a74c52d2dd8a9a8fb14c30/mce/meta_agent.py) · [Additional source: mce/base_agent.py](https://github.com/metaevo-ai/meta-context-engineering/blob/c4b7a7c2ce3ffc4bf4a74c52d2dd8a9a8fb14c30/mce/base_agent.py)

- **Primary modification**: A context-engineering SKILL.md and the context files/code produced by its execution.
- **Weight boundary**: The inspected path edits files through an external agent, without training the base model here.
- **Source / material findings**: meta_agent.py validates .claude/skills/learning-context/SKILL.md; base_agent.py authorizes reading/writing context artifacts in the iteration directory.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Alita

[Paper / original description](https://arxiv.org/abs/2505.20286) · [Public repository](https://github.com/CharlesQ9/Alita)

- **Primary modification**: Dynamic MCP tool code and a reusable tool library described in the paper.
- **Weight boundary**: Paper-level mechanism classification; implementation unconfirmed.
- **Source / material findings**: The inspected fixed commit in CharlesQ9/Alita contains only a README and images, without core source. A planned release described in a README should not be treated as already released.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

#### Voyager

[Paper / original description](https://arxiv.org/abs/2305.16291) · [Public repository](https://github.com/MineDojo/Voyager) · [Inspected entry: voyager/agents/skill.py](https://github.com/MineDojo/Voyager/blob/55e45a880755d0c8c66ca7fb5fe7962ac8974f89/voyager/agents/skill.py)

- **Primary modification**: Executable JavaScript skills, skill descriptions, and a retrieval library.
- **Weight boundary**: The skill-accumulation path does not fine-tune the LLM.
- **Source / material findings**: SkillManager.add_new_skill() saves code/description and inserts descriptions into a vector store; retrieve_skills() returns code.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### SkillWeaver

[Paper / original description](https://arxiv.org/abs/2504.07079) · [Public repository](https://github.com/OSU-NLP-Group/SkillWeaver) · [Inspected entry: skillweaver/knowledge_base/knowledge_base.py](https://github.com/OSU-NLP-Group/SkillWeaver/blob/f2a63d65d0f6ff46ac30e817cede8797f8f25b97/skillweaver/knowledge_base/knowledge_base.py)

- **Primary modification**: Python/API skill functions for web interaction and a knowledge base.
- **Weight boundary**: The inspected exploration/storage path generates code through inference.
- **Source / material findings**: knowledge_base.py maintains functions, schemas, and skill code; explore.py organizes exploration. Adding and validating functions is distinct from plain text memory.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### CORAL

[Paper / original description](https://arxiv.org/abs/2604.01658) · [Public repository](https://github.com/Human-Agent-Society/CORAL) · [Inspected entry: coral/hub/skills.py](https://github.com/Human-Agent-Society/CORAL/blob/0123dfb939b35228cf2c1fde224cd0561e727408/coral/hub/skills.py)

- **Primary modification**: Research-attempt code, shared notes, and reusable skill directories.
- **Weight boundary**: Inspected skill sharing does not imply LLM weight updates.
- **Source / material findings**: coral/hub/skills.py reads skill directories/files; task programs are also a major evolution target. Skill-sharing support alone does not demonstrate automatic rewriting of the optimizer.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### gskill

[Paper / original description](https://gepa-ai.github.io/gepa/guides/gskill/) · [Public repository](https://github.com/gepa-ai/gepa) · [Inspected entry: src/gepa/gskill/gskill/train_optimize_anything.py](https://github.com/gepa-ai/gepa/blob/fb1ed589fd83372caef499cffc2c73173d3b096b/src/gepa/gskill/gskill/train_optimize_anything.py)

- **Primary modification**: Skill-description text in best_skills.txt, injectable into prompts/skill files.
- **Weight boundary**: GEPA searches text rather than fine-tuning the target coding agent.
- **Source / material findings**: The proposer in train_optimize_anything.py receives curr_skills and execution feedback and produces new skill candidates. It shares the GEPA source repository.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### SkillHone

[Paper](https://arxiv.org/abs/2606.08671) · [Author repository](https://github.com/Tencent/SkillHone)

- **Primary modification**: Whole skill bundles: `SKILL.md`, scripts, references, and tests; local Issue/PR/Wiki decision records are additional memory. The primary target is skills, not the harness's own source.
- **Weight boundary**: Inspected revision paths invoke external DeepSeek Harness inference and file editing; no target-model or editor-model weight training was found there.
- **Source findings**: `runIsolatedBenchmarkRepair` creates commits in a temporary clone and fetches the candidate branch back. `evaluateCandidate` compares probe and optional `pr_val` scores. Runtime repair reruns Issue-linked tests before creating a local PR. Decision records retain prior choices; a saved policy controls local merging.
- **Generalization and regression limits**: The paper reports results across research tasks; we did not reproduce them. Benchmark selection permits a **0.02** aggregate `pr_val` score drop from baseline; without that baseline, this check is absent. It does not enforce zero regressions per old task. Runtime repair checks linked tests only; an empty test list can pass.
- **Dates and inspection**: Paper submitted 2026-06-07, v3 dated 2026-07-06. September code updates cover runtime feedback and auditing; the pinned revision's latest commit is dated 2026-09-20. Author implementation statically inspected on 2026-10-10; no project execution or experiments. This is not a newly published paper today.

Pinned source: [src/core/benchmark.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/benchmark.ts) · [src/core/harness.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/harness.ts) · [src/cli.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/cli.ts) · [src/core/tracker.ts](https://github.com/Tencent/SkillHone/blob/c613aa99193079383c7a3ad81df1df005685e6af/src/core/tracker.ts)

#### skill-up / skill-upper

[Official repository / 官方仓库](https://github.com/alibaba/skill-up)

- **Primary modification**: `skill-upper` directs an external agent to edit the target `SKILL.md`, supporting files, and evaluation cases; the `skill-up` CLI executes and grades. This entry covers their combined skill-improvement workflow, not CLI self-rewriting.
- **Source findings**: Step 8 instructs evidence-based repairs, additional coverage, rerunning failures and then the full suite, without weakening valid assertions. `evaluator.go` runs cases and judges. The default multi-judge policy in `aggregation.go` is `all_required`: every member must pass; errors and skips are not successes.
- **Weight boundary**: Inspected paths use external-agent inference, file edits, and evaluation calls. No training entry point for target, editor, or judge model weights was found there.
- **Generalization and regression evidence**: Public self-evals include script checks preserving an existing case byte-for-byte and Chinese expected literals, useful against changing tests merely to pass. However, evolution is instruction-driven; this does not establish an enforced, independent old-task release gate. Cross-scenario generalization experiments were not verified; we did not execute the project.
- **Dates and inspection**: An official engineering project, sourced to its repository documentation. The pinned 2026-10-10 commit protects regression semantics; an earlier commit that day adds multiple judges over one agent run. Key source inspected on 2026-10-11; this workflow is not presented as demonstrated strict RSI.

[skills/skill-upper/SKILL.md](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/skills/skill-upper/SKILL.md) · [internal/evaluator/evaluator.go](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/internal/evaluator/evaluator.go) · [internal/judge/aggregation.go](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/internal/judge/aggregation.go) · [skills/skill-upper/evals/fixtures/scripts/assert-localized-regressions.sh](https://github.com/alibaba/skill-up/blob/12deb53a19147704e3f547602962edf6d22e0c54/skills/skill-upper/evals/fixtures/scripts/assert-localized-regressions.sh)

#### SkillAdam

[Paper / 论文](https://arxiv.org/abs/2609.08944) · [Author repository / 作者仓库](https://github.com/ruc-datalab/SkillAdam)

- **Primary modification**: The inspected product path optimizes one existing `SKILL.md`; optimization memory and edit budgets are auxiliary state, not model parameters.
- **Source findings**: `workflow.py` validates the exact selected candidate against a frozen evaluation plan before accepting current files. `service.py::_sync_accepted_skill` checks source digests and replaces the file atomically, rejecting external edits. `edit_budget.py` shrinks the hunk budget using variance of per-case gains and its EMA.
- **Weight boundary**: Inspected paths propose text changes through inference, without target/editor weight training. Adam is an analogy for optimization memory and update magnitude.
- **Generalization and regression limits**: `AcceptanceGate` requires at least one strict metric improvement and all configured non-regression rules. Those rules may be empty; configured metric checks do not ensure every old task avoids regression. The paper reports seven benchmarks; we did not reproduce results or infer regression-free transfer.
- **Dates and inspection**: Paper submitted 2026-09-08. A substantive September 26 commit restores OfficeQA/LMB adaptive edit budgets; pinned HEAD later that day removes historical result metadata. Key source statically inspected on 2026-10-12; distinguish product paths from benchmark adapters. No experiments run.

[skilladam/core/acceptance_gate.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/core/acceptance_gate.py) · [skilladam/core/edit_budget.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/core/edit_budget.py) · [skilladam/product/workflow.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/product/workflow.py) · [skilladam/product/service.py](https://github.com/ruc-datalab/SkillAdam/blob/b6c9640f7a9e0d5e3a500c25bc4e6369eeca78f1/skilladam/product/service.py)

#### EviSkill

[Paper / 论文](https://arxiv.org/abs/2610.05030) · [Author repository / 作者仓库](https://github.com/Zhouyaner/EviSkill)

- **Primary target: Skill files, executable skills, and tool libraries**, specifically Markdown skill text, with auxiliary evidence cards and a provisional-edit ledger. `MarkdownSkillBank.format_for_prompt()` supplies the document to the action model; `_apply_markdown_edits()` applies text changes. The inspected loop does not rewrite hooks or harness source.
- **Evolution and model training:** trajectories produce replayable evidence; models propose evidence-linked edits, re-execute relevant contexts, and judge acceptance, reflection, or rejection. Reflected edits are verified again. Training epochs here evolve skills through inference calls to action and editor/judge models; their weights are not updated.
- **Persistence and regression control:** `working_skill.md` may include provisional edits; validation acceptance updates `evolving_skill.md`. After global rejection, some replay-supported edits remain available for later exploration without becoming the final validated version. `_selection_gate()` compares aggregate validation success rates: ALFWorld/AppWorld reject ties by default, other paths may use score/step tiebreaks, and configuration can allow ties or disable the gate. Aggregate non-regression does not guarantee preservation of every old task or performance on new distributions.
- **Engineering value and boundaries:** reusable ideas include traceability from edits to execution evidence, replay and validated revisions, plus separation of exploratory and stable skills. The paper reports ALFWorld, AppWorld and ScienceWorld experiments; this review only inspected source, did not run or reproduce experiments, and execution requires external environments/data. The paper was submitted on 2026-10-04; the inspected revision includes substantive replay-verification/cross-epoch tracking changes on 2026-10-13, not an established initial code-release date. The paper links this author repository; no license file was found in the inspected revision, so confirm reuse permission.
- **Source inspection (2026-10-14, pinned commit):**

[evidence_pipeline.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/evidence_pipeline.py) · [working_branch.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/working_branch.py) · [skill_markdown.py](https://github.com/Zhouyaner/EviSkill/blob/896dbcb75b94d09dc5330e1cc6dcadb864244e77/wmsm/skill_markdown.py)

#### Cortex

[Paper / 论文](https://arxiv.org/abs/2610.14216) · [Author repository / 作者仓库](https://github.com/samugit83/cortex)

- **Primary target: Skill files, executable skills, and tool libraries.** It evolves textual `SKILL.md` files and also adds, prunes or narrows the loading scope of text rules. `cmd_promote()` moves candidates into `.claude/skills/<name>/` or moves `RULE.md` into `.claude/rules/<name>.md`. Rules are instruction text; having hooks in the repository does not make hooks the evolution target. The inspected loop does not rewrite the improver's source.
- **Loop and models:** `/harvest` records corrections and replayable tasks; `/evolve` proposes one skill/rule; CLI rollouts compare the harness with and without it in sandboxes. `/prune` measures removal or replacement. Proposer, executor and optional Jev judge use inference without weight training here. Numerical verdicts come from `score.sh`, rather than a model's discretionary judgment.
- **Regression control and persistence:** confirmation defaults to 3 runs per task per arm. Addition requires some gain, at least 2 net additional passes and actual candidate loading. For tasks included in the gates, the default tolerated pass-rate drop is 0.34; baseline-perfect tasks must remain perfect. Failures due only to per-task regressions may trigger rechecking. Tasks unexposed to the change are excluded from these gates. Promotion normally requires a confirmation/recheck KEEP (ACCEPT for replacement), but explicit `--force` bypasses this check. These are configurable finite-sample gates, not guarantees against every old-scenario regression.
- **Value and evidence boundaries:** useful ideas include correction replay, repeated controls, loading evidence, per-task protection and ablation before removal. Main paper evidence comes from a purpose-built repository; gains shrink with a stronger model, a real-repository attempt yielded no learning signal, and harmful-candidate experiments did not establish harm-detection capability. This review only inspected source; no execution or replication. The paper links the MIT-licensed author repository. Paper submission: 2026-10-09; Git history includes the tool/lab implementation release on 2026-10-03. The latest 2026-10-14 commit only adds paper links, not new core functionality; commit dates do not prove first public availability.
- **Source inspection (2026-10-17, pinned commit):**

[bin/score.sh](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/score.sh) · [bin/cortex](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/cortex) · [bin/harness.py](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/bin/harness.py) · [commands/evolve.md](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/commands/evolve.md) · [commands/prune.md](https://github.com/samugit83/cortex/blob/2af9eb7607eabbedb47daa6aef4a1cce6ef18aab/commands/prune.md)

#### EvoSkill v2

[Paper](https://arxiv.org/abs/2610.25931) · [Author repository (v2)](https://github.com/sentient-agi/EvoSkill/tree/v2) · [src/orchestrator/loop.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/loop.py) · [src/orchestrator/stateful_evolver.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/stateful_evolver.py) · [src/orchestrator/skill_library.py](https://github.com/sentient-agi/EvoSkill/blob/331ac10aac04d179942d1dfdd88732d4a52a869f/src/orchestrator/skill_library.py)

- **Primary modification target**: Skill files, executable skills, and tool libraries: `SKILL.md` and optional helper scripts, without training solver or evolver weights. Benchmark-plugin generation is a setup step, not per-epoch harness evolution.
- **Source findings**: `stateful_evolver.py` validates persistent Claude CLI sessions/resumption. `skill_library.py` binds historical rollouts to the producing skill version and hash, avoiding attribution to newer same-named skills. `loop.py:_run_promote` copies staging into `skills_vN` and refuses conflicting overwrites. Content-consistency checks are not performance regression gates.
- **Generalization and regression limits**: The paper evaluates held-out tasks in SpreadsheetBench v2 and τ³-bench banking, not cross-domain transfer of one shared skill library. Every epoch is retained without score-based rejection, and final evaluation uses the last epoch. Persistent improvement sessions and version-bound evidence are useful engineering patterns; deployment still needs independent old-task regression tests and rejection/rollback rules.
- **Provenance, dates, and scope**: Author implementation on `v2`, distinct from the older `main`. Paper first submitted 2026-10-19; earlier branch code dates to August, with a report-aligned implementation update on 2026-10-20. Paths above statically inspected 2026-10-21; no experiments run or complete isolation/plugin audit performed.

#### The Trinity

[Paper](https://arxiv.org/abs/2610.36077) · [Author repository](https://github.com/InfRec-Cardinal/The-Trinity) · [runtime.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/runtime.mjs) · [generation.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/generation.mjs) · [engine.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/engine.mjs) · [explorer.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/explorer.mjs) · [evaluation-skills.mjs](https://github.com/InfRec-Cardinal/The-Trinity/blob/4de8710b792952efe36a91c58d3194b65058e4ec/harness/src/evaluation-skills.mjs)

- **Primary modification target**: Skill files, executable skills, and tool libraries. Versioned capability modules contain a `prompt` and JavaScript `function.source`, spanning perception, memory, inference, planning, orchestration, and loop protocols. A fixed runtime invokes them; this path does not rewrite the whole optimizer or train Explorer/generator model weights. Creator environment-program generation and pre-evaluation textual skill preparation are additional paths.
- **Source findings**: `runtime.mjs` validates and executes modules. `generation.mjs` checks one module update, examples, and private host tests, retaining the original registry on failure. `engine.mjs` saves local modules after these checks. `explorer.mjs:performanceDecision` explicitly returns `retained_without_performance_gate`; a measured decline does not trigger rollback. Parent-module inheritance separately requires strictly more aggregate successes on matched instances, not improvement on every old task. Private tests come from the adapter and may default to empty.
- **Generalization and regression limits**: Capability trees, selective inheritance, frozen versions, and execution evidence are useful patterns. The paper evaluates unseen benchmarks, but `evaluation-skills.mjs` first uses five explicit preparation trials per benchmark/Harness pair to generate and freeze a textual skill. This is not wholly adaptation-free transfer. Aggregate-success gates and module unit tests do not guarantee regression-free behavior across old scenarios; deployment still needs an independent regression suite and rejection/rollback rules.
- **Provenance, dates, and scope**: Author paper submitted 2026-10-26; the code was released 2026-10-30 and statically inspected at the pinned commit on 2026-10-31. The README roadmap still marks simulation environments, Harness, and Router artifacts as pending, although their framework source is public; execution requires a user-supplied environment adapter. Only the listed source behavior was checked; paper performance was not reproduced and sandbox security was not fully audited.

#### SkillOpt

[Paper](https://arxiv.org/abs/2605.23904) · [Microsoft SkillOpt](https://github.com/microsoft/SkillOpt) · [optimizer/skill.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/optimizer/skill.py) · [evaluation/gate.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/evaluation/gate.py) · [engine/trainer.py](https://github.com/microsoft/SkillOpt/blob/01e41dbcdf9ea6e20d6428c152c14178bd1c80f3/skillopt/engine/trainer.py)

- **What changes**: An optimizer proposes text patches from execution traces, adding, deleting or replacing instructions in one skill document. The executor uses the skill and the optimizer proposes edits; neither model undergoes weight training in this offline path. A missing target skips the replacement or deletion and leaves a reason in the patch report.
- **Version selection**: The trainer runs the candidate on a selection set. With validation gating enabled, its score must strictly exceed the current score; ties are rejected. The trainer tracks current and best-so-far versions separately and writes `best_skill.md`. Disabling the gate still records validation scores but force-accepts the candidate as current.
- **Transfer and regression**: The paper compares transfer across models, benchmarks and harnesses. Acceptance uses an aggregate selection score: a gain on one task can offset a new failure on another. If an old scenario must keep passing, rerun that scenario and give its failure a veto before adopting the candidate.
- **Scope**: The paper appeared in May 2026; the author repository received substantive fixes on November 4. The inspected paths are Microsoft's original offline trainer, text patcher and validation decision, excluding sleep mode and the FlashRSI port. No experiments were reproduced.

#### Hermit (ASPIRE adapter)

[Original paper](https://arxiv.org/abs/2607.00272) · [ASPIRE author repository](https://github.com/NVlabs/ASPIRE) · [Hermit third-party adaptation](https://github.com/Infini-AI-Lab/hermit) · [Adaptation notes](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/docs/methods/aspire.md) · [Skill template and validator](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/adapter/templates/aspire/.hermit/adapter.yaml) · [Shared skill library](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/adapter/templates/aspire/skills/README.md) · [Evolver coordinator](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/agent/evolver/methods/aspire/COORDINATOR.md) · [Evolver code](https://github.com/Infini-AI-Lab/hermit/blob/bf7a83979fa41ea9b1605ff9c944a5fa06244544/hermit/agent/evolver/methods/aspire/evolver.py)

- **Primary modification target**: Shared Markdown skill entries (`skills/*.md`) across robot tasks. The coordinator proposes revisions from execution reports and admits only entries a verifier can reproduce from the library plus proposal. The task actor also writes a Code-as-Policy program for its current task, while the persistent cross-task artifact is the skill library.
- **Weight boundary and provenance**: This is Hermit's third-party adaptation of ASPIRE, not the same runtime implementation as NVlabs' author code. The inspected path uses Codex (the example binds GLM 5.3 Flash) or Claude Code sessions for inference; it does not train actor, Evolver, or target-model weights.
- **Transfer and regression boundary**: A proposal must reach at least 4/5 success on the current task's verifier rows. The example configuration separately schedules a final rerun of all tasks with the resulting library. The proposal check is not a historical-task regression gate, and a final rerun does not guarantee per-edit acceptance against every old task. We did not run or reproduce these experiments.
- **Source and timing**: Hermit commit `bf7a83979fa41ea9b1605ff9c944a5fa06244544` (2026-11-10) adds the adapter, skill template, coordinator prompt, and Robosuite example. Key source paths were statically inspected; no experiments were run.
- **Evidence status**: Third-party implementation source inspected; no independent performance reproduction.

#### Hermes Agent

[Official repository](https://github.com/NousResearch/hermes-agent) · [v0.23.1 release notes (2026-11-09)](https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.1) · [Skill write tool](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/skill_manager_tool.py) · [Curator lifecycle and consolidation](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/agent/curator.py) · [Skill usage/provenance records](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/tools/skill_usage.py) · [Backup and rollback](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/agent/curator_backup.py) · [Skill system documentation](https://github.com/NousResearch/hermes-agent/blob/3b421578588243f920886e6fe79a6faa87ea026e/website/docs/user-guide/features/skills.md)

- **Primary modification target**: Agent-managed `SKILL.md` files and supporting files. The agent can retain non-trivial workflows, solved errors, and user corrections as skills; the curator uses activity records to mark skills stale, archive them, or consolidate them. It writes skill assets and lifecycle metadata, not model weights.
- **Safety boundaries and stage**: LLM consolidation candidates are limited to agent-created skills; bundled skills never enter that candidate list, though the deterministic inactivity policy can archive them when `prune_builtins` is enabled. Pinned, locked, and cron-referenced skills are protected. By default, inactivity marks a skill stale after 14 days and archives it after 30 days. The curator uses recoverable archives rather than permanent deletion. LLM consolidation is optional and off by default; when enabled it snapshots the skill tree first, and the review agent receives only the `skills` toolset, with mutations recorded through `skill_manage`. `skills.write_approval` can stage writes for human approval.
- **Model and evaluation boundary**: The user-configured LLM and optional review model use inference to create or curate skills; the inspected paths do not train their weights. The code provides format linting, activity rules, and backup/rollback, but no executable behavior tests or old-task score gate for skill changes. Recoverable archives and approval are not substitutes for regression testing.
- **Source, timing, and inspection scope**: Pinned official version v0.23.1, released 2026-11-09; `agent/curator.py` also received substantive curator changes on 2026-11-08. Inspected key skill-write, lifecycle, and backup paths. The agent was not run and no results were reproduced; other product features are not classified by this entry.
- **Evidence status**: Official implementation key source paths statically inspected; no skill-effectiveness or regression experiments.

#### yoyo-evolve

[Author repository](https://github.com/yologdev/yoyo-evolve) · [Skill evolution script](https://github.com/yologdev/yoyo-evolve/blob/cbec050cfab6077764e39a96be5eb77284f5de50/scripts/skill_evolve.sh) · [Skill evolution rules](https://github.com/yologdev/yoyo-evolve/blob/cbec050cfab6077764e39a96be5eb77284f5de50/skills/skill-evolve/SKILL.md)

- **Primary modification**: The model uses skill journals, learning records and session journals to revise, create or retire skills. The script checks changed paths and skill provenance. Core and third-party skills are protected.
- **Weight boundary**: Inference edits skill files. No weight training was found in the inspected path.
- **Generalization and regression**: The default trigger requires five sessions and a 24-hour cooldown. The script includes build and test checks and reverts out-of-scope changes. Code tests do not establish old-task performance retention. No experiments were run or cross-task gains verified.

<a id="workflow"></a>

### Workflows, module composition, and graph/controller parameters

#### ADAS / Meta Agent Search

[Paper / original description](https://arxiv.org/abs/2408.08435) · [Public repository](https://github.com/ShengranHu/ADAS) · [Inspected entry: _mgsm/search.py](https://github.com/ShengranHu/ADAS/blob/2702bee8fefda42255efc5be9f60e3bd3db96ae4/_mgsm/search.py)

- **Primary modification**: Implementation code for a new agent's forward() method.
- **Weight boundary**: The inspected Meta Agent Search uses fixed models to generate code.
- **Source / material findings**: search.py compiles generated forward_str and attaches the function to AgentSystem.forward for evaluation. Searching agent designs alone does not demonstrate recursive improvement of the optimizer itself.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### AFlow

[Paper / original description](https://arxiv.org/abs/2410.10762) · [Public repository](https://github.com/FoundationAgents/AFlow) · [Inspected entry: scripts/optimizer.py](https://github.com/FoundationAgents/AFlow/blob/3f457218fc716093fe53f6df8a5d5e6379d66346/scripts/optimizer.py)

- **Primary modification**: Workflow graph.py and node prompts.
- **Weight boundary**: Workflow search does not fine-tune the target LLM.
- **Source / material findings**: optimizer.py generates, loads, and evaluates graphs across rounds. The README warns that some Operators may have issues after migration to the standalone repository.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### GPTSwarm

[Paper / original description](https://arxiv.org/abs/2402.16823) · [Public repository](https://github.com/metauto-ai/gptswarm) · [Inspected entry: swarm/optimizer/edge_optimizer/optimization.py](https://github.com/metauto-ai/gptswarm/blob/c23a827f561c934ce21dd950408f7606aa4a8821/swarm/optimizer/edge_optimizer/optimization.py)

- **Primary modification**: Node prompts and edge-connection probabilities/graph parameters.
- **Weight boundary**: Graph-structure parameters receive gradient updates; these are distinct from base LLM weights.
- **Source / material findings**: edge_optimizer/optimization.py applies loss.backward()/optimizer.step() to connection distributions; node_optimizer includes prompt optimization.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### AgentSquare

[Paper / original description](https://arxiv.org/abs/2410.06153) · [Public repository](https://github.com/tsinghua-fib-lab/AgentSquare) · [Inspected entry: search/module_evolution.py](https://github.com/tsinghua-fib-lab/AgentSquare/blob/8f5b3fe5d8a32f9b59d20370823bef2a2c86928c/search/module_evolution.py)

- **Primary modification**: Code and combinations of planning, reasoning, memory, and tool-use modules.
- **Weight boundary**: The inspected search generates candidate modules through inference.
- **Source / material findings**: module_evolution.py generates four module types and replaces module names in agent combinations. Changing a tool-use module does not necessarily rewrite actual external tool implementations.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### MaAS

[Paper / original description](https://arxiv.org/abs/2502.04180) · [Public repository](https://github.com/bingreeky/MaAS) · [Inspected entry: maas/ext/maas/models/controller.py](https://github.com/bingreeky/MaAS/blob/987f3c1bc9a96e844fe090db3791446e3ef0f5c7/maas/ext/maas/models/controller.py)

- **Primary modification**: Query-conditioned architecture-controller parameters and agentic operators.
- **Weight boundary**: Controller/architecture-distribution parameters are trained, rather than base task LLM weights.
- **Source / material findings**: models/controller.py contains trainable Linear encoders; optimizer.py uses the controller and optimizer to sample and evaluate subnetworks.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### MASS

[Paper / original description](https://arxiv.org/abs/2502.02533)

- **Primary modification**: Local/global prompts and multi-agent topology.
- **Weight boundary**: The paper describes joint search; an author implementation was not located in this review.
- **Source / material findings**: The original paper describes staged optimization of prompts and topology. This is a paper-level classification, without a source-verification claim.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

#### EvoAgent

[Paper / original description](https://arxiv.org/abs/2406.14228) · [Public repository](https://github.com/siyuyuan/EvoAgent) · [Inspected entry: spp/agent_prompt_logic.py](https://github.com/siyuyuan/EvoAgent/blob/fc6d087b119df69466c2372cfcaf588c040aaba8/spp/agent_prompt_logic.py) · [Additional source: spp/llm_evoagent.py](https://github.com/siyuyuan/EvoAgent/blob/fc6d087b119df69466c2372cfcaf588c040aaba8/spp/llm_evoagent.py)

- **Primary modification**: Agent role/function configurations, prompts, and population composition.
- **Weight boundary**: The inspected example generates agent configurations through inference.
- **Source / material findings**: The meta template in agent_prompt_logic.py generates expert role descriptions; the check template chooses Retain/Discard based on contribution and uniqueness; the multi template injects the description into the expert prompt. llm_evoagent.py orchestrates calls. This does not update each agent's base-model weights.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Agent Symbolic Learning

[Paper / original description](https://arxiv.org/abs/2406.18532) · [Public repository](https://github.com/aiwaves-cn/agents) · [Inspected entry: src/agents/optimization/sop_optimizer.py](https://github.com/aiwaves-cn/agents/blob/e8c4e3c2d19739d3dff59e577d1c97090cc15f59/src/agents/optimization/sop_optimizer.py)

- **Primary modification**: Node prompts, SOP/workflows, and symbolic toolkit configurations.
- **Weight boundary**: Language feedback optimizes symbolic components rather than automatically training the base LLM.
- **Source / material findings**: The optimization directory contains prompt_optimizer, sop_optimizer, and toolkit_optimizer. Prompt/SOP entry points were inspected; the presence of a tool-optimization interface does not prove tool source code changes in every setting.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

<a id="hooks"></a>

### Runtime hooks, action validation, and intervention

#### AutoHarness

[Paper / original description](https://arxiv.org/abs/2603.03329)

- **Primary modification**: Environment-specific action-legality check functions or direct action-policy code.
- **Weight boundary**: The paper concerns harness synthesis; future base-model distillation is a subsequent direction.
- **Source / material findings**: The original paper 2603.03329 includes function signatures and code examples. A complete author repository was not located. Do not conflate it with same-name projects such as aiming-lab AutoHarness.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

#### Harness-R1

[Paper / original description](https://arxiv.org/abs/2608.02276) · [Public repository](https://github.com/DeepExperience/Harness-R1) · [Inspected entry: code/life-harness/AgentBench/scripts/harness_r1_patch.py](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/code/life-harness/AgentBench/scripts/harness_r1_patch.py) · [Additional source: scripts/train_engineer_sft.sh](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/scripts/train_engineer_sft.sh) · [Additional source: scripts/train_engineer_rl.sh](https://github.com/DeepExperience/Harness-R1/blob/94f2e087f573e1b82fc9568bb634d4ae9a887e28/scripts/train_engineer_rl.sh)

- **Primary modification**: Python lifecycle hooks.
- **Weight boundary**: The engineer model is trained with SFT/GRPO; the target agent is frozen within the same stage.
- **Source / material findings**: harness_r1_patch.py restricts edits to add_code_hook. CODE_HOOKS contains on_init/make_pre_hint/on_before_action/on_post_step; code_runner.py validates execution.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

<a id="selfcode"></a>

### Agent / harness / optimizer source code

#### STOP

[Paper / original description](https://arxiv.org/abs/2310.02304) · [Public repository](https://github.com/microsoft/stop) · [Inspected entry: run_improver.py](https://github.com/microsoft/stop/blob/0d6780c54306b2486dd36e9c4ae9b49aceb27ea4/run_improver.py)

- **Primary modification**: Source code of the improve_algorithm optimizer itself.
- **Weight boundary**: Recursive code improvement, with model inference weights kept external.
- **Source / material findings**: run_improver.py writes new algorithm source into versioned files and reloads it as the next improve_algorithm. The distinguishing feature is that the optimizer becomes the optimization target.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Gödel Agent

[Paper / original description](https://arxiv.org/abs/2410.04444) · [Public repository](https://github.com/Arvid-pku/Godel_Agent) · [Inspected entry: src/agent_module.py](https://github.com/Arvid-pku/Godel_Agent/blob/bbb508796be31c7140cdfc7106efd830a1324242/src/agent_module.py)

- **Primary modification**: Runtime Python function, class, or module logic.
- **Weight boundary**: The inspected self-modification path does not train the LLM.
- **Source / material findings**: action_adjust_logic() compiles/executes new_code and adds, removes, or replaces runtime logic. This is monkey-patching with a broader editing surface than fixed hooks.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Darwin Gödel Machine (DGM)

[Paper / original description](https://arxiv.org/abs/2505.22954) · [Public repository](https://github.com/jennyzzt/dgm) · [Inspected entry: self_improve_step.py](https://github.com/jennyzzt/dgm/blob/a565fd2d1dca504ef5104a7cc0f3bdc4ab9b4fd2/self_improve_step.py)

- **Primary modification**: The coding agent's own source, tools, and control logic.
- **Weight boundary**: The inspected self-improvement path changes code without base LLM training.
- **Source / material findings**: self_improve_step.py diagnoses issues, generates patches, and reruns coding benchmarks; DGM_outer.py manages the candidate archive.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### SICA

[Paper / original description](https://arxiv.org/abs/2504.15228) · [Public repository](https://github.com/MaximeRobeyns/self_improving_coding_agent) · [Inspected entry: runner.py](https://github.com/MaximeRobeyns/self_improving_coding_agent/blob/ed8275dca4d3c5dbf77229964351fe9b424797dc/runner.py)

- **Primary modification**: The current coding agent's codebase.
- **Weight boundary**: The inspected loop selects agent versions and then improves/evaluates code.
- **Source / material findings**: runner.py selects a base version, starts containers, archives results, and runs benchmarks. The modification target is the agent implementation, rather than only an individual task answer.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Meta-Harness

[Paper / original description](https://arxiv.org/abs/2603.28052) · [Public repository](https://github.com/stanford-iris-lab/meta-harness) · [Inspected entry: reference_examples/terminal_bench_2/meta_harness.py](https://github.com/stanford-iris-lab/meta-harness/blob/8123ccabe2b19fa1123090b2e5f1bacc20963ce8/reference_examples/terminal_bench_2/meta_harness.py)

- **Primary modification**: Harness source around a fixed model: context, retrieval, execution flow, etc..
- **Weight boundary**: The inspected example keeps the base model fixed and searches wrapper code.
- **Source / material findings**: meta_harness.py invokes a proposer to generate candidate import paths, validates them, and evaluates them. This is harness-code search; the word meta in the name alone does not imply recursive modification of optimizer source.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Self-Harness

[Paper / original description](https://arxiv.org/abs/2606.09498) · [Public repository](https://github.com/qzzqzzb/Self-Harness) · [Inspected entry: workflow/scripts/run_self_harness_loop.py](https://github.com/qzzqzzb/Self-Harness/blob/2720dbb3f52283684f4b85a1065d642df1779dd8/workflow/scripts/run_self_harness_loop.py)

- **Primary modification**: Prompts, skills, subagents, runtime recovery, and other components exposed by repo_baseline.py.
- **Weight boundary**: The public description keeps the model and evaluator fixed.
- **Source / material findings**: repo_baseline.py exposes build_system_prompt/build_skills entry points; run_self_harness_loop.py manages candidates, regression checks, and acceptance. These entry points were inspected, without reproducing the full automatic proposal process.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Hyperagents

[Paper / original description](https://arxiv.org/abs/2603.19461) · [Public repository](https://github.com/facebookresearch/Hyperagents) · [Inspected entry: meta_agent.py](https://github.com/facebookresearch/Hyperagents/blob/59a68f672dfb92c74aeb7e61535d776fb36e172d/meta_agent.py)

- **Primary modification**: Task-agent and meta-agent codebases.
- **Weight boundary**: The inspected path edits code through model tool calls.
- **Source / material findings**: MetaAgent.forward() explicitly instructs the agent to modify any code in repo_path, allowing the meta-agent itself to become a modification target.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Ouroboros

[Paper / original description](https://arxiv.org/abs/2608.08311) · [Public repository](https://github.com/razzant/ouroboros) · [Inspected entry: ouroboros/tools/git_evolution.py](https://github.com/razzant/ouroboros/blob/4b37f96223b4b8248eea80c9be22cf923759cd5a/ouroboros/tools/git_evolution.py)

- **Primary modification**: Agent core source and reviewed successor versions.
- **Weight boundary**: The inspected evolution mechanism updates code/commits.
- **Source / material findings**: post_task_evolution.py and tools/git_evolution.py manage evolution and reviewed-commit permission boundaries. The Web UI's evolution.js should not be mistaken for the core self-improvement implementation.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Harness²

[Paper](https://arxiv.org/abs/2610.14224) · [Repository](https://github.com/google-research/harness2) · [tree.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/tree.py) · [recursion.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/recursion.py) · [selection.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/selection.py) · [library.py](https://github.com/google-research/harness2/blob/1cfe254e8d25b15f37048c3730134686abe60335/harness2/core/library.py)

- **Primary modification target**: Agent / harness / optimizer source code. The actual surface is a restricted harness component tree spanning prompts, skills, subagent descriptions, Python scripts, and executor-supported hooks/plugins; this is not arbitrary optimizer-source rewriting.
- **Source findings**: `tree.py:is_allowed` restricts edits to always-on instruction files, `SKILL.md`, skill scripts, `sub_agents/*/AGENT.md`, `scripts/*.py`, and executor-declared hook files and TypeScript plugins. `recursion.py` proposes, probes, and composes candidates; `_accept_tree` checks component structure and grader-information leakage, not old-task regression. When experience exists, `library.py` stores the adopted component tree, `EXPERIENCE.md`, and an index for later tasks in the same domain.
- **Models and stage**: Inference-time improvement of the harness around fixed models. The inspected loop invokes improver and executor models without training target-model or engineer/generator weights. Cross-task recursion primarily accumulates harnesses and experience; it does not establish evolution of the optimizer implementation itself.
- **Generalization and regression limits**: The paper reports evaluations on WorkBuddy, JobBench, and LAB. The library enables cross-task reuse, but guarantees neither cross-domain transfer nor preservation of old-task performance. `selection_pool` explicitly includes only final candidates, excludes the baseline, and permits no abstention; the inspected selection path has no per-task regression gate over an old-task suite. Applying it to skill improvement requires adding baseline retention, old-task replay, and rejection of regressing candidates.
- **Provenance, activity, and inspection scope**: Author implementation from Google Research. The code-release commit is dated 2026-10-08 and the first paper submission 2026-10-09; a further code commit is dated 2026-10-09, whereas the pinned version's 2026-10-14 update only fixes the paper link. Core paths above were statically inspected on 2026-10-19; no experiments or performance reproduction were run. The official README notes that default network access can leak evaluation information, so isolation settings matter when interpreting results.

#### AnyRSI (formerly OpenRSI)

[Official repository](https://github.com/TraceLite-AI/openrsi) · [Pinned commit](https://github.com/TraceLite-AI/openrsi/commit/294012431f8743a86640c59d110618701d52adf5) · [HarnessEvolvable](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/harness/anyrsi_harness/__init__.py) · [HoldoutGate](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/gate/anyrsi_gate/__init__.py) · [PolicyGuard](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/components/guard/anyrsi_guard/__init__.py) · [Runtime loop](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/runtime/anyrsi_runtime/loop.py) · [RSIHub code and weight example](https://github.com/TraceLite-AI/openrsi/blob/294012431f8743a86640c59d110618701d52adf5/examples/rsihub_weights/README.md)

- **Primary modification target**: Agent / harness / optimizer source code. `HarnessEvolvable` snapshots an agent repository as Git versions and updates agent/harness files through writes, deletes, or unified diffs within configured mutable paths. The same framework can configure prompts, memory, executable skills, and model checkpoints as additional evolvables. Which assets change depends on the run configuration; framework support alone does not mean every run edits all of them.
- **Evaluation loop and safeguards**: The runtime sends train trajectories to attribution and proposal components, scores candidates on holdout, and reserves the sealed/final split for final evaluation; `PolicyGuard` checks patch content and protected paths. `HoldoutGate` can require aggregate improvement and optionally enforce per-task or per-cell no-regression conditions. The per-task limit is optional by default, and protection covers only configured gate tasks; it does not guarantee no regression on every historical task or out-of-distribution scenario. The gate, guard, sealed tests, and budget are not evolved.
- **Model and training boundary**: Harness/prompt/skill proposals are generated through model inference, which is distinct from training proposer weights. The optional weight component can build data from training trajectories and call its built-in trainer or an external command such as verl, updating the target agent's checkpoint. The RSIHub configuration describes a Qwen3-32B/verl SFT setup, but its README marks it as not yet run on real hardware. This should not be conflated with the separately reported Qwen2.5-0.5B CPU run or treated as verified large-scale joint training.
- **Generalization and regression evidence**: The official README reports toy/model experiments in November 2026. It also reports that direction guidance reduced fresh-task scores for gpt-4o-mini from 0.58 to 0.40–0.44 (all nine runs), while making no clear difference on gpt-6.1-terra, showing that effects depend on model and task. A recorded Terminal-Bench run could not support a method-quality conclusion because many verifiers did not start; later updates added unscorable-case handling and gate-task preflight. The 382 tests cited by the repository are author CI evidence; this entry did not run tests or reproduce results.
- **Source and date boundary**: The project was renamed from OpenRSI to AnyRSI in November 2026. The implementation and examples above were statically inspected at pinned main commit `294012431f8743a86640c59d110618701d52adf5` on 2026-11-16. This entry relies on the official repository and README; it does not claim a paper, independent performance verification, or universal non-regression.

#### AntOmniEvo (Terminus-KIRA)

[Official description / repository](https://github.com/ant-research/AntOmniEvo) · [antomnievo/model/tunable_artifact_defs/terminalbench_kira_tunable_artifact_def.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/model/tunable_artifact_defs/terminalbench_kira_tunable_artifact_def.py) · [antomnievo/system/terminalbench/terminalbench_system.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/system/terminalbench/terminalbench_system.py) · [antomnievo/optimizer/optimizer.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/optimizer/optimizer.py) · [antomnievo/evolution_algorithm/pareto_frontier.py](https://github.com/ant-research/AntOmniEvo/blob/8399940fc9f691fdd393de40518c72529d7c2708/antomnievo/evolution_algorithm/pareto_frontier.py)

- **Primary modification target**: Agent / harness / optimizer source code, scoped to the Terminus-KIRA example rather than every use of this generic framework. Its schema prioritizes tool, execution-loop, middleware, and context edits in `agent/kira_agent.py`, alongside `skill/SKILL.md`, scripts, and references.
- **Write-back and loading**: Candidates retain tunable-artifact directories. `terminalbench_system.py` passes each directory through `--artifact-dir`, defaulting to `agent.kira_agent:AgentHarness`. This changes the executing agent, not a submitted task answer; recursive rewriting of the optimizer itself is not established. The inspected loop uses model inference to edit files without training executor or proposer weights.
- **Selection and regression limits**: `optimizer.py` accepts positive batch gains meeting a threshold, or a perfect batch, then evaluates and records validation scores. Pareto selection retains different strengths but also truncates by average score when capacity is exceeded. Individual-task regressions remain possible. Generalization requirements written into the schema are not experimental evidence.
- **Engineering value and scope**: Explicit edit layers, isolated candidate directories, batch challenges, and validation records are reusable patterns. Skill deployments still need restricted edit surfaces and old-task rejection rules. Pinned author implementation above; latest optimizer-source commit dated 2026-10-16 and proposer-source commit 2026-10-08. Schema, runtime wiring, optimization, and selection paths inspected 2026-10-22. No external runtime installation, experiments, performance reproduction, or cross-scenario non-regression verification performed.

<a id="program"></a>

### Target-task programs and algorithms

#### AlphaEvolve

[Paper / original description](https://arxiv.org/abs/2506.13131)

- **Primary modification**: Problem-solving algorithms/programs, such as mathematical constructions and compute kernels.
- **Weight boundary**: The original method primarily searches programs; base LLM training was not confirmed here.
- **Source / material findings**: A complete official AlphaEvolve core implementation was not located. Public results/examples are distinct from a complete search system. OpenEvolve is listed separately as a third-party implementation.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

#### FunSearch

[Paper / original description](https://www.nature.com/articles/s41586-023-06924-6) · [Public repository](https://github.com/google-deepmind/funsearch) · [Inspected entry: implementation/sampler.py](https://github.com/google-deepmind/funsearch/blob/cc53f274237d7ab05c19df939edbc1f9616a7c19/implementation/sampler.py)

- **Primary modification**: The body of a designated function to evolve.
- **Weight boundary**: The inspected open core uses LLM sampling and program scoring.
- **Source / material findings**: sampler.py generates function candidates, evaluator.py scores them, and programs_database.py stores the population. Release of the core does not automatically include all models and resources used in the paper.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ShinkaEvolve

[Paper / original description](https://arxiv.org/abs/2509.19349) · [Public repository](https://github.com/SakanaAI/ShinkaEvolve) · [Inspected entry: shinka/core/async_runner.py](https://github.com/SakanaAI/ShinkaEvolve/blob/8adc053a2ce4511ad2ac310e004c530a73fb974a/shinka/core/async_runner.py)

- **Primary modification**: Target program code; optional evolution of mutation/system prompts.
- **Weight boundary**: The program-evolution core is distinct from base LLM training.
- **Source / material findings**: async_runner.py manages program variants; prompt_evolver.py separately evolves system prompts. The inspected version supports more modification targets than program code alone.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ThetaEvolve

[Paper / original description](https://arxiv.org/abs/2511.23473) · [Public repository](https://github.com/ypwang61/ThetaEvolve) · [Inspected entry: openevolve_adapted/openevolve/controller.py](https://github.com/ypwang61/ThetaEvolve/blob/7c12898f5d7627af403e3aca643af76199fb5c20/openevolve_adapted/openevolve/controller.py)

- **Primary modification**: Target programs and the program-generation policy.
- **Weight boundary**: Includes evolution and RL-training directions; actual trained parameters depend on configuration.
- **Source / material findings**: The controller/runtime entry points in openevolve_adapted and run.sh were inspected; the source includes training scripts. It should not be described as having permanently frozen weights.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ELM

[Paper / original description](https://arxiv.org/abs/2206.08896) · [Public repository](https://github.com/CarperAI/OpenELM) · [Inspected entry: src/openelm/mutation_model.py](https://github.com/CarperAI/OpenELM/blob/c844e149e3f59fef546e0bc55f4e12e0f192feb9/src/openelm/mutation_model.py)

- **Primary modification**: Program populations and code diffs; the paper also has a phase training models on evolved data.
- **Weight boundary**: Separate the search implementation from subsequent training phases in the paper.
- **Source / material findings**: OpenELM's mutation_model.py generates code and applies diffs. This is a public library implementation, rather than evidence that all original-paper training experiments have been reproduced.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### OpenEvolve

[Paper / original description](https://github.com/algorithmicsuperintelligence/openevolve) · [Public repository](https://github.com/algorithmicsuperintelligence/openevolve) · [Inspected entry: openevolve/controller.py](https://github.com/algorithmicsuperintelligence/openevolve/blob/9196d8763300d1e46cc8b48cb0dc987966db3d48/openevolve/controller.py)

- **Primary modification**: Source of the program being optimized and its candidate population.
- **Weight boundary**: The inspected core generates code variants through LLM calls without base LLM training.
- **Source / material findings**: openevolve/controller.py manages evolution, evaluation, checkpoints, and best_program.code. This is a third-party AlphaEvolve-style framework rather than DeepMind's original implementation.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### TimeRSI

[Paper / 论文](https://arxiv.org/abs/2610.19725) · [Author repository / 作者仓库](https://github.com/haoxin1998/TimeRSI)

- **Primary target: Target-task programs and algorithms.** A coding agent generates `candidate.py` with `predict(view, tools, memory)` and Python helpers, revising features, target transforms, forecast corrections and expert combinations. `ProgramBank.add()` stores immutable candidates; `search()` saves `PROGRAM-BANK.json` and exports `selected_program.py`. Routing/blend configurations and feedback are auxiliary changes. The inspected path does not rewrite the improver itself or evolve SKILL.md files.
- **Models and stages:** code research uses coding-model inference while keeping the TimesFM foundation model frozen; it does not fine-tune the coding model. Candidates may fit auxiliary CPU experts on visible historical data, and `experts.py` contains `model.fit()`, so the whole system is not training-free. Deployment composition adjusts combinations of existing candidates using completed-forecast feedback.
- **Generalization and regression boundaries:** `search()` separates research windows R from selection windows S and retains the incumbent when history is insufficient. `choose_selection()` minimizes mean SQL or loss relative to Raw on S: an aggregate historical-loss criterion, not a hard non-regression gate for every old task. `composition.py` exposes feedback only once its forecast end is observable; this supports a temporal boundary but is not a completed leakage audit. The paper reports experiments across tasks and coding/forecasting models; these were not reproduced here and do not guarantee improvement on future distributions or every old scenario.
- **Engineering value and provenance:** useful ideas include separate historical selection windows, immutable candidate archives, reevaluation of older programs and delayed feedback visibility. Paper v1 was submitted on 2026-10-14. The paper directly links the author repository; the inspected commit is dated 2026-10-14 and includes implementation, not only documentation. A Git commit timestamp does not establish the first public release date. Code is Apache-2.0; model-weight licensing is separate. This was static inspection only, without installing dependencies, executing code or reproducing performance.
- **Source inspection (2026-10-16, pinned commit):**

[agent.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/agent.py) · [search.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/search.py) · [core.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/core.py) · [temporal_selection.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/temporal_selection.py) · [composition.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/composition.py) · [experts.py](https://github.com/haoxin1998/TimeRSI/blob/76f73745874cae9587433801fa5865a8a228b549/src/timersi_u1/experts.py)

<a id="weights"></a>

### Model weights and updates coupled with weight training

#### MemAct

[Paper / original description](https://arxiv.org/abs/2510.12635) · [Public repository](https://github.com/ADaM-BJTU/MemAct) · [Inspected entry: verl/experimental/agent_loop/mem_agent_loop.py](https://github.com/ADaM-BJTU/MemAct/blob/eba053e0d02e779b658a2db110d8697f157022c1/verl/experimental/agent_loop/mem_agent_loop.py) · [Additional source: verl/trainer/main_ppo.py](https://github.com/ADaM-BJTU/MemAct/blob/eba053e0d02e779b658a2db110d8697f157022c1/verl/trainer/main_ppo.py)

- **Primary modification**: A trained memory-management policy; runtime messages and working memory.
- **Weight boundary**: Actor weights are trained; runtime actions also edit/prune context.
- **Source / material findings**: mem_agent_loop.py executes memory actions such as deleting messages; main_ppo.py constructs RayPPOTrainer and calls fit().
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### ScoreFlow

[Paper / original description](https://arxiv.org/abs/2502.04306) · [Public repository](https://github.com/Gen-Verse/ScoreFlow) · [Inspected entry: ScoreFlow/DPOtrainer.py](https://github.com/Gen-Verse/ScoreFlow/blob/2492563838f75d00c6830b6c5373fa3a81b2dbc8/ScoreFlow/DPOtrainer.py)

- **Primary modification**: Workflow-generator model weights and generated workflow code.
- **Weight boundary**: The generator is trained with DPO; this is more than workflow search without weight updates.
- **Source / material findings**: ScoreFlow/DPOtrainer.py defines DPOTrainer; generate.py generates workflows. Distinguish the workflow-generator model from the models executing the workflow.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### FlowReasoner

[Paper / original description](https://arxiv.org/abs/2504.15257) · [Public repository](https://github.com/sail-sg/FlowReasoner) · [Inspected entry: code/metagpt/ext/aflow/scripts/optimizer.py](https://github.com/sail-sg/FlowReasoner/blob/e22572e0f8997ff93f8421529fe6a01a4dfb8286/code/metagpt/ext/aflow/scripts/optimizer.py)

- **Primary modification**: A query-level workflow-generator model and its generated workflows.
- **Weight boundary**: The authors describe SFT and RL updates to the meta-agent; training implementation was not confirmed in the inspected key files.
- **Source / material findings**: The inspected optimizer.py generates/evaluates graphs. The README's Training Stage points to LLaMA-Factory/EasyRL. Runtime code is present; complete training reproducibility remains unverified.
- **Evidence status**: Runtime source inspected; training supported by documentation only; no experiments were run.

#### SIA

[Paper / original description](https://arxiv.org/abs/2605.27276) · [Public repository](https://github.com/hexo-ai/sia) · [Inspected entry: sia/orchestrator.py](https://github.com/hexo-ai/sia/blob/7fd04d07bd2f47a110115674432b73622ebf7455/sia/orchestrator.py)

- **Primary modification**: Harness/target-agent code and optional RL weight-update processes.
- **Weight boundary**: Harness and weights are separate modes; both need not change in every round.
- **Source / material findings**: sia/orchestrator.py selects harness/code or weights/RL mode according to focus; the weights path requires Tinker. Distinguish optimization-target weights from calls to an engineer model.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### G-Skill

[Paper](https://arxiv.org/abs/2611.36935) · [Author project page](https://xmudeeplit.github.io/G-Skill/) · [Author repository](https://github.com/XMUDeepLIT/G-Skill) · [Skill graph, construction and retrieval](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/step_skill.py) · [Training entry point](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/main_g_skill.py) · [Skill storage and evaluation design](https://github.com/XMUDeepLIT/G-Skill/blob/cb31b1c36b1899f5031a0e8b7d7b73b4426b1f6b/recipe/g_skill/README.md)

- **Primary modification**: Model weights or updates coupled with weight training. A persistent state-transition graph per task instance accumulates edges across trajectories. Reverse BFS derives a task-level shortest-path Task Skill and state-level Step Skills. Retrieved skills guide later rollouts while the graph and skills continue evolving during training. The implementation lives in `recipe/g_skill`; the repository says the official GraphGPO recipe remains unchanged.
- **Models and training stage**: The paper evaluates Qwen2.5-3B-Instruct and Qwen3-4B-Instruct-2507. The training entry point initializes `RayPPOTrainer` and calls `fit()`. Experiment scripts configure GRPO or GraphGPO. The modified artifacts include persistent skill graphs and derived skills, as well as the acting policy weights updated by RL. Changes to the task environment are not treated as learned artifacts.
- **Transfer and regression evidence**: The paper reports results on ALFWorld and WebShop across two model families. ALFWorld evaluation covers 140 valid_seen games across six task families and reports five seeds. WebShop compares methods on the same 64 test slots. Authors report reusable-skill gains, while the evaluation does not impose a continual-update gate that preserves every earlier task score. It cannot establish transfer to uncovered settings or guarantee no regression on old tasks.
- **Source and result scope**: Paper v1 was submitted on 2026-11-27 and v2 revised on 2026-12-17. The author repository's pinned commit `cb31b1c` updated author information, an ablation table and scripts on 2026-12-18. I statically inspected the listed implementation paths on 2026-12-22 and did not run training or reproduce the experiments.

#### Sage Evolve

[Paper](https://arxiv.org/abs/2612.24800) · [Author repository](https://github.com/InternLM/Sage-Evolve) · [Project page](https://sage-evolve.github.io/) · [Seven-stage evolution pipeline](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/sage-evolve-pipeline/SKILL.md) · [Experiment memory skill](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/experiment-memory/SKILL.md) · [Experiment-record script](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/experiment-memory/scripts/record_experiment.py) · [Training runner](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/oss-sft-runner/SKILL.md) · [AReaL SFT entry point](https://github.com/InternLM/Sage-Evolve/blob/0a5c9e3b78d52dbdbf1088b9fefb8c427675553f/skills/oss-sft-runner/scripts/train_areal_sft.py)

- **Primary modification**: Model weights and updates coupled with weight training. Evaluation diagnoses guide controlled data and training experiments. One of five training frameworks runs SFT and evaluates the new checkpoint. The experiment tree records hypotheses, data recipes, protected metrics, results and rollback rationale. Experience is distilled across rounds into reusable post-training strategy skills, and the execution workflow evolves.
- **Training and evaluation boundary**: The paper reports post-training a 35B-parameter MoE model with about 3B active parameters, named Sage-Evolve-35B-A3B. The task-solving model is trained. Sage Atlas creates and maintains a dynamic evaluation bank behind a black-box boundary. The training side receives capability-cell aggregates and diagnostics while items and grading details stay hidden. The framework also supports external CLI harnesses such as Claude Code, Codex, OpenCode and DeepSeek. This does not imply those CLI models are trained.
- **Transfer and regression evidence**: The paper reports gains across versions and says the advantage remains after replacing evaluation questions. Fixed public benchmarks also serve as stable anchors. The framework offers a way to expand the evaluation surface during continued post-training. The paper does not establish per-task non-regression across every old task. Black-box scores still depend on generated-item quality and coverage.
- **Source and dates**: The paper was submitted on 2026-12-15. Author repository commit `0a5c9e3` on 2026-12-16 added the paper release news and updated the framework figure. I statically inspected the three workflow skills on 2026-12-23 and did not run training, evaluation or reproduce paper results. The README and paper use different counts for public benchmarks, so this entry omits the count.

#### SEAL

[Paper / original description](https://arxiv.org/abs/2506.10943) · [Public repository](https://github.com/Continual-Intelligence/SEAL) · [Inspected entry: general-knowledge/src/EM/train_SFT.py](https://github.com/Continual-Intelligence/SEAL/blob/6d9c9f9ee392c6cc618e771f399d436d190f6ca4/general-knowledge/src/EM/train_SFT.py)

- **Primary modification**: Self-generated training data/update configurations and adapted model weights.
- **Weight boundary**: The inner loop adapts the model; the outer loop learns a self-edit generation policy.
- **Source / material findings**: few-shot/self-edit.py constructs test-time training data; general-knowledge/src/EM/train_SFT.py constructs SFTTrainer and calls train(). This goes beyond prompt editing.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### CycleResearcher

[Paper / original description](https://arxiv.org/abs/2411.00816) · [Public repository](https://github.com/zhu-minjun/Researcher) · [Inspected entry: ai_researcher/cycle_researcher.py](https://github.com/zhu-minjun/Researcher/blob/8c1b253092f3f41b3efc414fb189004855bb49f8/ai_researcher/cycle_researcher.py)

- **Primary modification**: Research-paper generator/reviewer model weights; paper text at runtime.
- **Weight boundary**: The paper involves training; the inspected public entry point primarily loads models and runs inference.
- **Source / material findings**: cycle_researcher.py is a paper-generation inference interface. Complete iterative RL-training source was not confirmed. Code/weights use a custom license and should not automatically be treated as MIT-style open source.
- **Evidence status**: Runtime source inspected; training supported by documentation only; no experiments were run.

#### Self-HPO

[Paper](https://arxiv.org/abs/2610.22791) · [Author explanation](https://www.cs.virginia.edu/~tqf5qb/blog/self-hpo/) · [Repository](https://github.com/MSR-Orchard/Self-HPO) · [scripts/h_step/propose_prompt.tmpl](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/propose_prompt.tmpl) · [scripts/h_step/record_result.py](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/record_result.py) · [scripts/h_step/run_h_step.sh](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/h_step/run_h_step.sh) · [scripts/p_step/run_p_step.sh](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/scripts/p_step/run_p_step.sh) · [harnesses/self-hpo/agent.py](https://github.com/MSR-Orchard/Self-HPO/blob/3c3d0bd93a8a5a72399c855783460b141ea27d49/harnesses/self-hpo/agent.py)

- **Primary modification target**: Model weights and updates coupled with weight training. It alternates coding-agent harness source edits and policy weight updates. The H-step proposal explicitly edits `agents/CAND/agent.py` by adding a runtime mechanism to its parent; the released final harness includes submission interception, file-coverage checks, and import reminders, rather than just SKILL.md edits.
- **Models and stages**: The H-step freezes the current policy, which analyzes failures and proposes candidates. The P-step's `run_p_step.sh` launches Slime GRPO actor training under the selected harness. In Self-HPO, the task solver and harness proposer are the same round's policy, and the trained policy is used in the next round. The separate HPO comparison uses an external proposer; that is not a requirement of Self-HPO.
- **Source and regression controls**: `run_h_step.sh` retains candidate records and exports the highest-scoring retained harness. `record_result.py` records gained/lost tasks relative to the seed. Promotion requires an average score at least one percentage point above the best retained score, more gained than lost tasks, and actual activation of the new mechanism. Some regressions are therefore allowed. Recording a McNemar p-value does not make it a promotion threshold, and retaining parent methods does not preserve behavior automatically.
- **Generalization evidence and engineering value**: The authors report Python-only training and transfer evaluation on SWE-Bench Multilingual and Pro outside the optimization loop, while disclosing regressions on the subset of previously consistently solved tasks. Useful mechanisms include per-task gain/loss tracking, activation markers, and alternating harness/weight optimization. Preserving old scenarios requires an additional independent regression suite and stricter rejection rules.
- **Provenance and inspection limits**: The author page links to the MSR-Orchard implementation. The paper was first submitted on 2026-10-16; the repository's initial public-code commit is dated 2026-10-19, as is the author explanation. Candidate selection, the released harness, and training launcher above were statically inspected on 2026-10-20. Training, evaluation, and performance reproduction were not run; the complete Slime training stack was not audited.

#### TinyAstral

[Paper / original description](https://arxiv.org/abs/2610.41216) · [Public repository](https://github.com/Garfield-kh/TinyAstral) · [rsi/rsi/loop.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/loop.py) · [rsi/rsi/gate.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/gate.py) · [rsi/rsi/patch.py](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/patch.py) · [rsi/rsi/rules.yaml](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/rsi/rsi/rules.yaml) · [train/train.sh](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/train/train.sh) · [docs/training.md](https://github.com/Garfield-kh/TinyAstral/blob/348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c/docs/training.md)

- **Primary modification**: First evolves the robot agent harness (tools/primitives, perception wrappers, tool returns, failure handling, and task memory), then trains compact student-model weights; this combines harness evolution with weight training.
- **Models and stages**: Stage 1 keeps the Qwen3.8-Flash-Next teacher weights frozen during the loop. The master/proposer may be an external LLM, a human, or a CLI agent; it is not the model trained by this loop. Stage 2 freezes the teacher and final harness, then fully fine-tunes Qwen3.5-0.8B/2B/4B students on teacher decisions plus real-robot data; the training script freezes the vision tower and aligner.
- **Source findings and old-task gate**: loop.py lints each candidate diff, applies it in a sandbox, and runs an optional audit before paired comparison with the parent harness on the same task/seed pairs. gate.py places target tasks and non-target samples where the new component fired in J, and other non-target samples in U. Acceptance requires a positive one-sided lower confidence bound on J, positive net wins on target tasks, no statistically supported U regression past its threshold, and no new-component marker in parent traces. rules.yaml sets the U regression threshold to -2 pp.
- **Generalization evidence and limits**: The authors report that the frozen teacher rises from 33.4% to 63.6% success on RoboTwin and the 4B student reaches 62.8%; they also report that the student is close to a 552B planner using the same harness on three embodied benchmarks never used for RSI or training. The paired gate protects aggregate prespecified groups; it does not guarantee every old task or triggered scenario is regression-free. Student fine-tuning is not a per-task no-forgetting guarantee.
- **Provenance and inspection limits**: The paper was submitted on 2026-10-30. Sources are pinned to public-repository commit `348de8d0ea24fa8ee75bf7611b1c9ff7d05eb28c` (2026-11-07). The code is Apache-2.0; the README labels released weights and data CC BY-NC-SA 4.0 (non-commercial). The listed paths were inspected statically; training, evaluation, and performance reproduction were not run.

<a id="research"></a>

### Research artifacts, experiment code, and synthetic data

#### The AI Scientist-v2

[Paper / original description](https://arxiv.org/abs/2504.08066) · [Public repository](https://github.com/SakanaAI/AI-Scientist-v2) · [Inspected entry: ai_scientist/treesearch/agent_manager.py](https://github.com/SakanaAI/AI-Scientist-v2/blob/96bd51617cfdbb494a9fc283af00fe090edfae48/ai_scientist/treesearch/agent_manager.py)

- **Primary modification**: Experiment implementation code, experiment-tree nodes, results, and paper artifacts.
- **Weight boundary**: Experiments may train the research subject, which is distinct from training the scientist agent.
- **Source / material findings**: treesearch/agent_manager.py manages research stages and candidate implementations. This improves research-task solutions and should not automatically be labeled recursive rewriting of the agent's own source.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Dolphin

[Paper / original description](https://arxiv.org/abs/2501.03916) · [Public repository](https://github.com/Alpha-Innovator/Dolphin) · [Inspected entry: dolphin_utils/experiments_utils.py](https://github.com/Alpha-Innovator/Dolphin/blob/62eee0974408b1faac1c493ff46c626fd1fa62d6/dolphin_utils/experiments_utils.py)

- **Primary modification**: Research ideas, experiment implementations, and feedback records.
- **Weight boundary**: Separate experiment-model training from training the Dolphin agent itself.
- **Source / material findings**: launch_dolphin.py organizes rounds of ideas/experiments; experiments_utils.py manages code implementation and feedback. It primarily changes research artifacts rather than the entire research agent itself.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### NovelSeek / InternAgent

[Paper / original description](https://arxiv.org/abs/2505.16938) · [Public repository](https://github.com/Alpha-Innovator/InternAgent) · [Inspected entry: internagent/stage.py](https://github.com/Alpha-Innovator/InternAgent/blob/fa8c3eedfa9751d3752ea6eb49220b303ac2397d/internagent/stage.py)

- **Primary modification**: Research plans, experiment code, and historical ideas/experience.
- **Weight boundary**: Research tasks may train models; this does not imply fine-tuning the base agent in every round.
- **Source / material findings**: internagent/stage.py includes generate_ideas, a historical idea graph, and experiment stages. The current repository may extend beyond the original NovelSeek paper; read the pinned commit.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### AI co-scientist

[Paper / original description](https://arxiv.org/abs/2502.18864)

- **Primary modification**: Research hypotheses, reviews, and ranked candidates.
- **Weight boundary**: Paper-level mechanism classification; the author's core implementation is unconfirmed.
- **Source / material findings**: AI co-scientist produces research hypotheses. Third-party imitations should not be presented as the official implementation.
- **Evidence status**: Paper/documentation; core source unverified; no experiments were run.

#### AIDE

[Paper / original description](https://arxiv.org/abs/2502.13138) · [Public repository](https://github.com/WecoAI/aideml) · [Inspected entry: aide/agent.py](https://github.com/WecoAI/aideml/blob/60b3978ddf65b71f86eb7c64506965048a1398cf/aide/agent.py)

- **Primary modification**: ML experiment scripts for task solutions and a search tree.
- **Weight boundary**: It trains the model under study, rather than the AIDE agent.
- **Source / material findings**: aide/agent.py uses _draft/_improve/_debug to generate and improve code nodes. It searches task programs without changing its own agent framework by default.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

#### Autodata

[Paper / original description](https://arxiv.org/abs/2606.25996) · [Public repository](https://github.com/facebookresearch/RAM) · [Inspected entry: projects/autodata/README.md](https://github.com/facebookresearch/RAM/blob/1212d8b1ce44ced96eedfe1e405be72edc4d7064/projects/autodata/README.md)

- **Primary modification**: Synthetic tasks/questions/rubrics; the outer loop can also modify the data-generation harness.
- **Weight boundary**: Official descriptions also include downstream model training on generated data.
- **Source / material findings**: The inspected RAM/projects/autodata contains documentation and figures; corresponding complete generation/meta-optimization code was not located. The official article describes meta-optimization through harness-code diffs, so it should not be reduced to challenger-prompt updates.
- **Evidence status**: Official materials reviewed; core implementation unverified; no experiments were run.

#### ResearchAgent

[Paper / original description](https://arxiv.org/abs/2404.07738) · [Public repository](https://github.com/JinheonBaek/ResearchAgent) · [Inspected entry: code/pipelines/research_pipeline.py](https://github.com/JinheonBaek/ResearchAgent/blob/babb49b51ebfcebedc39ccde12c9785be7bef46c/code/pipelines/research_pipeline.py)

- **Primary modification**: Research-problem, method, and experiment-design text.
- **Weight boundary**: The inspected pipeline generates and reviews through model calls without LLM training.
- **Source / material findings**: research_pipeline.py iteratively updates problems/methods/experiments. The modified object is research content rather than the agent runtime framework source.
- **Evidence status**: Key source paths statically inspected; no experiments were run.

<a id="recursive-boundary"></a>
## Which methods approach recursive self-improvement?

| Type | Examples | Interpretation |
| --- | --- | --- |
| Optimizer code becomes the optimization target | STOP, Hyperagents | Direct entry points for checking whether the improver can modify itself |
| Agents modify their own implementation and validate successors | DGM, SICA, Gödel Agent, Ouroboros | Own-source editing surfaces exist; sustained improvement still requires experiments |
| External search optimizes a harness | Meta-Harness, AFlow, GEPA | The search target changes; the searcher is not necessarily recursively rewritten |
| Models learn to perform edits | Harness-R1, FlowReasoner, ScoreFlow | Separate engineer/generator training from target-agent updates |
| Experience or skills accumulate | ACE, ReasoningBank, Voyager, SkillWeaver | Persistent learning assets exist; this does not directly demonstrate growth in meta-improvement capability |
| Task solutions or research content improve | FunSearch, AIDE, ResearchAgent | Task-side optimization; without editing its own searcher, it is not classified as strict RSI |

<a id="evaluations"></a>
## Evaluation, verification, background, and risk entries

These resources provide evaluation feedback, theoretical background, and risk analysis. Theories, surveys, and benchmarks do not themselves autonomously edit an agent; verifier training changes weights but usually acts as an external feedback component.

The table mainly uses original abstracts/official materials to distinguish purposes. **Evaluation and background entries do not imply a full implementation audit.** For RSI-Exam, this review inspected only the pinned README and network-policy document, not the complete grader or task source, and did not run the benchmark. These entries should not be interpreted as verified runnable RSI projects.

| Entry | Actual modification / role | Source and review boundary |
| --- | --- | --- |
| Harness Engineering for Self-Improvement | Concepts and design analysis; does not itself edit an agent | [Original source](https://lilianweng.github.io/posts/2026-07-04-harness/) |
| Speculations Concerning the First Ultraintelligent Machine | Historical theory; not a code project | [Original source](https://doi.org/10.1016/S0065-2458(08)60418-0) (historical literature; full text not reviewed) |
| Recursive Self-Improvement | Discussion of RSI concepts; not a code project | [Original source](https://www.lesswrong.com/posts/JBadX7rwdcRFzGuju/recursive-self-improvement) |
| A Survey of Self-Evolving Agents: What, When, How, and Where to Evolve | Survey classifying self-evolving agents; no modification loop of its own | [Original source](https://arxiv.org/abs/2507.21046) |
| A Comprehensive Survey of Self-Evolving AI Agents | Survey and resource index; not a runnable agent | [Original source](https://arxiv.org/abs/2508.07407) |
| Why LLMs Aren't Scientists Yet | Analysis of failures in automated research; useful for validation design | [Original source](https://arxiv.org/abs/2601.03315) |
| Early Science Acceleration Experiments with GPT-5 | Research application examples; not a publicly released autonomous improver | [Original source](https://arxiv.org/abs/2511.16072) |
| Evaluating Sakana's AI Scientist | Independent assessment of AI Scientist reliability | [Original source](https://arxiv.org/abs/2502.14297) |
| PaperBench | PaperBench evaluates research-reproduction results/code | [Original source](https://arxiv.org/abs/2504.01848) |
| MLE-bench | MLE-bench evaluates ML task code and scores | [Original source](https://arxiv.org/abs/2410.07095) |
| Can Coding Agents Sustain Continual Evolution without Forgetting? | Evaluation of forgetting during continual cross-task evolution. The experiments modify Mini-SWE-Agent prompts, control flow, and tools. DeepSeek-V4-Flash-0731 performs both task execution and harness evolution; model weights are not updated. The paper reports Meta-Harness dropping from 94% to 32% on SWE-bench after five evolution rounds on FeatureBench. This is a forgetting diagnosis and evaluation resource, not a mitigation method or a guarantee against regressions. | [Paper](https://arxiv.org/abs/2611.03219) · [Pinned README](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/README.md) · [AHE evolution loop](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/agentic-harness-engineering/evolve.py) · [Cross-dataset config](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/agentic-harness-engineering/configs/experiments/swebench-to-featurebench.yaml) · [Meta-Harness loop](https://github.com/THU-Agent/continual-harness-evolution/blob/bb84e4a68fe0b51d7420ef4413c5061f4f074c04/meta-harness/reference_examples/mini_swe_harbor/meta_harness.py) |
| RSI-Exam 1.0 | 80 research tasks; improvement sees public inputs, then a separate verifier runs the submitted method once on hidden inputs. It evaluates cross-input generalization of the method artifact; it does not modify or train the evaluated model. The authors report 19 model–harness systems and 1,520 rollouts, with every system scoring lower on hidden than visible inputs; these are paper/repository claims, not independently reproduced here. 35 tasks are public and 45 private. This review inspected only the pinned README and network-policy document; the grader and full task source were not audited. | [Paper](https://arxiv.org/abs/2612.12838) · [Author repository](https://github.com/aiming-lab/RSI-Exam) · [Pinned README](https://github.com/aiming-lab/RSI-Exam/blob/f3b92fa9c95e8351a91b5ad0799ce1d2859ba444/README.md) · [Network policy and verification phase](https://github.com/aiming-lab/RSI-Exam/blob/f3b92fa9c95e8351a91b5ad0799ce1d2859ba444/docs/network-policy.md) |
| RE-Bench | RE-Bench evaluates research-engineering task artifacts | [Original source](https://arxiv.org/abs/2411.15114) |
| ScienceAgentBench | ScienceAgentBench evaluates scientific-task scripts and results | [Original source](https://arxiv.org/abs/2410.05080) |
| CORE-Bench | CORE-Bench evaluates computational-reproduction results | [Original source](https://arxiv.org/abs/2409.11363) |
| EXP-Bench | EXP-Bench evaluates complete experimental tasks | [Original source](https://arxiv.org/abs/2505.24785) |
| KernelBench | KernelBench checks GPU-kernel correctness and performance; a feedback source | [Original source](https://arxiv.org/abs/2502.10517) |
| SWE-bench | SWE-bench runs tests on task patches; does not autonomously modify agents | [Original source](https://arxiv.org/abs/2310.06770) |
| Terminal-Bench | Terminal-Bench provides terminal tasks and external verification; does not autonomously rewrite agents | [Original source](https://github.com/laude-institute/terminal-bench) |
| ClawBench | ClawBench provides real web tasks and replayable trajectories | [Original source](https://arxiv.org/abs/2604.08523) |
| HAL | HAL provides evaluation orchestration, costs, and leaderboard infrastructure | [Original source](https://arxiv.org/abs/2510.11977) |
| Let's Verify Step by Step | Trains process reward models and releases process-supervision data; not an agent self-improver | [Original source](https://arxiv.org/abs/2305.20050) |
| Generative Verifiers (GenRM) | GenRM trains generative-verifier weights for filtering/scoring | [Original source](https://arxiv.org/abs/2408.15240) |
| LLMs Cannot Self-Correct Reasoning Yet | Studies intrinsic reasoning self-correction; not a deployable improver | [Original source](https://arxiv.org/abs/2310.01798) |
| Misevolution | Studies risks of weight/memory/tool/workflow evolution; experimental assets do not establish a general regression-free system | [Original source](https://arxiv.org/abs/2509.26354) |
| Defining and Characterizing Reward Hacking | Formal analysis of relationships between proxy and true rewards | [Original source](https://arxiv.org/abs/2209.13085) |
| Scaling Laws for Reward Model Overoptimization | Studies reward-model overoptimization; includes policy-weight optimization experiments | [Original source](https://arxiv.org/abs/2210.10760) |
| Specification Gaming: the Flip Side of AI Ingenuity | Analysis of specification loopholes; useful for evaluator design | [Original source](https://deepmind.google/discover/blog/specification-gaming-the-flip-side-of-ai-ingenuity/) |
| Sycophancy to Subterfuge | Studies reward tampering; includes training and attacks on reward mechanisms | [Original source](https://arxiv.org/abs/2406.10162) |
| Monitoring Reasoning Models for Misbehavior | Studies reasoning monitoring and evasion risks; involves training/monitoring | [Original source](https://arxiv.org/abs/2503.11926) |
| AI Agents That Matter | Analysis of agent-evaluation validity and costs | [Original source](https://arxiv.org/abs/2407.01502) |
| Many SWE-bench-Passing PRs Would Not Be Merged into Main | Report on the gap between passing tests and real mergeability | [Original source](https://metr.org/blog/) (site landing page; specific report unconfirmed) |
| Leakage and the Reproducibility Crisis in ML-based Science | Studies data leakage and reproducibility | [Original source](https://arxiv.org/abs/2207.07048) |
| AgentHarm | AgentHarm tests refusal and task capability; does not autonomously modify agents | [Original source](https://arxiv.org/abs/2410.09024) |
| A Survey on Self-Evolution of Large Language Models | Survey of LLM self-evolution; not a concrete update implementation | [Original source](https://arxiv.org/abs/2404.14387) |
| A Survey of Context Engineering for Large Language Models | Survey of context engineering; not a concrete update implementation | [Original source](https://arxiv.org/abs/2507.13334) |
| Automated Design of Agentic Systems: A Survey | Survey of automatic agent design; not a concrete update implementation | [Original source](https://www.preprints.org/) (site landing page; specific report unconfirmed) |
| Agent Harness for Large Language Model Agents: A Survey | Harness survey and resource index; not an autonomous improver | [Original source](https://github.com/Gloriaameng/Awesome-Agent-Harness) |
| HAT | HAT trains agents to adapt to variable harnesses; distinguish human-reviewed skill/hook/prompt/tool modifications from model training | [Original source](https://arxiv.org/abs/2608.15763) |

## Related fields: frameworks and model-side methods

The following are mechanism-level labels for related methods. Their source was not individually inspected; these are separate from the key-source inspections above.

| Method | Primary change | Original material |
| --- | --- | --- |
| ReAct | Appends reasoning/action/observation trajectories at runtime; a fixed execution paradigm | [Paper](https://arxiv.org/abs/2210.03629) |
| Self-Refine | Revises the current task answer rather than directly editing a persistent skill | [Paper](https://arxiv.org/abs/2303.17651) |
| ReWOO | Generates plans and tool calls; an execution framework without self-rewriting by default | [Paper](https://arxiv.org/abs/2305.18323) |
| SWE-agent | Generates patches to task repositories; its own harness is not the default target | [Paper](https://arxiv.org/abs/2405.15793) |
| OpenHands | Task code/files; the framework itself is not an automatic self-improvement method | [Paper](https://arxiv.org/abs/2407.16741) |
| CodeAct | Uses code as actions; task-environment code rather than automatic self-modification | [Paper](https://arxiv.org/abs/2402.01030) |
| Agentless | Locates/repairs task-repository code; not a self-rewriting agent | [Paper](https://arxiv.org/abs/2407.01489) |
| AutoGen | Multi-agent orchestration and messages; requires an additional update mechanism | [Paper](https://arxiv.org/abs/2308.08155) |
| MetaGPT | Role/SOP execution and software artifacts; requires an additional self-evolution optimizer | [Paper](https://arxiv.org/abs/2308.00352) |
| MemGPT | Runtime memory/context state; distinct from dynamically editing source | [Paper](https://arxiv.org/abs/2310.08560) |
| AIOS | Agent scheduling and runtime infrastructure; not RSI by default | [Paper](https://arxiv.org/abs/2403.16971) |
| MCP | Tool communication protocol/interfaces; the protocol itself does not learn | [Paper](https://arxiv.org/abs/2503.23278) |
| SPIN | Self-play data and target-model weights | [Paper](https://arxiv.org/abs/2401.01335) |
| Self-Rewarding LMs | Preference data, rewards, and model weights | [Paper](https://arxiv.org/abs/2401.10020) |
| Absolute Zero / AZR | Generated tasks/verification feedback and RL model weights | [Paper](https://arxiv.org/abs/2505.03335) |
| R-Zero | Training and weights of task generators/solvers | [Paper](https://arxiv.org/abs/2508.05004) |
| TTRL | Test-time RL updates to model weights | [Paper](https://arxiv.org/abs/2504.16084) |
| DeepSeek-R1 | Reasoning-model RL/SFT weights; official released weights are distinct from complete training source | [Paper](https://arxiv.org/abs/2501.12948) |
| DeepSeekMath / GRPO | Mathematical-model weights and an RL optimization method; not a standalone skill updater | [Paper](https://arxiv.org/abs/2402.03300) |
| STaR | Self-generated reasoning data and fine-tuned weights | [Paper](https://arxiv.org/abs/2203.14465) |
| Self-Instruct | Synthetic instruction data and subsequent fine-tuned weights | [Paper](https://arxiv.org/abs/2212.10560) |
| ReST^EM | Iterative data generation/filtering and model fine-tuning | [Paper](https://arxiv.org/abs/2312.06585) |

Practical articles: [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) and [Effective Context Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents). These are design references with no autonomous modification target; implementations were not inspected in this review.

## Development guidance: improving new scenarios without regressions in existing ones

The following project-design suggestions follow from the mechanisms above and have not been tested in your project.

### Suggested open-source MVP

For the first version, fix the target model and tool interfaces and support two explicit editing surfaces: **textual skill updates** and **bounded Python hook patches**. Draw on gskill/GEPA for the former and Harness-R1 for the latter. More complex own-source modification and weight training can follow once evaluation is trustworthy.

| Module | Inputs / outputs | Reference mechanism |
| --- | --- | --- |
| Trace collector | Scenario, skill version, routing, tool calls, results | Failure trajectories as interpretable feedback |
| Candidate editor | Local skill diffs or hook patches | gskill/GEPA, Harness-R1 |
| Asset registry | Text/code skills, dependencies, applicability conditions, hashes | Voyager, SkillWeaver, MCE |
| Validator | Schemas, syntax, allowed editing surfaces, regression results | Harness-R1, Self-Harness |
| Selector | Candidates improving new scenarios subject to existing-scenario constraints | Constrained optimization; aggregate mean scores alone are insufficient |
| Release registry | Full configuration versions, acceptance reasons, rollback targets | Version archives, review, and recoverable releases |

```mermaid
flowchart TD
    A[Failure trajectories in new scenarios] --> B[Candidate skill diff or hook patch]
    B --> C[Static validation and isolated execution]
    C --> D[Existing-scenario regression + new-scenario validation]
    D --> E{Existing-scenario constraints and budget satisfied?}
    E -->|No| F[Reject and retain previous version]
    E -->|Yes| G[Freeze candidate and configuration]
    G --> H[Independent held-out audit]
    H --> I{Sufficient evidence?}
    I -->|No| F
    I -->|Yes| J[Version release and monitoring]
    J --> K[Roll back on regression]
```

### What regression gates must protect

1. **Complete system state**: skills, hooks, shared prompts, routing, model parameters, dependencies, and memory snapshots. Retaining old skill files alone does not ensure unchanged old behavior.
2. **Per-task and per-scenario outcomes**: record old-success to new-failure flips. Gains on new scenarios must not offset failures in critical existing scenarios.
3. **Randomness**: use paired repeated runs under the same conditions and report success-rate differences and uncertainty. Insufficient evidence is not evidence of zero regression.
4. **A truly independent audit set**: the optimizer must not access final audit cases/failure trajectories. A held-out set repeatedly used for candidate selection becomes validation feedback.
5. **Routing and composition**: adding skills can change retrieval and triggering for old tasks; test the entire pipeline.
6. **Costs**: track deployment tokens, latency, tool calls, and optimization budgets separately. Many additional attempts can explain score improvements.

Finite tests can only support a conclusion that regression was not observed/supported under the tested scenarios and statistical conditions. They cannot guarantee that all future existing scenarios will never regress. Do not interpret any project's aggregate improvement as such a guarantee.

### Recommended entry schema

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

Use separate fields for edited objects, trained components, and verification status so project names do not obscure differences between editing skills, editing hooks, and training an engineer.

<a id="citation"></a>
## How to cite

When citing this index's taxonomy, include the project name, repository URL, commit SHA, access date, and a link to the relevant category or method. On a GitHub file page, press `y` to obtain a commit permalink. For a method or performance claim, also cite its linked original paper or official source.

Suggested format: `Awesome RSI Classified, A Taxonomy of RSI and Self-Improving Agents, https://github.com/jordanking211/awesome-rsi-classified, commit <SHA>, accessed <YYYY-MM-DD>.`

See [CHANGELOG.md](CHANGELOG.md) for editorial changes. A documentation revision date does not mean every project has been re-inspected.

## Usage and maintenance boundaries

- This is a classification and development reference that links to source projects without copying their implementations.
- Implementations, models, and data have their own licenses. Clearly distinguish third-party reproductions, custom licenses, and projects releasing weights only.
- When updating entries, recheck actual write-back/training paths at pinned commits. README titles alone do not justify upgrading evidence status.
- Negative results, old-task flips, costs, and applicability limits are more useful than adding project names without verification status.
