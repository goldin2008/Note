RAG 出问题，先问一句：**是检索没搜到，还是搜到了但没用对？**

- 没搜到 → 召回、排序问题（解析、chunk、混合检索、Rerank）
- 搜到了没用对 → 忠实度问题（幻觉）

这两类问题的优化手段完全不重叠；方向答错，就白花钱。

---

## 1. 幻觉：四层防线（按执行顺序记）

两种类型：**内在幻觉** = 和证据矛盾（证据写 91%，答成 95%）；**外在幻觉** = 证据里没有的内容，模型自己补充。

表格

| 层 | 手段 | 作用 |
| --- | --- | --- |
| 事前 | Prompt 约束「只基于检索结果回答」+ temperature 0.1–0.3 | 从源头降低编造倾向 |
| 事中 | 强制引用标注，每条结论挂对应 chunk | 让幻觉可见、可核查 |
| 事后 | 输出自校验：逐句回查证据，无据标「未验证」；生成与检索结果做相似度对齐 | 拦住无据内容 |
| 兜底 | Top-1 相似度低于阈值，直接答「未找到相关信息」 | 宁可拒答，不给假答案 |

面试要点：别说 "我用了 Prompt 约束"，要说**组合了几层、量化效果多少**。例如："Prompt 约束 + 自校验 + 低温度三层叠加，幻觉率从 30% 降到 12%。"

**English（spoken）**
Hallucination in RAG comes in two types: intrinsic — the answer contradicts the retrieved evidence; extrinsic — the model adds facts that were never in the evidence.
I handle it in four layers, in execution order. Before generation: constrain the prompt to answer only from retrieved context and lower the temperature to 0.1–0.3. During generation: force citation of the source chunk for every claim. After generation: run a self-check pass that verifies each sentence against the evidence and tags unsupported claims as "unverified", plus an alignment score between answer and retrieved chunks. As a fallback: if the top-1 similarity is below threshold, return "no relevant information found" instead of letting the model improvise.
In interviews, don't just say "I used prompt constraints" — say how many layers you combined and the measured effect, e.g. three layers took the hallucination rate from 30% down to 12%.

---

## 2. 检索效果不好：先定位链路，再上手段

链路自检，五段各一句话：

- **解析**：PDF 表格、扫描件 OCR、多格式适配做到位了吗？
- **Chunk**：chunk_size 是否按文档类型调过？overlap 有没有保住跨段语义？
- **检索**：纯向量还是混合（BM25 + 向量 + RRF）？
- **排序**：Top-20 粗排 → Cross-Encoder Rerank → Top-5 精排
- **生成**：Prompt 约束与幻觉兜底

四个进阶手段：

1. **Query 改写**：模糊短问 → 改写成检索友好的具体 query
2. **多路召回**：原问、改写问、关键词、子问题各检一遍，合并去重
3. **Parent-Child**：小 chunk 建索引做精确定位，命中后回溯父 chunk 补完整上下文
4. **邻域扩展**：命中 chunk 后带上前后邻居

量化锚点：加 Rerank 后 Top-5 召回 71% → 89%；专业术语场景混合检索比纯向量高约 25%。

**English（spoken）**
When retrieval quality is poor, I debug the pipeline segment by segment rather than guessing. Parse: are PDF tables and scanned images handled properly? Chunking: is chunk size tuned per document type, and does overlap preserve cross-section meaning? Retrieval: pure vector or hybrid with BM25 plus RRF? Ranking: top-20 coarse retrieval into a cross-encoder rerank, then top-5? Generation: constrained prompt with a hallucination fallback.
Four advanced moves: query rewriting for vague questions; multi-route retrieval merging original, rewritten, keyword and sub-question results; parent-child retrieval where small chunks index for precision but return the parent chunk for context; and neighbor expansion to pull in adjacent chunks.
Anchor your answer with numbers: reranking took top-5 recall from 71% to 89%; hybrid retrieval beat pure vector by about 25% on domain terminology.

---

## 3. Agentic RAG：把检索从 "固定流程" 变成 "决策循环"

普通 RAG：问 → 检一次 → 答，检错了也照答。Agentic RAG：由 LLM 自己决定查哪个源、判断结果够不够、不够就换角度重检、复杂问题拆子问题分步查。

代价是**用 token 换质量**，所以必须配预算和停止条件（和 loop 四要素一致：目标、工具、反馈、停止条件）。

表格

