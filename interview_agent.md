面试官问题：你了解 Claude Code 的上下文窗口和 Auto‑Compact 吗？它是怎么做上下文管理的？

回答：
上下文窗口是模型单次推理可用的 token 容量，不等于长期记忆。Claude Code 这类编程 Agent 上下文消耗更快，除了对话，还会不断累积工具定义、文件内容、命令输出、日志、diff 和重试记录，真正占满窗口的通常是工具调用轨迹。

滑动窗口、摘要、RAG、长期记忆、子 Agent 各有局限：滑动窗口容易丢失任务背景，普通摘要容易漏掉约束，RAG 适合查资料、不适合跟踪执行过程，长期记忆适合存固定规则，子 Agent 可以隔离探索噪声但要返回有效结论，单独用都不够。

Claude Code 采用分层上下文管理：先用 glob、grep、read 按需拉取相关代码，减少无关内容；裁剪冗长工具输出；复杂探索交给子 Agent，只把摘要传回主 Agent；稳定规则放在 `CLAUDE.md` 和持久记忆里。

当上下文接近上限时，Auto‑Compact 启动。它不是简单概括对话，而是提炼结构化任务状态：保留目标、约束、关键决策、改动文件、当前进度、待办和风险，剔除冗余日志、无效搜索、已经被覆盖的中间步骤。压缩完成后，系统提示、`CLAUDE.md`、记忆等稳定规则重新加载，配合这份状态摘要继续执行。核心思路：保留状态，丢弃噪音。

加分收尾：Claude Code 的上下文管理，目标不是让模型看到更多内容，而是让它每一步拿到更高价值的信息。

**Interview question:**
Do you understand Claude Code’s context window and Auto‑Compact? How does it manage context?

- **Context window basics**: It is the token budget for one inference, not permanent memory. Claude Code consumes context rapidly because it accumulates tool schemas, file content, command outputs, logs, diffs and retry traces — tool call history is usually the main bottleneck. Common fixes (sliding window, simple summary, RAG, long-term memory, sub-agents) all have tradeoffs and cannot solve the problem alone.
- **Layered context governance**: It first pulls only relevant code via `glob` / `grep` / `read`, trims verbose tool outputs, sends complex exploration to sub-agents (returning only summaries), and stores stable project rules in `CLAUDE.md` + persistent memory.
- **Auto‑Compact**: Not a naive chat summary. It preserves structured task state: user goal, constraints, key decisions, modified files, progress and outstanding risks. It discards redundant logs and obsolete intermediate steps. After compaction, base system instructions, `CLAUDE.md` and memory are restored, with extra context loaded on demand. Core rule: retain state, discard noise.
- **Key takeaway**: Claude Code’s context management is not about letting the model read more tokens. It ensures the model gets high-value information at every step.


**追问 1：为什么不直接把上下文窗口做大？**
扩大窗口只能缓解，无法根治。窗口越大，成本、延迟越高，还会出现注意力稀释。Agent 需要高质量上下文，而不是无限长度。大窗口适合兜底，不能替代上下文治理。

**追问 2：RAG 能不能替代 Auto‑Compact？**
不行。RAG 负责外部知识检索，Auto‑Compact 负责会话执行状态压缩。RAG 用来找相关代码，Auto‑Compact 用来记录任务进度：一个是检索，一个是维持任务状态。

**追问 3：压缩会不会引发幻觉？**
有风险。如果摘要把不确定的内容当成事实，Agent 就会顺着错误状态往下跑。合格的压缩摘要要区分四类信息：已确认事实、推测判断、待验证内容、已排除方案，保留不确定性，不强行生成确定结论。

**追问 4：项目规则写在对话里还是 CLAUDE.md？**
长期稳定规则放到 `CLAUDE.md`；单次临时要求放在当前对话。跨任务通用约束（例如禁止修改数据库 schema）不能只靠聊天传递，因为对话记录可能被压缩；根目录 `CLAUDE.md` 在压缩后会重新注入上下文。

**追问 5：如果由你来设计 Agent 的上下文压缩，怎么做？**
分三步：

1. 统计 token 开销，摸清系统提示、工具定义、文件、日志、对话各自占比；
2. 按价值优先级裁剪：优先砍掉冗余工具输出，保留目标、约束、文件状态和待办；
3. 输出结构化状态摘要，而不是松散的自然语言总结，写明进度、变更、决策、风险。
同时搭配子 Agent 隔离探索过程，防止主上下文被噪音挤占。

**Follow-up 1: Why not just make the context window larger?**
A bigger window can ease the pressure, but it does not fix the root problem. Larger context brings higher cost, higher latency, and attention dilution. What an agent needs is high-quality context, not unlimited context length. A large window works as a safety net, but it cannot replace deliberate context governance.

**Follow-up 2: Can RAG replace Auto‑Compact?**
No. RAG handles retrieval of external knowledge, while Auto‑Compact compresses the in-session execution state. RAG answers questions like “where is the relevant code?” Auto‑Compact preserves “where are we in this task?” One is for lookup; the other is for task continuity.

**Follow-up 3: Does compaction introduce hallucination risk?**
Yes, there is risk. If the summary frames uncertain assumptions as confirmed facts, the agent will keep executing down a wrong path. A good compact summary must separate categories clearly: confirmed facts, speculative judgments, unverified items, and paths that have already been ruled out. It needs to preserve uncertainty instead of turning tentative steps into final conclusions.

**Follow-up 4: Should project rules live in the chat history or in `CLAUDE.md`?**
Stable, long-lived rules belong in `CLAUDE.md`. One-off task requirements stay in the current conversation. If a rule applies across many tasks — for example, “do not modify the database schema” — it should not rely on a single chat message, because early conversation turns may get compacted away. Root-level `CLAUDE.md` and persistent memory get re-injected after compaction.

**Follow-up 5: How would you design context compression for an agent yourself?**
I would approach it in three stages. First, track the token budget breakdown: system prompts, tool schemas, file content, command outputs, and conversation history. Second, compress by information value: raw tool logs get trimmed first, while goals, constraints, file state, and pending work are mandatory to keep. Third, produce a structured state summary rather than a loose natural-language recap, explicitly listing objectives, progress, modified files, key decisions, open items, and risks. I would also use sub-agents to isolate exploratory work so the main context does not get flooded with noise.


**普通开发者怎么把 Claude Code 用得更稳？**
理解原理之后，使用思路就很清晰：

1. 一个会话只承载一个主任务。不要在同一会话里同时修 bug、重构、新增功能、讨论方案。任务混杂时，Auto‑Compact 很难维护准确的任务状态。
2. 稳定规范写进 `CLAUDE.md`。技术栈、测试指令、禁止修改范围、代码风格这类长期规则，不要只靠口头聊天告知。
3. 不要无脑粘贴完整长日志。优先交给工具读取，只提供关键报错片段。
4. 任务复杂时，可以主动用 `/compact focus on ...`，明确指定需要重点保留的模块、bug 或改动方向。
5. 切换新任务直接 `/clear`，避免旧任务残留信息污染新流程。

