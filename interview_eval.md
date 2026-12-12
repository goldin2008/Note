## 记住这串数字，整道题展开

**5 类幻觉 → 4 层防线 → 3 道兜底 → 4 步长期治理**

一句话开场（面试第一句就说这个）：

> 
> Agent 幻觉不只有知识幻觉。它是模型在**事实、工具、参数、证据、行动**五处的失控生成，所以要分层约束，而不是只写 Prompt。

---

## 一、五类幻觉（先分类，才谈解法）

表格

| 类型 | 一句话定义 | 危险度 |
| --- | --- | --- |
| **知识幻觉** | 训练经验硬套到当前业务（文档没写，它说 “支持 K8s 部署”） | 中 |
| **工具幻觉** | 调用不存在的工具，或高估工具能力 | 高 |
| **参数幻觉** | 工具对、参数瞎填（要 `YYYY-MM-DD`，传 “上周五”） | 高 |
| **证据幻觉** | 没检索到却说 “根据文档可知”，披着有来源的外衣 | 隐蔽 |
| **行动幻觉** | 该确认不确认、该审批不审批、只读变写操作 | **最高，属系统事故** |

**记忆锚**：知识 = 说错，工具 / 参数 = 做错，证据 = 假证据，行动 = 出事故。

---

## 二、四层防线：每层解决不同问题

表格

| 层 | 解决什么 | 关键做法 | 管不住什么 |
| --- | --- | --- | --- |
| **Prompt 约束** | 让模型**知道**边界 | 不知道就拒答、只基于工具结果和检索文档回答、写操作先确认 | 工具是否存在、参数是否合规、动作是否真被拦、输出是否与证据一致 |
| **工具约束** | 让模型**不能**乱行动 | 按任务只暴露必要工具（白名单）；描述写清能力边界；参数 JSON Schema 校验；Observation 必须来自真实工具返回；写操作二次确认 / 审批 / 幂等回滚 | 它不阻止 “选错工具”，只降低概率 |
| **证据约束** | 让回答**有据可依** | 先检索后回答；强制标注来源；检索不到就拒答；Rerank 降噪只给最相关证据；生成后与证据做一致性校验 | RAG 只提供证据，不保证忠实 |
| **输出校验** | 生成后**验收** | 结构化 JSON 输出校验字段 / 枚举 / 置信度；业务规则用确定性代码兜底；敏感内容额外校验；高风险加 Reviewer | 确定性规则不该交给模型判断 |

**最关键的一句（必背）**：

> 
> Prompt 只负责**声明规则**，工程层负责**强制执行**。只说 “我在 Prompt 里要求模型不要幻觉”，一听就没做过生产。

另一个关键点：**确定性规则，别让概率模型拍脑袋**—— 订单是否存在、是否超期、金额是否异常，由业务代码判，不由模型判。

Reviewer 那层要补一句克制：每加一层模型调用都吃成本和延迟，FAQ 不必上，高风险动作才值得。

---

## 三、约束后还幻觉：三道兜底（面试最爱追问这里）

**先说态度**：没有 100% 不幻觉的 Agent，我不会承诺它不幻觉，而是让它**可控、可拦截、可回滚、可复盘**。

1. **拦截**：无证据来源、置信度低、输出校验失败、参数不合法、高风险动作未确认、结果与证据冲突 → 一律不放行给用户。拦截不是失败，是保护。
2. **降级**：换强模型重生成 / 只返回检索到的原始证据让用户自己看 / 让用户补充信息 / 转人工 / 写操作直接停。
3. **回滚或审批**：写了才出事的场景（发邮件、退款、删数据）不能靠 “重新回答” 解决，必须提前设计审批流、幂等、回滚、操作日志、权限隔离。
4. **保 trace**：原始输入、系统 Prompt、检索文档、工具参数、工具真实返回、模型输出、校验失败原因、trace_id。

> 
> 没有 trace 就没有复盘，没有复盘幻觉就会反复发生。

---

## 四、长期治理四步（从止血到降率）

1. **归因**：Prompt 边界没写清 / 工具描述模糊 / Schema 太松 / RAG 没召回 / Rerank 排错 / 输出校验漏拦。
2. **样本入 eval**：事故样本必须进评测集，之后每次改 Prompt、工具、RAG 都跑回归 —— 否则修好这个 case，坏掉另一个。
3. **建监控**：无证据回答率、检索为空仍回答率、工具调用失败率、参数校验失败率、输出校验失败率、人工接管率、用户纠错率。
4. **分级安全**：闲聊轻、业务咨询要证据、写操作要审批、医疗 / 金融 / 法律只给建议不替用户决策。安全等级跟风险匹配 —— 别简单任务上重防线，别高风险任务裸奔。