|  | 普通 RAG | Agentic RAG |
| --- | --- | --- |
| 检索次数 | 固定 1 次 | 动态，LLM 决定 |
| 检索策略 | 固定 pipeline | LLM 自主选择 |
| 结果不满意 | 直接生成 | 换策略重检 |
| 复杂问题 | 容易答偏 | 拆子问题分步查 |
| Token 消耗 | 低 | 高（多次推理） |

**English（spoken）**
Standard RAG runs a fixed pipeline: retrieve once, then generate — even if the retrieval was bad. Agentic RAG turns retrieval into a decision loop: the model decides which sources to query, judges whether the evidence is sufficient, re-retrieves from another angle if it isn't, and decomposes complex questions into sub-queries.
The tradeoff is that it buys quality with tokens and latency, so it needs explicit budgets and stopping conditions — the same four loop ingredients: goal, tools, feedback, termination.

---

## 4. 大厂追问：一句话速答表

表格

| 追问 | 答法 |
| --- | --- |
| 混合检索权重怎么调 | 固定权重（向量 0.7 / BM25 0.3）靠验证集试；RRF 只融合排名不设权重，不同 query 的最优权重差异大，生产优先 RRF |
| Top-K 设多少 | 小则漏召回，大则噪音、幻觉、token 齐涨；5–10 平衡，或 Top-20 粗排 + Rerank 取 5 |
| query 太模糊 | 三层递进：Query 改写 → 多路召回合并 → 反问澄清 |
| 端到端延迟 | vLLM 部署、KV Cache 复用、流式输出、Prompt 压缩、HNSW（检索压到 50ms 内） |
| 索引怎么更新 | 全量重建（日级）、增量更新（实时）、双写切换（零停机） |
| Token 成本 | 检索结果裁剪、上下文窗口管理、大小模型路由、查询结果缓存 |
| 10 万用户知识库 | 数据层（解析→chunk→embed→向量库 + ES 双写）、检索层（混合 + Rerank）、生成层（vLLM + 模板 + 幻觉约束）、工程层（缓存 + 异步 + 监控）、安全层（权限隔离 + 注入防御 + 敏感过滤） |
| RAG vs 微调 | 知识常更新、要可溯源 → RAG；固化领域能力或改风格 → 微调；多数先 RAG，可叠加 |

**English（one-liners）**
Hybrid weights: fixed ratio tuned on a validation set, or RRF which fuses ranks without weights — RRF is safer in production. Top-K: too small loses recall, too large adds noise, cost and hallucination — 5 to 10, or retrieve 20 and rerank to 5. Vague queries: rewrite, multi-route recall, then clarify with the user. Latency: vLLM, KV cache reuse, streaming, prompt compression, optimized HNSW. Index updates: full rebuild, incremental, or dual-write with zero-downtime cutover. Cost: trim retrieved context, manage the window, route to smaller models, cache results. Ten-thousand-user design: data, retrieval, generation, engineering and security layers. RAG vs fine-tuning: RAG for frequently changing knowledge and traceability, fine-tuning for locked-in domain skills or style — usually RAG first, then combine.

---

## 5. 记忆框架：共性 + 差异

**共性（任何 RAG 题的开场）**

1. RAG 是检索 - 生成级联，先定位坏在哪一段
2. 答题结构永远是：环节 → 手段 → 量化指标
3. 幻觉看忠实度（证据是否被遵守），检索看召回与排序
4. 指标先行：召回率、Rerank 增益、幻觉率、延迟、token 成本

**差异（用来精准对应题目）**

- 幻觉题 → 证据链与忠实度
- 检索差 → 召回与排序链路
- Agentic RAG → 控制流：固定 pipeline 变决策循环
- 追问 → 具体参数与工程权衡

**万能模板（串起来讲）**

> 
> RAG 的问题我一般先分层定位：是解析和 chunk 丢了信息、检索召回不足，还是生成没忠实于证据。幻觉属于第三段，我用事前约束、引用标注、事后自校验、兜底拒答四层组合，并量化前后幻觉率。检索差就按链路逐段排查，优先上混合检索 + Rerank，再考虑 Query 改写和多路召回。复杂问题才上 Agentic RAG，因为它用 token 换质量，必须有预算和停止条件。

**收尾金句**
RAG 做得好不好，不看模型多聪明，而看**每一条结论都能追回到证据**。



## 一条级联链，串起三个难点

**文档预处理 → 召回质量 → 生成忠实度**