很多时候 Agent 行为漂移，并不是模型本身能力不足，而是上下文混杂、噪音太多。

**结尾总结**
Claude Code 的上下文问题，核心不在于 200K 这类窗口上限够不够。真正要解决的判断是：在 Agent 持续执行时，哪些信息需要继续指导后续决策，哪些信息应当及时移出上下文。
会操作 Claude Code 只是熟练使用工具；能讲清楚上下文窗口、Auto‑Compact、子 Agent 隔离、`CLAUDE.md` 重注入、任务状态快照，才代表理解 Agent 工程。

**How can regular developers use Claude Code more reliably?**
Once you understand the internals, the best practices follow naturally.
First, stick to one primary task per session. Avoid mixing bug fixes, refactoring, feature additions and design discussions in the same chat. Mixed tasks make it hard for Auto‑Compact to preserve correct state.
Second, put stable rules in `CLAUDE.md`. Things like tech stack, test commands, off-limits areas and code style should not live only in chat messages.
Third, avoid dumping full long logs. Let tools fetch outputs when possible, and provide only critical error snippets.
Fourth, for complex work, use `/compact focus on ...` explicitly to tell it which module, bug or change direction to prioritize.
Fifth, run `/clear` before starting a new task, so old context does not pollute new work.
A lot of agent drift is not caused by weak model capability, but by messy, noisy context.

**Closing thought**
The real issue with Claude Code’s context is not whether a 200K token limit is enough. The core question is: as the agent runs, which information should shape the next decision, and which should be retired from context.
Being able to use Claude Code well is just tool proficiency. Understanding context windows, Auto‑Compact, sub-agent isolation, `CLAUDE.md` re-injection and task state snapshots shows deeper knowledge of agent engineering.




Agent = Model + Harness。换模型拉高能力上限，搭建 Harness 保障落地稳定性、持续迭代。优秀 Agent 不只是能完成任务，还可以越跑越强。
英文：
An Agent = Model + Harness. Swapping the model raises the ceiling; building the harness improves production readiness. A strong agent does not merely complete tasks — it improves over time.

---

## 1. 不要只死磕模型和 Prompt，重点投入 Harness

中文
很多人做 Agent 把精力都放在调模型、写提示词。Harness 才是落地关键：规则管理、校验闭环、任务编排、评估机制、失败恢复、学习闭环，这些能力才能持续提升 Agent 稳定性。
英文
Many teams over-index on model tuning and prompt engineering. The harness is the production foundation: rule enforcement, validation loops, task orchestration, evaluation, failure recovery and learning feedback are what move the agent forward.

## 2. 架构原则：单 Agent 优先，多 Agent 后置

中文
误区：一上来拆分一大堆专用 Agent。每多一个 Agent，就增加上下文初始化、网络开销、状态同步点和故障面。
只有满足下面场景，拆分多 Agent 才有收益：

- 子任务需要完全不同的工具、权限
- 子任务可并行，收益能覆盖额外开销
- 需要隔离上下文，防止任务互相污染
- 需要独立视角做对抗评审
- 单 Agent 职责、上下文已经难以维护
其余场景，优先单 Agent + 清晰工具集 + Workflow 固化关键流程。

英文
Common pitfall: starting with many specialized agents. Each additional agent adds context initialization, network overhead, state synchronization and new failure modes.
Multi-agent decomposition makes sense only when:

- Subtasks require distinct tools and permissions
- Work can run in parallel to offset overhead
- Context isolation is needed to avoid cross-task contamination
- Independent judges are required for adversarial review
- A single agent becomes too large in scope or context
Otherwise, prefer one agent with well-defined tools and workflows for critical paths.

## 3. 状态外化：长任务不能依赖模型上下文保存进度

中文
长任务不能把执行状态全部托管在模型上下文窗口里。生产系统要分开持久化五类数据：

- Session：本次会话历史
- Task State：任务当前进度
- Memory：跨任务复用的长期稳定知识
- Artifact：产出物（计划、代码、文档、报告）
- Trace：完整执行记录
核心思路：模型上下文可以压缩、替换，但任务事实必须外部可靠持久保存。Anthropic Managed Agents 也是类似思路：持久会话、循环 Harness、沙箱执行三者解耦。

英文
Long-running tasks cannot rely solely on the model context window for progress. Production systems should persist five categories externally:

- Session: conversation history
- Task State: current task progress
- Memory: stable knowledge shared across tasks
- Artifact: outputs such as plans, code and reports
- Trace: full execution record
The core idea: model context may be compacted or swapped out, but task facts must live in reliable external storage. This aligns with Anthropic Managed Agents: decoupling persistent sessions, harness loops and sandbox execution.

## 4. 权限设计：权限绑定动作，而不是绑定 Agent 身份

中文
粗粒度做法：给某个 Agent 整体授予一类业务权限，风险很高。
权限应该基于工具、入参、资源范围、风险等级、当前用户身份动态判定。高风险操作使用短期凭证、最小权限原则，增加显式审批。就算模型被提示注入、规划跑偏，也无法越权破坏系统。

英文
A naive approach is granting broad permissions to an agent by role, which is risky.
Permissions should be evaluated dynamically based on action: tool, arguments, resource scope, risk level and end-user identity. High-risk actions use short-lived credentials, least-privilege controls and explicit approval gates. This prevents breaches even under prompt injection or agent drift.

## 5. 评估体系：不只看最终答案，要四层评估 + 正确失败率

中文
普通聊天机器人只抽查回答结果；Agent 评估必须覆盖完整链路，分为四层：

1. 组件评估：模型、工具、检索组件本身是否正常（工具选择准确率、检索召回等）
2. 轨迹评估：中间步骤是否合理安全高效（重复调用、无效步骤、越权尝试、恢复逻辑）
3. 结果评估：业务侧真实状态是否达成（数据库、文件、测试结果）
4. 系统评估：整体运行是否划算稳定（成功率、延迟、成本、人工接管率）

一个关键指标：**正确失败率**。信息不足主动询问、权限不足拒绝执行、工具故障及时转交人工，远比编造虚假成功结果更可靠。
生产 Agent 的目标不是永远成功，而是成功时真实有效，失败时失败可控、合理。

英文
Chatbots can be judged by sampled final answers. Agent evaluation needs full-stack assessment in four layers:

1. Component evaluation: health of individual models, tools and retrievers (tool selection accuracy, recall, etc.)
2. Trace evaluation: quality, safety and efficiency of intermediate steps (redundant calls, invalid attempts, recovery paths)
3. Outcome evaluation: whether the real-world business state is achieved (database state, files, test results)
4. System evaluation: overall operational viability (success rate, latency, cost, human escalation rate)

A critical metric is the **good failure rate**. It is far better for the agent to ask clarifying questions, deny unauthorized actions or escalate on tool failure than to hallucinate a false success.
Production agents are not required to succeed always. They must succeed truthfully and fail safely.

## 6. Trace 的价值：不止大屏监控，而是闭环改进载体

中文
线上 Trace 的目的不是做好看的监控面板，而是支撑三件事：

1. 快速定位故障所属层级
2. 复现失败任务，还原现场
3. 将失败样本纳入回归评测集
完成这三点，可观测性才真正接入 Harness 的持续改进闭环。

英文
Traces are not just for dashboards. They enable three essential workflows:

1. Fast root-cause attribution
2. Reproducible replay of failed tasks
3. Adding failure cases into regression evaluation suites
Only then does observability feed into the harness improvement loop.

---

# 面试背诵简短版（一句话版 + 英文短句，适合快速回忆）

1. Agent = Model + Harness. Model sets the ceiling; harness delivers production capability and continuous improvement.
Agent = 模型 + Harness。模型决定上限，Harness 负责落地和持续变强。
2. Avoid over-optimizing prompts and models. Invest in harness: rules, validation, orchestration, evaluation, recovery and learning loops.
不要只卷提示词和模型，重点投入 Harness：规则、校验、编排、评估、故障恢复、学习闭环。
3. Single-agent first, multi-agent later. Split only when parallelism, isolation, separate permissions or scope bloat justifies the overhead.
优先单 Agent，多 Agent 后置；只有并行收益、隔离需求、权限差异、职责过载时才拆分。
4. Externalize state: separate session, task state, memory, artifact and trace. Do not rely on context window to hold progress.
状态外化：区分会话、任务状态、长期记忆、产出物、执行轨迹，不能靠上下文存进度。
5. Bind permissions to actions, not agent identities. Use dynamic checks, least privilege and approval for risky operations.
权限绑定动作而非 Agent 身份，动态校验、最小权限、高风险审批。
6. Evaluate agents in four layers: component, trace, outcome and system. Track good failure rate.
四层评估：组件、轨迹、业务结果、系统指标；重点关注正确失败率。
7. Traces exist for attribution, replay and regression, not just visualization.
Trace 的核心价值：定位、复现、回归，而不只是可视化。




## 1. 为什么 Agent 能跑起来，上线生产还是不稳定？

**中文**
Agent 生产不稳定，根源往往不是 prompt 写得不好，而是长链路执行过程不可观测。生产环境下，需要对计划、上下文、工具调用、状态变更、成本、评估结果做完整观测；否则故障难以定位，也没法持续迭代优化。

**English**
The main reason agents work in demos but remain unstable in production is lack of visibility over long execution traces. Production-grade agents require full observability over plans, context, tool calls, state transitions, cost and evaluation results. Without this, failures are hard to debug and hard to improve systematically.

---

## 2. 什么是 Agent Harness 可观测性？

**中文**
Agent Harness 的可观测性，相当于给 Agent 加上 “过程感知”。它不只关注最终输出，而是把一次任务拆解成目标、计划、上下文、工具动作、状态、成本、评估等可观测单元，用来定位故障、复盘流程、管控成本，并沉淀失败案例持续优化。

**English**
Agent Harness observability gives the agent visibility into its own execution. Instead of only checking the final answer, it breaks a task into observable components: goal, plan, context, tool actions, state, cost and evaluation. This helps debug failures, review workflows, control costs and learn from bad cases.

---

## 3. Agent 可观测性 和 普通服务日志有什么区别？

**中文**
普通日志重点记录服务运行状态；Agent 可观测性重点记录意图与决策流程。Agent 经常出现 HTTP 全部正常，但任务逻辑已经跑偏的情况。所以我们需要结构化 Trace，串联起计划、动作、返回观察、状态变更、上下文来源和评估结果，而不只是简单记录输入输出。

**English**
Traditional logs track service health, while agent observability tracks intent and decision-making. It’s common for an agent to return all 200 status codes while drifting away from the original goal. That’s why we need structured traces linking plans, actions, observations, state diffs, context sources and evaluations — not just raw input and output logs.

---

## 4. 一条 Agent Trace 里面，需要记录哪些内容？

**中文**
Trace 分为任务级和步骤级两层。任务层记录原始目标、版本、整体状态、总成本和最终评估；步骤层记录每一步的计划、上下文来源、模型输出、工具调用、状态差异、单步成本和局部评估。兼顾全局链路和单点定位。

**English**
I design agent traces at two levels: task level and step level. The task level captures the original goal, version, overall status, total cost and final evaluation. The step level records the plan, context source, model response, tool call, state change, step cost and local evaluation. This lets us inspect both the full workflow and individual faulty steps.

---

## 5. 长链路任务里，怎么及时发现 Agent 跑偏？

**中文**
不能只靠最终结果判断是否跑偏。我们在 Trace 中持续跟踪动作和原始目标的匹配度、子任务进度、重复动作、目标改写、关键证据使用情况。工程上设置目标锚点和分步检查评估；一旦出现持续偏离、无效重复调用、超预算，就触发重规划、降级或者人工确认。

**English**
We should not wait for the final result to detect drift. The trace continuously tracks alignment between actions and the original goal, subtask progress, repeated steps, goal rewriting and evidence usage. We add goal anchors and checkpoint evaluations. If we see consistent misalignment, redundant tool calls or budget overruns, we trigger replanning, graceful degradation or human approval.

---

## 6. 工具调用报错，怎么区分是模型问题、参数问题，还是工具本身的问题？

**中文**
工具调用失败不能直接归为模型幻觉。整条链路拆成：工具选择、参数生成、权限校验、工具执行、结果理解五个环节，每一环都打结构化 Trace。选错工具就优化工具描述与路由；参数错就完善 Schema 和校验；权限问题增加审批边界；工具异常走熔断；结果解读错误就补充证据校验和输出评估。

**English**
Tool call failures should not automatically be labeled model hallucination. We split the workflow into five stages: tool selection, argument generation, permission validation, tool execution and result interpretation, each with structured tracing. Bad selection improves tool descriptions and routing; bad parameters improve schemas and validation; permission gaps get approval gates; tool outages use circuit breakers; misinterpretation gets evidence checks and output evaluation.

---

## 7. Agent 成本失控，重点监控哪些指标？

**中文**
成本监控不能只看总 token，要拆解到每一步。核心指标包括单步 token 消耗、上下文长度、重试次数、重复规划、无效步骤、模型路由和端到端延迟。管控策略做分层预算：阈值触发上下文压缩、切换小模型、终止低价值子任务、降级或者转交人工，而不是放任继续消耗。