---

## 参考回答（中文口述精简版）

我不会只靠 Prompt 约束幻觉。Agent 的幻觉至少有五类：知识幻觉、工具幻觉、参数幻觉、证据幻觉、行动幻觉，所以要分层处理。

**Prompt 层**明确不知道就拒答、只能基于证据回答、高风险动作必须确认。但它只是边界提醒，不是强制机制。

**工具层**按任务只暴露必要工具，工具描述写清能力边界，参数必须有 Schema 校验，Observation 必须来自真实工具返回，写操作加权限控制、二次确认和审批。

**证据层**涉及业务事实先检索再回答，回答带来源，检索不到就拒答，生成后做答案与证据的一致性校验。

**输出层**结构化输出校验字段、枚举、置信度，业务规则用确定性代码兜底，高风险场景加 Reviewer 或人工审核。

如果约束后仍然幻觉，线上不能直接放行：先拦截，再按场景降级 —— 换强模型、只返回原始证据、让用户补充、转人工，写操作直接停止或走审批。同时保留完整 trace，事后把事故样本加入 eval，反推是 Prompt、Schema、召回还是校验的问题，并持续监控无证据回答率、工具失败率、人工接管率。

**重点在于说明我知道它一定会幻觉，所以有分层约束、线上兜底和事后治理；我并不只是承诺它不会幻觉。**

---

## English (spoken interview version)

I wouldn't rely on prompts alone to constrain hallucination. Agent hallucination spans five types — knowledge, tool, argument, evidence and action — and each needs a different defense.

Layer one, prompt constraints: tell the model to answer only from evidence, to say it can't confirm when nothing supports an answer, and to confirm before any write operation. But a prompt is a stated rule, not an enforcement mechanism.

Layer two, tool constraints: expose only the tools the current task needs, write tool descriptions that state their boundaries explicitly, enforce JSON schema on every argument, and require that observations come from real tool output rather than model narration. Write operations get permission checks, second confirmation and approval.

Layer three, evidence constraints: retrieve before answering for anything factual, require citations, refuse when retrieval returns nothing relevant, rerank to strip noise, and verify the answer against the evidence afterward.

Layer four, output validation: structured output with field, enum and confidence checks, deterministic business rules enforced in code rather than left to the model, and for sensitive domains an extra reviewer or human sign-off. Deterministic checks like order existence or refund eligibility should never be delegated to a probabilistic model.

If hallucination still gets through, the system must not pass it to the user. First intercept — no evidence, low confidence, failed validation, illegal arguments, unconfirmed high-risk actions. Then degrade per scenario: regenerate with a stronger model, return only the raw retrieved evidence, ask the user for more information, escalate to a human, or halt the write entirely. For destructive actions, design approval, idempotency and rollback upfront, because "just re-answer" doesn't undo an email or a refund. Always keep a full trace — original input, system prompt, retrieved documents, tool arguments, actual tool responses, final output, validation failure reason, trace id. No trace means no postmortem, and no postmortem means the same failure recurs.

For long-term governance: attribute every incident to a specific layer, add failure cases to the evaluation set so prompt, tool, RAG and validation changes get regression-tested, monitor metrics like unsupported-answer rate, answering-on-empty-retrieval rate, tool failure rate, validation failure rate and human takeover rate, and set safety levels by risk — light for chit-chat, evidence-bound for business Q&A, approval-gated for writes, advisory-only for medical, legal and financial.

The point isn't that the agent never hallucinates. It's that I assume it will, and I've built constraints, runtime containment and postmortem-driven improvement around that assumption.

---

## 记忆框架：共性 + 差异

**共性**：所有 Agent 可靠性题都同一个骨架 —— 根因分类 → 分层约束 → 线上兜底 → 事后治理。答题永远先给结构，再填细节。

**差异**：

- 上下文漂移 → 时间轴，控注意力
- 工具调用幻觉 → 动作轴，控约束
- 本篇（综合题）→ 全景视角，五类幻觉 + 四层 + 三兜底 + 四治理；它是前两题的 “总结大盘”

**收尾金句**
面试官问幻觉，真正想听的是：**你知道它一定会错，也知道错了怎么兜住、怎么复盘、怎么不再犯。**