这三个难点并非彼此独立，它们会从上游向下级联放大：
**文档没清干净 → 召回检索出低质量内容 → 低质量文档混入上下文 → 模型被噪声带偏 → 输出幻觉。**

所以，调整 RAG 不能只盯单个环节，必须从源头开始逐层保障。这句话就是整道题的骨架。

表格

| 环节 | 定位 | 最常见的误区 | 解法 |
| --- | --- | --- | --- |
| 文档预处理 | 源头，垃圾进垃圾出 | 一上来就调 Embedding 和检索 | 解析、清洗、去重、更新机制先做扎实 |
| 召回质量 | 中枢，召回错则后段全废 | 只追求 "搜到"，不管 "搜准" | 混合检索 + Rerank：粗召回保不漏，精排保精度 |
| 生成忠实度 | 出口，召回对也可能编 | 默认 "给对了模型就会用对" | 文档排序优化、引用溯源、自校验 |

**关键提醒**："搜不准" 比 "搜不到" 更可怕，因为不相关的文档混进来，会主动把生成带偏。

---

## 参考回答（中文口述版，可直接背）

RAG 落地最难的地方不是某一个环节，而是三段链路都有问题，并且会级联放大。

**最容易被低估的是文档预处理。** 很多团队上来就调 Embedding 和检索，但文档没清干净、表格解析乱了、知识库长期没更新，后面的召回和生成都建立在脏数据上。我做过一个项目，大约 80% 的工期花在数据上，20% 花在模型和检索上。

**最难调整的是召回质量。** 核心难点有两个：一是用户提问方式和文档写法之间存在语义鸿沟；二是分块策略面临两难：切得太碎会丢失上下文，切得太大又会引入噪声。我的解法是混合检索加 Rerank：粗召回保证不漏，二次排序保证精度。

**最容易被忽视的是生成忠实度。** 召回对了，模型仍可能不忠实于检索到的内容，幻觉和正确信息混在一起，用户很难分辨。还有一个 Lost in the Middle 问题：关键文档正好落在上下文中间，模型的注意力反而不够。解法是优化文档排序和引用溯源。

这三个问题的共同点是：它们都是工程问题，并非算法问题。只调模型参数解决不了，必须在链路的每个环节做约束和保障。

---

## English (spoken interview version)

The hardest part of shipping RAG isn't any single stage — it's that all three stages have failure modes, and they cascade.

The most underestimated one is document preprocessing. Many teams jump straight into tuning embeddings and retrieval, but if parsing is broken, tables come out garbled, or the knowledge base goes stale, then both retrieval and generation are operating on dirty data. In one project I worked on, roughly 80% of the schedule went into data work and only 20% into models and retrieval.

The hardest one to tune is recall quality. Two core difficulties: there's a semantic gap between how users ask and how documents are written, and chunking is a genuine trade-off — too fine loses context, too coarse injects noise. My approach is hybrid retrieval plus reranking: coarse recall so nothing is missed, then a second-stage ranking for precision.

The most overlooked one is generation faithfulness. Even with correct retrieval, the model may not stay faithful to the retrieved documents — hallucinations and correct facts get mixed together and users can't tell them apart. There's also the "lost in the middle" problem, where the critical passage lands mid-context and gets less attention. The fix is document ordering optimization and citation-based grounding.

What these three have in common: they're engineering problems, not algorithmic ones. Tweaking model parameters won't fix them — you need guardrails and constraints at every stage of the pipeline.



## 一条链路，每一段一个角色，每一段各有主要问题

**源头（文档预处理）→ 中枢（召回质量）→ 出口（生成忠实度）**

答题时就按这三段说，每段谈「它是什么角色 + 最容易出的具体问题 + 对应解法 + 一个数字或现象作为记忆锚点」。

---

## 一、文档预处理：源头，最容易被低估

**⚠️ 先记住两个固定锚点**：80% 的工期花在数据上，20% 花在模型和检索上；不做增量更新，知识库会持续积累过时内容。

表格

| 子环节 | 具体问题 | 解法 |
| --- | --- | --- |
| 解析 | 多层表格被打散成文本行、分栏内容交错、页眉页脚混入正文、扫描件无文字 | 表格专用工具（Camelot、pdfplumber）输出结构化 HTML/Markdown，不与正文混排；扫描件 OCR + 后处理纠错；多格式统一归一到 Markdown |
| 清洗 | 页码、版权声明、导航目录、多版本重复、残缺标签与乱码 | 正则规则过滤；SimHash/MinHash 去重；按长度、完整性、可读性做质量打分，低分不入库 |
| 增量更新 | 产品规则、价格、功能天天变，文档腐化 | 用更新时间 / 版本号 / 内容哈希做变更检测；只重处理变更分块、替换对应向量，不采用全量重建；按场景决定历史版本保留或覆盖 |