**English**
Cost observability should go beyond total token count and break down to each step. Key metrics are per-step token usage, context length, retries, repeated planning, useless steps, model routing and end-to-end latency. We enforce tiered budgets. When thresholds are hit, we trigger context compression, switch to smaller models, cancel low-value subtasks, degrade outputs or escalate to humans instead of letting costs run wild.

---

## 8. 线上失败样本，如何沉淀到 Harness 形成长期改进闭环？

**中文**
线上故障先基于 Trace 做归因，定位到目标理解、上下文、工具、权限、状态、成本、评估其中某一层。再把失败任务转为评测样本，共性问题沉淀成 Harness 规则，异常信号转为监控指标。后续模型、Prompt、工具、Harness 变更时，用这批样本做回归测试，防止同类问题反复出现。

**English**
For production failures, we first root-cause them from traces: goal misunderstanding, context issues, tool problems, permission gaps, state bugs, cost or evaluation failures. Failed tasks become evaluation test cases, recurring issues become Harness rules, and warning signals become monitoring metrics. Every change to the model, prompt, tool or Harness runs regression against these cases to prevent regressions.

---

## 9. 如果让你设计一套生产级 Agent 可观测系统，你会怎么做？

**中文**
整套系统分为六层：Trace 采集、事件存储、指标计算、可视化告警、回放评测、改进闭环。Harness 在关键节点埋点，采集计划、上下文、工具、状态、成本、评估信息；失败任务支持回放，并入评测集；共性问题固化为规则、权限、预算、上下文策略。核心目标不只是搭建监控面板，而是让每一次故障都驱动系统持续稳定。

**English**
I would build the production agent observability system in six layers: trace collection, event storage, metric computation, visualization & alerting, replay & evaluation, and improvement loop. The Harness instruments key points to capture plans, context, tools, state, cost and evaluations. Failed tasks can be replayed and added to evaluation suites. Common issues are encoded into rules for permissions, budgets and context handling. The goal is not just a dashboard, but a system where every failure makes the agent more reliable.


Agent 生产不稳定的根源：**Agent 是有状态长链路决策流程，不是单次无状态 API 调用**。
普通监控 / 日志只看输入输出、服务是否正常；Agent 可观测性的核心目标是：**把隐性的意图、计划、状态变迁、决策过程显性化，做到可归因、可告警、可回放、可回归、持续闭环改进**。

两大主线：

1. **共性（所有 Agent 可观测问题共用）**
   - 单元分层：任务级（全局目标） + 步骤级（每一步 plan/action/observation）
   - 链路拆解：目标理解 → 计划 → 工具选择 & 参数 → 执行 → 状态更新 → 评估校验
   - 采集标准：统一记录目标、上下文、工具调用、状态 diff、成本、评估结果
   - 能力目标：归因定位、提前发现漂移、成本管控、失败沉淀、回归防复发
   - 闭环：Trace → 定位问题 → 沉淀评测 / 规则 → 变更回归验证
2. **差异（每道题的侧重点区分，用来精准对应面试官问题）**

---

## 9 题｜统一框架 + 侧重点区分（中文 + 英文一句话定位）

### 1. 为什么 Demo 能跑、生产不稳

✅ 共性打底：Agent 属于长链路有状态流程
✅ **差异点（独有的）**：Demo 路径简单；生产里过程不可见，故障无法定位、无法迭代。
英文定位：Demo has simple happy paths; production lacks visibility over long stateful execution traces.

### 2. 什么是 Agent Harness 可观测性

✅ 共性打底：把隐性决策过程显性化
✅ **差异点（独有的）**：Harness 是载体，给 Agent 整套观测能力，不只看最终结果，而是拆成多个可观测组件，服务调试、复盘、控成本、持续优化。
英文定位：Harness is the instrumentation layer that exposes intent and execution components for debugging, review, cost control and iteration.

### 3. Agent 可观测性 vs 普通日志

✅ 共性打底：都属于观测手段
✅ **差异点（独有的）**：普通日志看服务健康、API 状态；Agent 观测看**意图与决策**。服务 200 不代表任务正确，需要结构化 Trace 串联决策链路。
英文定位：Traditional logs track service health; agent observability tracks intent and decision flow. Success HTTP status does not equal correct task outcome.

### 4. Agent Trace 需要记录哪些内容

✅ 共性打底：两层结构（任务级 + 步骤级）
✅ **差异点（独有的）**：回答 “数据 schema”，明确两类层级分别存哪些字段，服务后续所有归因、回放。
英文定位：Defines the data schema: task-level metadata for overall progress, step-level records for granular root cause analysis.

### 5. 长链路如何提前发现 Agent 跑偏

✅ 共性打底：基于 Trace 持续校验
✅ **差异点（独有的）**：偏向**运行时检测 & 干预策略**：目标锚点、检查点评估，发现对齐度变差、重复动作、超预算后重规划 / 降级 / 人工介入。
英文定位：Runtime drift detection and intervention: goal alignment checks, checkpoint evaluation, replanning or human escalation when misalignment appears.

### 6. 工具调用失败：区分模型 / 参数 / 工具本身问题

✅ 共性打底：链路分段打 Trace 做归因
✅ **差异点（独有的）**：聚焦**工具调用子链路拆解**：工具选择 → 参数生成 → 权限校验 → 执行 → 结果解析，分段定位故障域，对应不同修复手段。
英文定位：Root cause segmentation for tool call pipeline: separate failures into selection, argument generation, permission, execution and interpretation.

### 7. Agent 成本失控该监控什么指标

✅ 共性打底：步骤级埋点、阈值管控
✅ **差异点（独有的）**：聚焦**成本维度**，拆分 token、重试、无效步骤、延迟；分层预算策略，触发压缩、小模型路由、任务终止。
英文定位：Cost-focused metrics and tiered budget enforcement to avoid runaway token consumption.

### 8. 线上失败样本怎么沉淀成长期改进

✅ 共性打底：Trace 归因 + 沉淀闭环
✅ **差异点（独有的）**：偏向**事后流程**：故障转为评测用例、共性问题转为 Harness 规则，变更时做回归测试，防止问题复现。
英文定位：Post-failure closed loop: convert failures into evaluation cases and guardrails for regression testing.

### 9. 设计一套生产 Agent 可观测系统

✅ 共性打底：全部上面能力整合
✅ **差异点（独有的）**：偏**整体架构设计**，六层架构（采集 - 存储 - 指标 - 告警 - 回放评测 - 改进闭环），把前面所有能力组装成完整系统。
英文定位：End-to-end architecture design that combines tracing, metrics, alerting, replay and continuous improvement loop.




### 中文面试版（流畅口述，逻辑分层）