**记忆句**：噪声不除，后患无穷 —— 搜「退货流程」返回一段「公司内部资料 请勿外传」，真正有用的内容就被挤出了上下文。

---

## 二、召回质量：中枢，最难调

**⚠️ 核心认知**：真正的问题在于「搜不准」，具体表现并不只是「搜不到」。语义相似不等于任务相关；不相关文档混进来，会主动把生成带偏。

四个主要问题与对应解法：

1. **语义鸿沟**（用户提问方式与文档写法不一致）：用户说「怎么退款」，文档写「售后退货流程指引」；患者说「胸口闷」，病历写「胸闷待查」。
→ 解法：Query 改写扩展（“怎么退款” → [退款流程，售后退货，退款申请]）、HyDE（先让模型生成假设性回答，用它的向量去检索）、混合检索（BM25 补精确匹配，Embedding 补语义）。
2. **分块两难**：切得太碎会丢上下文（定义在第 3 段、引用在第 4 段，正好被切开就失效）；切得太大则会引入噪声（整页只两行有用，却占满窗口）。
→ 解法：语义分块（按段落 / 主题边界切）、父子文档（小块召回定位，大块喂给生成）、重叠切分（相邻块保留～10% 重叠）。
3. **Top-K 取舍**：K 小漏召回，K 大带偏生成又浪费窗口。
→ 解法：粗召回 K=20 → Cross-Encoder Rerank → 精排取 Top-5；按问题复杂度动态调 K（简单问题小 K，复杂问题大 K）。
4. **向量检索的固有上限**：知识本身是图状的（实体多跳关联、需要全局归纳），再调向量检索也有上限。
→ 解法：换知识图谱或图检索思路。

**记忆句**：混合检索 + Rerank 是工业界标配；粗召回保证不漏，精排保证精度。

---

## 三、生成忠实度：出口，最容易被忽视

**⚠️ 核心认知**：召回正确了也不代表稳，这是 RAG 最隐蔽的问题，因为幻觉和正确信息混在一起，用户分辨不出来。

三个主要问题与对应解法：

1. **召回对了但模型不忠实**（文档只说「7 天内、未拆封」，模型自己补「超 7 天可协商」）
→ 四层组合：Prompt 强约束（只基于文档，没有就答「文档中未提及」）、引用溯源（每条结论必须挂文档编号，编造内容找不到出处就无法编造）、后处理校验（轻量模型或规则把回答与原文交叉比对，发现无据声明标注为未验证并回退处理）、拒绝回答机制（置信度不够宁可不答，辅以低 temperature）。
2. **Lost in the Middle**（关键文档落在上下文中间，模型 “看到了但没注意”）
→ 解法：最相关文档放首尾，次相关的放中间；Rerank 后只留 2–3 篇，不要贪多。
3. **上下文利用不充分**（给了 5 段只用 2 段，多维对比题尤其明显）
→ 解法：Prompt 明确「必须基于所有文档回答」；复杂问题拆子问题，分别检索生成再合并；强制引用溯源，迫使逐条参考。

**记忆句**：忠实度问题处理起来最隐蔽 —— 错误和正确混在一起，最难发现。

---

## 一句话答题模板（背这一段够了）

> 
> RAG 落地难不在单点，而在三段链路各自都有问题，并且级联放大。**文档预处理**是源头，最容易被低估：表格、扫描件、分栏解析出错，再加上页眉页脚噪声不清洗、知识库不增量更新，后面的召回和生成都建立在脏数据上 —— 我做过一个项目，80% 工期花在数据上。**召回质量**是中枢，最难调：真正的难点是「搜不准」，具体包括语义鸿沟、分块两难和 Top-K 取舍，我用 Query 改写加混合检索加 Rerank（20 → 5）来解决，图状知识再叠知识图谱。**生成忠实度**是出口，最容易被忽视：召回对了模型也可能编造内容，还有 Lost in the Middle 和上下文利用不足，我用 Prompt 强约束、引用溯源、后处理校验、兜底拒答四层，再配合文档排序优化。这三件事本质都是工程问题，不是算法问题 —— 调模型参数救不回来，只能在每个环节做约束。

---