我理解 Agent Skill 不等于长 Prompt。Prompt 偏向单次临时指令，而 Skill 是把一类高频任务里的固定流程、边界约束、工具用法、输出规范和异常兜底沉淀下来，形成可复用的任务能力。

高质量的 Skill 要包含这几块：首先明确适用场景与排除场景，防止被错误触发；然后定义输入规范、执行步骤、工具使用原则、输出格式和验收标准；最后配套失败处理逻辑和安全边界 —— 信息不全就主动确认、工具异常走降级、证据不足不编造结论，高风险操作不能依赖模型自觉。

同时要分清 Skill 和周边组件的边界：

- Prompt：单次任务指令
- Tool：底层原子执行能力
- MCP：工具通信协议
- Memory：跨任务长期经验
- Harness：全局运行治理
Skill 是夹在中间、面向任务的局部可复用能力。它指导 Agent 怎么做事，但不能替代工具注册中心的权限校验，也不能替代 Harness 的运行时管控。

生产环境里 Skill 还要做治理：不要一次性全部灌入上下文，要根据任务类型、元信息、匹配置信度，由 Harness 按需路由加载。Skill 数量多了容易产生上下文污染、规则冲突，因此需要设计优先级、作用域、版本管理和淘汰机制。

Skill 的好坏不能主观判断，要用指标评估：任务成功率、工具调用成功率、格式错误率、人工修正率、Token 开销、Skill 命中准确率、误召回率。必要的时候用 A/B 测试对比开启 Skill 前后的效果。

核心思路：Skill 的价值不只是写一段流程，而是把重复经验沉淀成能力，并且配套整套治理机制。

---

### English interview version

I don’t treat an Agent Skill as a longer prompt. A prompt is mostly a one-off instruction for a single task, while a Skill encapsulates recurring workflows, edge cases, tool conventions, output standards and failure handling into reusable capability for a category of tasks.

A well-designed Skill should first state its applicable and excluded scenarios to avoid false triggering. Next, it defines input requirements, execution steps, tool usage rules, output schema and quality criteria. Finally, it covers failure handling and safety guardrails: ask clarifying questions when information is missing, degrade gracefully on tool failures, avoid fabrication without evidence, and never rely on the model alone for high-risk actions.

It is important to draw clear boundaries between Skill and other building blocks:

- Prompt: ad-hoc instruction for one run
- Tool: atomic execution capability
- MCP: protocol for tool interoperability
- Memory: persistent knowledge across tasks
- Harness: global runtime governance
A Skill is a task-oriented, reusable local capability. It guides the agent, but it cannot replace permission checks in the tool registry or runtime enforcement from the Harness.

In production, Skills require governance. We should not load every Skill into context all at once. Instead, the Harness routes and loads Skills on demand based on task type, metadata and matching confidence. Too many Skills lead to context pollution and conflicting rules, so we need priority, scope control, versioning and retirement policies.

Skill effectiveness must be measured rather than guessed. Key metrics include task success rate, tool call success rate, format error rate, human correction rate, token cost, Skill hit accuracy and false positive rate. A/B testing is a good way to compare outcomes with and without the Skill enabled.

The underlying point: Skill is not just a procedure document. It turns repeated operational experience into capability, with proper governance built in.

---

### 记忆框架（共性 + 差异，方便串起来）

**总纲**
Skill ≠ Prompt。Prompt 单次；Skill 是一类任务的可复用流程沉淀。

**高质量 Skill 构成（差异点：内容规范）**
适用 / 不适用范围 → 输入 + 步骤 + 工具 + 输出标准 → 异常 + 安全边界

**组件边界（差异点：定位）**
Skill 是任务层能力，在 Prompt / Tool / MCP / Memory / Harness 之间，不能替代权限与运行时管控。

**生产治理（差异点：运维）**
按需加载、优先级、作用域、版本、淘汰，防止上下文污染和冲突。

**效果验证（差异点：评估）**
量化指标 + A/B，不靠主观感受。



### Cloude Code 的CLAUDE.md 治理

我不依赖临时提示词来约束 AI 编程工具。项目中长期有效的规则，像架构规范、测试命令、代码风格、不能修改的范围，统一沉淀到 `CLAUDE.md`。工具进入项目自动读取，省去反复说明，也降低 Auto‑Compact 压缩时丢失关键约束的风险。

同时我会控制它的体量，不堆成大文档，避免挤占上下文、稀释模型注意力：

- 根目录 `CLAUDE.md`：放全局通用规则
- 子目录：存放对应模块的特殊要求
- 一次性临时需求：用即时 prompt
- 个人习惯：放到用户记忆
- 团队共识：维护项目级 `CLAUDE.md`

核心思路不是塞更多信息给模型，而是保证它拿到稳定、可执行、优先级明确的规则，让 AI 编程流程更可控。

### 一句话总结（收尾加分）

本质是对项目规则做分层治理，把稳定约束和临时指令分开，兼顾上下文成本和执行稳定性。

### 配套追问预判

面试官：`CLAUDE.md` 写得太大怎么办？
答：拆分 + 按需加载。全局只保留最核心的底线规则，模块细节就近放子目录；真正庞大的参考文档不要全塞进去，改用检索，避免无谓占用 token。

I don’t rely on ad-hoc prompts to constrain AI coding tools. Long-lived project rules — such as architecture guidelines, test commands, coding style, and off-limits files — are documented in `CLAUDE.md`. Claude Code reads these rules automatically when entering the project. This saves repeated explanations and reduces the risk of losing critical constraints during Auto-Compact.

I also keep it from becoming a bloated file that dilutes the model’s attention:

- Root-level `CLAUDE.md` for global ground rules
- Subdirectory versions for module-specific requirements
- One-off requests handled with inline prompts
- Personal preferences stored in user memory
- Team-wide agreements maintained in the project-level `CLAUDE.md`

The goal is not to feed the model more context, but to give it stable, actionable, well-prioritized rules so the AI coding workflow stays predictable.

**Closing one-liner:**
Essentially, it’s tiered governance of project rules: separating stable constraints from temporary instructions, balancing token cost and execution reliability.

#### Follow-up answer (if asked: what if CLAUDE.md gets too large?)

Split it and load on demand. Keep only the most critical baseline rules at the root. Put module details close to their modules. For large reference materials, use retrieval instead of dumping everything into context.



### 中文面试口述版（产品 / Agent 架构视角）

如果做 Agent 产品，就不只是用好 CLAUDE.md，而是一套分层架构设计：

1. **Prompt 按稳定性分层**：长期不变的基线规则、会话级上下文、临时单次指令分开存放，避免稳定规则被压缩丢掉。
2. **固定工具定义顺序**：保证模型每次看到工具 schema 的结构一致，减少模型理解波动。
3. **尽量保持会话内工具集合稳定**：不要频繁增删工具，降低模型工具调用出错概率。
4. **动态运行状态走消息追加**：执行过程里变化的状态增量追加，不反复重传全部历史。
5. **多模型能力用 Subagent 隔离**：不同模型、不同职责拆成子 Agent，互不干扰，也方便降级。
6. **工具详情延迟加载**：只在要调用这个工具的时候再传入完整参数说明，减少常驻 token 开销。
7. **Compact 采用父会话 + 缓存友好分叉**：压缩时保留父会话基线，分叉出新会话，既控制窗口，又保留可回溯历史、提升缓存复用。
8. **把缓存命中率放进监控指标**：上下文缓存不是锦上添花的优化，是核心链路指标，用来评估整个上下文治理体系好不好。

它不是零散优化点，而是面向稳定、成本、可观测的 Agent 架构清单。

---

### English version（面试口语版）

When building an Agent product, this goes far beyond usage tips — it’s an architecture checklist:

- Tier prompt structures by stability.
- Keep the order of tool definitions deterministic.
- Stabilize the tool set within a session as much as possible.
- Append dynamic runtime state incrementally in messages.
- Isolate different models and responsibilities with subagents.
- Lazy-load full tool details only when needed.
- Run compact via cache-friendly forking from a parent session.
- Track cache hit rate as a first-class monitoring metric.

These are not random tweaks. They form the core architecture to make the Agent reliable, cost-controlled and observable.


一个可靠的 Agent 闭环（loop），至少要包含四块：

1. **清晰、可量化的目标**。不能是模糊描述，比如不说 “优化性能”，而是明确：把接口 P95 延迟从 800ms 降到 300ms 以内，且保持返回结构不变。
2. **配套可执行工具**。Agent 不能只做思考推理，要具备读源码、跑测试、查看日志、查阅文档、执行脚本的能力。
3. **自动验证反馈链路**。测试、lint、构建、接口结果、日志差异等输出，都要回流到上下文，供 Agent 判断改动效果。
4. **明确的停止规则**。定义好成功标准、失败判定，以及哪些场景必须暂停、向人求助。

少了任意一环，这个循环就容易变成 AI 自说自话、自行判断对错，很容易跑偏或者无限循环。

---

### English spoken version

A solid Agent loop requires at least four components:
First, a concrete, measurable goal. Instead of vague requests like “improve performance”, define it clearly: reduce the API P95 latency from 800ms to under 300ms without changing the response schema.

Second, actionable tools. The Agent should not only reason. It needs access to read code, run tests, inspect logs, look up docs and execute scripts.

Third, a verification feedback loop. Test outputs, lint results, build status, API responses and log diffs must flow back into the context.

Fourth, termination conditions. Define what counts as success, what counts as failure, and when it must pause and ask for human input.

If any piece is missing, the loop degenerates into the Agent guessing whether it is correct on its own.


Prompt 工程和 Loop 工程是两回事。
Prompt 工程侧重怎么写指令：角色、背景、格式、示例、约束，用来控制模型输出长什么样，是第一层基础。
而 Loop 工程面向可靠完成任务，属于工程设计：任务拆解、上下文管理、工具调用链路、失败反馈、长期规则沉淀、自动化验收、权限管控、成本控制，不再只是文案技巧。

举个修支付回调 bug 的例子：只写 prompt 只会模糊要求 “修好 bug，保证代码质量”；做 Loop 设计会定义查找路径、禁止修改范围、先出方案、自动跑单测、日志回流、高风险点主动暂停。
一句话区分：**Prompt 工程管模型怎么回答；Loop 工程管任务怎么可靠跑完。**

Claude Code 天然适配这套 Loop 思路，它不只是终端里的大模型聊天，而是封装了一套闭环流程：读取 `CLAUDE.md` 项目规则 → 搜索定位代码 → 读文件 → 生成变更计划 → 修改代码 → 执行命令拿到结果 → 根据报错重试修复 → 通过验证后收尾。
判断交付质量不靠模型自圆其说，而是靠客观信号：单测、构建结果、回归检查、日志、边界用例。

顺着这个趋势，开发者的工作重心也在转移：过去写业务代码，现在写提示词，未来更多是定义任务目标、验收标准、项目规则、工具契约、权限边界、异常恢复策略、评估指标，搭建 Loop 的骨架。

普通开发者上手不用一步到位，从几件小事起步：

1. 写任务的时候带上验收标准，不只提目标；
2. 要求 Agent 先定位分析，不要直接修改；
3. 明确边界与禁止改动范围；
4. 重复强调的稳定规则沉淀到 `CLAUDE.md`；
5. 补充测试、lint 这类自动反馈信号，让闭环能自动校验。

Agent 能力越强，越需要工程师定义清楚：**什么才叫做对。**

---

### English interview spoken version

Prompt engineering and loop engineering are not the same.

Prompt engineering focuses on crafting instructions: persona, background, output format, examples and constraints. It controls how the model responds, and it’s only the foundation.

Loop engineering is about reliably delivering the task — it’s real engineering work. It covers task decomposition, context routing, tool invocation, failure feedback, persistent rules, automated validation, permission control and cost management, far beyond copywriting.

Take fixing a payment callback bug as an example. A pure prompt approach would vaguely ask: “Fix this bug and keep good code quality.” A loop-oriented design defines the search path, restricted files, a planning phase, unit test runs, log feedback and hard stops for high-risk changes.

To put it simply:
**Prompt engineering governs how the model answers. Loop engineering governs how the task gets completed reliably.**

Claude Code fits this loop model well. It is not just a model chat inside a terminal. It implements a native workflow: load project rules from `CLAUDE.md`, search for relevant code, read files, create a change plan, edit code, run commands, iterate on errors from logs, and stop once validation passes.
We judge deliverables by objective signals: unit tests, build status, regression checks, logs and edge-case coverage, not the model’s own explanation.

This shifts what developers build. We used to write application code; then we started writing prompts. Going forward, we will spend more time defining task goals, acceptance criteria, project rules, tool contracts, permission boundaries, recovery logic and evaluation metrics — the skeleton of the loop.

You don’t need a complex setup to start. Start small:

1. Include acceptance criteria with every task, not just the goal.
2. Ask the agent to investigate first before making changes.
3. Enforce clear boundaries and off-limits areas.
4. Move recurring rules into `CLAUDE.md` instead of repeating them in chat.
5. Add feedback signals like tests and lint checks so the loop can validate itself.

The more capable agents become, the more critical engineers are to define what “done correctly” means.


记住这条工程成熟度演进线：
`CLAUDE.md → Hooks → Skills → Subagents`
这不是功能发布顺序，而是能力升级路线：每一层，都是弥补上一层解决不了的短板。