## English (spoken interview version)

Shipping RAG is hard not at one point but at three stages that cascade into each other.

**Document preprocessing is the source, and the most underestimated.** Parsing is where it breaks: multi-layer tables get flattened into scattered text, column layouts interleave, headers and footers leak into the body, and scanned images have no text at all. I fix tables with dedicated tools like Camelot or pdfplumber into structured Markdown, run OCR plus post-correction on scans, and normalize every format into one intermediate representation. Then cleaning: strip page numbers, copyright lines and navigation menus with rule-based filters, dedupe with SimHash or MinHash, and gate ingestion by a quality score. Then incremental updates — knowledge bases rot if you treat ingestion as one-time. Detect changes via timestamps, version numbers or content hashes, reprocess only changed chunks instead of a full rebuild, and decide per scenario whether to keep history. In one project, about 80% of the schedule went into data work and 20% into models and retrieval.

**Recall quality is the hub and the hardest to tune.** The real problem isn't missing results, it's retrieving the wrong ones — semantic similarity isn't task relevance, and irrelevant context actively misleads generation. Three root causes: the semantic gap between how users ask and how documents are written, handled by query rewriting and expansion, HyDE, and hybrid retrieval; the chunking dilemma, where too fine loses context and too coarse adds noise, handled by semantic chunking, parent-child retrieval and overlap; and the Top-K tradeoff, handled by retrieving 20, reranking with a cross-encoder, and keeping 5, with K tuned to question complexity. When the knowledge is genuinely graph-shaped with multi-hop relations, vector recall hits a ceiling and you need graph retrieval.

**Generation faithfulness is the exit, and the most overlooked.** Even with correct retrieval the model may add facts the documents never state — and that's dangerous precisely because hallucinations sit next to correct facts and users can't tell them apart. I use four layers: hard prompt constraints that permit "not mentioned in the documents" as an answer, mandatory citation of source documents so unsupported claims have nothing to cite, post-generation verification that cross-checks the answer against source text and tags unverified claims, and an abstain mechanism that prefers refusal over fabrication. Then there's lost-in-the-middle: put the most relevant documents at the start and end, and keep only the top 2–3 after reranking. And underuse of context, fixed by explicit "must use all provided documents" instructions, sub-question decomposition for multi-dimensional queries, and citation forcing.

The common thread: these are engineering problems, not algorithmic ones. No parameter tuning fixes them — you constrain every stage of the pipeline.



## 一个决策阶梯（面试答题主线）

**按问题类型依次选择处理手段，不要按技术难度排序：**

表格

| 面临的问题 | 对应手段 | 判断依据 |
| --- | --- | --- |
| 知识缺失、更新快、需要溯源 | **RAG / 工具查询** | 这是知识问题 |
| 单条 Prompt 能稳定做到 | **Prompt** | 先 Prompt，后训练 |
| 输出格式、流程、话术、工具调用范式要稳定 | **SFT** | 这是行为问题，且场景高频固定 |
| 多个答案都可用，但业务更偏好某一种 | **DPO / RLHF** | 这是偏好问题 |
| 有可验证的客观 reward，且属于多步决策 | **RL** | 这属于任务成功率问题 |

**一句话记忆锚**：知识交给 RAG，行为交给 SFT，偏好交给 DPO/RLHF，可验证 reward 交给 RL。先 Prompt，后 SFT。

---

## 八个追问：一句话速答

表格

| 追问 | 核心答法 | 易错点 |
| --- | --- | --- |
| SFT vs RAG | 知识用 RAG，行为用 SFT。外部知识、动态知识、需要引用来源 → RAG；输出格式、任务流程、话术风格、工具调用范式 → SFT | 不要把动态知识硬塞进模型 |
| SFT vs Prompt | 先 Prompt，后 SFT。Prompt 能稳定解决就不训练；Prompt 很长、很脆、不稳定，且场景高频固定，才考虑 SFT | 别一上来就训练 |
| SFT vs RLHF | SFT 学示范（老师给标准答案），RLHF 学偏好（人类告诉模型哪个答案更好） | 两者是不同阶段的训练目标，并非同类方法二选一 |
| DPO vs RLHF | RLHF 通常要先训 Reward Model，再用 PPO 优化；DPO 直接用偏好对优化，流程更简单更稳。但 DPO 依赖高质量偏好数据，不适合多步环境反馈任务 | DPO 不是万能替代 |
| PPO 是什么 | 强化学习优化算法，**不是标注方法**。RLHF 里用来按 reward 优化模型，同时约束模型不要偏离原模型太远，避免训崩 | 最常见错误：把 PPO 当标注方式 |
| 垂类微调为什么容易失败 | 数据质量差、任务边界不清、硬塞动态知识、没有评测集、只看主观体验、基模升级后收益被抹平 | 六条按 “数据→边界→知识→评测→观察→基模” 的顺序记 |
| Agent 场景 RL 的价值 | Agent 是多步决策而非纯文本生成，RL 可优化工具选择、参数填写、检索策略、任务完成率 | 前提是 reward 清晰 + 安全边界 |
| 微调后怎么上线 | 不直接全量替换：灰度发布、A/B 测试、监控指标、保留回滚。监控幻觉率、格式错误率、人工接管率、投诉率、成本与延迟 | 上线是工程问题，不是模型问题 |

---

## 主答题（中文口述精简版，可直接背）

我不会把 SFT、RLHF、RL 理解成单纯的 “给模型补知识”。基模越来越强，那些只靠少量 QA 补通用知识、又没有评测闭环的低质量垂类微调，价值确实会被抹平。

但这不代表微调没用了 ——**它的价值正从 “补能力” 转向 “控行为、控偏好、控成本、控风险”。**

SFT 更适合让模型在固定业务场景里稳定按指定格式、指定流程、指定话术输出，而不是把动态业务知识硬塞进模型；知识更新频繁的场景我优先用 RAG 或工具查询。RLHF/DPO 更适合解决偏好问题，例如客服先安抚还是先解释规则，或者安全场景里应当拒答到什么程度，这些都不是单纯的知识问题。更广义的 RL 适合有明确 reward 的任务，例如代码单测、数学答案、Agent 工具调用、多步任务完成率；它的价值点在于优化多步决策和任务成功率，并不在于让模型更会聊天。

因此我的判断顺序是：能靠 Prompt、RAG、规则或工具解决的就先解决；知识问题优先 RAG；行为稳定性问题再考虑 SFT；偏好对齐考虑 DPO/RLHF；只有存在可验证 reward 时，才使用更重的 RL。

最后，**微调值不值得做不能靠感觉，而要看评测集、线上指标、成本收益和风险控制。**如果没有高质量数据、没有 eval、没有上线监控，我不会贸然做微调。

---

## English (spoken interview version)

I don't treat SFT, RLHF or RL as a way of injecting knowledge into a model. As foundation models get stronger, low-quality vertical fine-tuning — the kind that bolts on a small QA set for general knowledge with no evaluation loop — will be washed out.

That doesn't make fine-tuning unnecessary. Its value shifts from adding capability to controlling behavior, preferences, cost and risk.

SFT is best for making a model reliably follow a specified format, workflow and tone in a fixed business scenario, not for stuffing dynamic business knowledge into weights. When knowledge changes frequently, I prefer RAG or tool calls. RLHF or DPO is better suited to preference problems — multiple answers are acceptable but the business prefers one, like whether a support reply should reassure first or explain policy first, or how far a safety-sensitive scenario should refuse. Broader RL fits tasks with a verifiable reward — unit tests, math answers, agent tool calls, multi-step task completion. Its value is optimizing multi-step decisions and task success rates, not making the model chattier.

So my decision order is: exhaust prompts, RAG, rules and tools first. Knowledge problems go to RAG. Behavior stability goes to SFT. Preference alignment goes to DPO or RLHF. Only when a verifiable reward exists do I consider heavier RL.

And whether fine-tuning is worth doing shouldn't be decided by intuition — it needs an evaluation set, online metrics, cost-benefit analysis and risk control. Without high-quality data, eval and production monitoring, I wouldn't fine-tune at all.

**English one-liners for follow-ups**
Knowledge → RAG; behavior → SFT. Prompt first, train later. SFT learns demonstrations, RLHF learns preferences. DPO skips the reward model and optimizes directly on preference pairs, but needs high-quality preference data. PPO is an RL optimization algorithm, not an annotation method. Vertical fine-tuning fails from bad data, unclear task boundaries, stuffing in dynamic knowledge, no eval set, subjective-only assessment, and base-model upgrades erasing the gain. RL in agents optimizes tool selection, arguments, retrieval strategy and task success, given clear rewards and safety bounds. Never ship a fine-tune by full replacement — canary, A/B, monitor, roll back, and track hallucination rate, format error rate, human takeover rate, complaints, cost and latency.