- **CLAUDE.md**：常驻、随时可见的项目说明书。全局规则放根目录，模块规则下沉到子目录。优势是不用反复交代项目约定。但有两个局限：只是自然语言提醒，模型未必一定遵守；全部文档常驻上下文，token 成本高、注意力容易被稀释。
- **Hooks**：事件驱动的强制拦截点，嵌入 Agent 生命周期，比如 `PreToolUse`、`PostToolUse`、失败回调、结束校验。不是 “提醒模型记得做”，而是到时间点自动执行、校验、拦截、回填结果。Hook 是闸门，保证动作一定会发生。
- **Skills**：按意图触发的专项流程手册。用来沉淀一类任务的标准做法，按需加载。和 Hook 的区别：Hook 靠事件触发、强制执行；Skill 靠任务意图匹配，交给模型按场景灵活推理完成。
- **Subagents**：独立隔离的上下文环境，自带独立的系统提示、工具集、权限、模型和 Skills。Skill 是加载到当前会话里复用的方法；Subagent 是新开一条独立链路去探索，只把最终摘要传回主会话。解决单上下文膨胀、约束被压缩、自校验偏误的问题。

一句话区分：
反复生效的基础约定写 `CLAUDE.md`；必须卡点执行的检查做成 Hook；一类高频流程封装成 Skill；需要独立探索、隔离职责的复杂任务交给 Subagent。

拿支付模块举例：
`CLAUDE.md` 定义金额规范、禁止改动范围；修改文件后用 Hook 自动跑检查、拦截高危操作；Skill 封装支付风险评审流程；安全、测试、性能评审交给独立 Subagent，主 Agent 汇总结论。

---

### English interview spoken version

We can follow this maturity progression:
`CLAUDE.md → Hooks → Skills → Subagents`
This is not the release timeline of features. It is an engineering maturity path — each stage addresses limitations that the previous layer cannot solve.

- **CLAUDE.md** acts as an always-on project reference. Global rules live at the root, while module-specific rules sit in subfolders. The downside: it is just natural-language guidance; the model may not follow it reliably. Also, everything kept in the persistent context adds token overhead and dilutes focus.
- **Hooks** are event-triggered gates embedded in the Agent lifecycle, such as `PreToolUse`, `PostToolUse`, failure handlers and termination checks. Instead of asking the model to remember, they enforce actions automatically at the right moment.
- **Skills** are reusable procedural playbooks triggered by task intent. A Hook guarantees an action runs; a Skill provides a standard workflow the model can adapt according to context.
- **Subagents** run inside isolated contexts with their own system prompts, tools, permissions and skills. A Skill loads logic into the current session; a Subagent executes separately and returns only a summary. This prevents bloating the main context and avoids biased self-review.

To sum up:
Put persistent project conventions in `CLAUDE.md`; enforce mandatory checks with Hooks; package recurring workflows as Skills; delegate exploratory, independent work to Subagents.

For a payment module example:
`CLAUDE.md` defines currency rules and restricted paths. Hooks run checks after edits and block risky operations. A Skill encapsulates payment risk review. Separate Subagents handle security, testing and performance checks, while the main Agent aggregates findings.


Claude Skill 的官方也提到，它的最佳实践还在持续演进，但方向已经很清晰：
Skill 不只是一个 markdown 提示词文件，而是一个文件夹包，里面包含流程描述、配套脚本、资源、记忆，并且支持按需加载。

几个核心原则：

1. **单一职责：一个 Skill 只负责一类任务**，不要做成大杂烩，避免意图匹配混乱。
2. **最有价值的资产是踩过的坑**：异常场景、边界条件、常见失败、降级策略，这些比正常 happy‑path 流程更值钱，是稳定的关键。
3. **迭代策略：先小再长大**。先把最小可用流程跑通，验证召回和执行稳定之后，再慢慢补充细节、增加分支，不要一开始就写得又大又重。

对比一下：`CLAUDE.md` 是项目常驻基线；Hook 是生命周期强制卡点；Skill 是按需加载、聚焦单一任务、自带配套资源的能力包。

---

### English spoken version

Officially, Claude notes that best practices for Skills are still evolving, but the direction is clear.
A Skill is not just a single markdown file. It is a folder bundle: with scripts, supporting resources, memory, and on‑demand loading.

Good design rules:

- It should own **one single type of task only**.
- Its most valuable content is the failure cases and pitfalls, not just the happy‑path steps.
- Grow incrementally: start small, prove it works reliably, then extend it gradually.

To put it in context: `CLAUDE.md` is the always‑on project baseline. Hooks enforce gates along the lifecycle. A Skill is an on‑demand, task‑focused capability bundle with its own supporting assets.




## 两个可靠性问题，一条逻辑线

**模型机制（注意力分配 / 概率采样）→ 现象 → 类型 → 分层解法 → 工程兜底**

**核心判断（务必记牢）**：上下文漂移和工具调用幻觉都是概率生成模型的固有特性，它们并非 bug。工程上无法 “消除”，只能靠约束和兜底。

表格

|  | 上下文漂移 | 工具调用幻觉 |
| --- | --- | --- |
| 出问题的维度 | 时间轴：跨步累积 | 动作轴：单步选择 |
| 机制根因 | 注意力近因效应 + 中间结果抢焦点 | 概率采样预测工具名 + 结构约束不足 |
| 一句话本质 | 原目标在注意力分配中逐渐失焦 | 概率生成遇到结构性约束不足 |
| 主解 | 检查点 + 压缩 + Re-Planning（控注意力） | 描述结构化 + Schema + 必要性判断（控约束） |

---

## 一、上下文漂移

**现象**：让它分析销售下滑原因，结果它先修格式、又查文档、再跑去做竞品分析，10 步走完原任务一字未动。它并非变傻，只是每一步都在选 “当前上下文下最合理的下一步”，而 “最合理” 不等于 “最符合原始目标”。

**根因（两句）**

1. **近因效应**：Self-Attention 权重不均匀，越近的 Token 权重越高。原始指令在最前面，中间隔着大量中间结果，到后面几步它的注意力占比已被稀释。它并未忘记目标，只是目标在注意力里占比越来越低。
2. **中间结果抢焦点**：每一步输出都追加进上下文，日志、查到的文档内容本身就是新刺激。上下文越长干扰越多，原始目标越被淹没。
3. 这和 Lost in the Middle 同源：原目标恰好被推到 “中间或开头” 的低关注区。

**三种模式（记忆锚：换了目标、换了主次、换了写法）**

- **目标漂移**：从任务 A 滑到任务 B，原目标被新刺激完全替代。
- **优先级漂移**：任务没变但主次倒置，支线（修格式）吃掉大半步骤，主线（找原因）没推进。
- **风格漂移**：目标和优先级都对，输出形式变了（开头 JSON，后来大段自然语言）。最隐蔽，不影响完成度但影响下游消费。

**三个检测信号**

- 连续两步动作与原始目标无直接关联
- 步骤重复率高（反复修格式 = 卡在子任务里）
- 跑了 N 步，目标完成度仍为 0%

**工程做法**：每执行 K 步，把当前状态 + 原始目标丢给模型判断 “是否还在朝目标前进”。成本很低，但能抓住绝大多数漂移。

**三层解法（从简到难，每层都有代价）**

表格

| 层 | 做法 | 适用 | 代价 |
| --- | --- | --- | --- |
| 1 | 任务分解 + 子目标检查点 | 大部分场景，最简单也最有效 | 需提前设计分解策略，简单任务上属额外开销 |
| 2 | 上下文压缩，只留关键信息 | 超长任务 | 压缩丢细节，摘要可能不够精确 |
| 3 | 每 N 步定期 Re-Planning 航向校正 | 长任务 | 多一次 LLM 调用（延迟 + 成本），但远低于跑偏重来的成本 |

---

## 二、工具调用幻觉

**先记住一句关键事实**：模型选工具时，实际上是在按概率预测 “下一个最可能的工具名”，并非在列表里查表匹配。约束不足时猜错，就表现为幻觉。

**三种类型 + 对症解法**

表格

| 类型 | 表现 | 根因 | 解法 |
| --- | --- | --- | --- |
| Type 1 调不存在的工具 | 工具列表里只有 `search_database`，它调 `search_api` | 工具描述与任务描述之间有语义缝隙，模型 “编” 了个合理名字 | 描述结构化：写清边界（“仅支持 SQL，不支持 API 调用”）+ few-shot 示例 + 调用前白名单校验 |
| Type 2 参数类型 / 格式错 | 要 `YYYY-MM-DD`，传 `"上周五"`；要 integer，传 `"十个"` | Schema 未声明类型与格式约束，模型按自然语言习惯填 | 每个参数配 JSON Schema（类型、枚举、格式、必填）+ 结构化输出（`tool_choice` / `response_format`）+ 调用前校验不通过就重试 |
| Type 3 无意义调用 | 用户说 “你好”，它调 `search_web` 搜问候语 | 训练信号让模型过度倾向用工具 | 显式提供 “无需调用工具” 选项 + 调用前必要性判断（闲聊 / 确认 / 总结直接答）+ 单轮调用次数阈值触发人工确认 |

**通用三段式防线（不解决根因，但拦住后果）**

- **调用前**：工具名是否在注册列表、参数是否符合 Schema、是否具备调用必要性
- **调用中**：超时与异常捕获，**不要把原始错误裸抛给模型**（易触发下一轮幻觉），转成结构化错误信息
- **调用后**：结果格式校验，异常结果重试 2–3 次，超过则降级处理

**记忆句**：根因靠工具描述和参数约束解决，兜底靠全流程校验保障。

---

## 面试答题（中文口述精简版）

我认为 Agent 最核心的可靠性问题是上下文漂移和工具调用幻觉。

**上下文漂移的根因在注意力机制**：上下文越长，原始目标在注意力分配中的占比越低，被近因效应和中间结果的干扰带偏。我的解法分层处理：短任务用任务分解加子目标检查点，长任务加定期 Re-Planning 做航向校正，超长任务用上下文压缩控制干扰信息量。同时每 K 步做一次 “是否还在朝目标前进” 的轻量判断，作为漂移检测信号。

**工具调用幻觉的根因在概率生成**：模型选工具是预测下一个最可能的工具名，不是查表，约束不足就会猜错。我按类型对症：调错工具靠工具描述结构化和白名单，参数错误靠 JSON Schema 和结构化输出，无意义调用靠必要性判断和 “不调工具” 选项。再叠加调用前、中、后三段式校验做兜底。

这两个问题的共同点是：**都是概率生成模型的固有特性，不是 bug，必须在工程层面做约束和兜底**—— 不指望消除，只求可控、可检测、可回滚。

---

## English (spoken interview version)

I see two core reliability problems in agents: context drift and tool-calling hallucination.

Context drift is rooted in attention. As the context grows, the original goal occupies a smaller share of the attention distribution — recency bias favors recent tokens, and every intermediate result appended to the context becomes a new competing stimulus. It's the same family of problem as lost-in-the-middle: the original instruction ends up in the low-attention zone. It shows up in three modes: goal drift, where the agent slides from task A to task B; priority drift, where the main line and side branches invert; and style drift, which is the most insidious because output format changes without breaking task completion. I detect it with three cheap signals — action-to-goal relevance over consecutive steps, step repetition rate, and goal completion percentage — plus a periodic check that asks the model whether it's still moving toward the original objective. Then I fix it in layers: task decomposition with sub-goal checkpoints for short tasks, periodic re-planning as course correction for long tasks, and context compression for very long ones, each with its own cost.

Tool-calling hallucination is rooted in probabilistic generation. The model isn't looking up the best tool in a table — it's predicting the next most likely tool name, so weak constraints turn into guesses. Three types, three fixes. Calling a nonexistent tool comes from a semantic gap between tool and task descriptions, fixed by structured descriptions with explicit boundaries, few-shot examples and a whitelist check. Wrong argument types come from unstated schema constraints, fixed with JSON schema per parameter plus structured output and pre-call validation. Pointless calls come from an over-eager tool-using bias, fixed by offering an explicit "no tool needed" option, an intent-necessity check, and a per-turn call threshold that triggers human confirmation. On top of that I run a three-stage guardrail: validate before the call, catch timeouts and return structured errors rather than raw exceptions mid-call — raw errors tend to trigger another hallucination round — and validate the response format afterward with 2–3 retries before degrading.

The common thread: both are inherent properties of probabilistic models, not bugs. You don't eliminate them; you constrain the root cause and catch the consequences.

---

## 记忆框架：共性 + 差异

**共性（任何 Agent 可靠性题都这么开场）**

1. 先讲机制根因（注意力 / 概率采样），再讲现象，不要一上来报解法清单
2. 答题结构固定：根因 → 类型 → 分层解法 → 兜底 → 代价取舍
3. 结尾必须点出 “固有特性，不是 bug，只能约束和兜底”

**差异（用来区分题目方向）**

- 漂移题 → 时间维度，控注意力占比（检查点、压缩、重规划）
- 工具幻觉题 → 动作维度，控结构约束（描述、Schema、必要性）
- 若追问 “哪个更危险” → 工具幻觉更危险，因为可能产生真实副作用（发错邮件、改错数据）；漂移只浪费时间。

**收尾金句**
面试官问可靠性，不是要你证明 Agent 不出错，而是看你**知不知道它会怎么错、为什么错、错了怎么兜住**。


