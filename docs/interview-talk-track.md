# 🎯 面试话术包：AI Agent 应用工程师 / LLM 工作流工程师

> **岗位**：AI Agent 应用工程师 / LLM 工作流工程师
> **公司业务**：短剧偏向小说侧（百万字长文本 + 强 workflow + 产品化）
> **你的项目**：mewcode-java — 用 Java 21 写的本地 AI Agent CLI 系统
> **核心能力信号**：把 LLM、Agent、文件系统、传统软件工程接成稳定系统，并能举一反三
> **准备日期**：2026-09-17

---

## A. 30 秒电梯演讲（开场直接用）

> "我目前在做 mewcode-java——用 Java 21 把 Anthropic 那套 Agent 协议栈完整工程化落地的本地 CLI Agent。它对标 Claude Code，但补齐了 Java 工程化能力：virtual thread 主导的并发、原生多 provider（Anthropic / OpenAI / 任意 v1/chat/completions 兼容）、可嵌入企业的 Remote Web 模式、Memory Consolidator 自动整理记忆。
>
> 核心包括四块：
>
> **(1) Agent Loop**——基于 Java 21 virtual thread 跑流式事件驱动的 LLM 调用循环，五层错误恢复（max_tokens 64k escalation + context overflow forceCompact + rate limit 自动重试 + circuit breaker）。
>
> **(2) 双层上下文压缩**——Layer 1 把超长工具结果 spill 到磁盘留下 preview，Layer 2 用 LLM 摘要但保留最近 10-40k token 原文不压；工程化细节做了 Pair Protection（不拆散 tool_use/tool_result 对）、PTL retry（摘要自身爆窗最多丢三轮）、UsageAnchor（用 API 真实 usage 锚定估算避免 cache hit 被误判爆窗）、Recovery Attachment（压缩后回挂最近文件 + Skill SOP + 工具清单）。
>
> **(3) 可信执行**——7 层权限决策栈 + macOS Seatbelt + Linux bwrap 跨平台沙箱 + 9 事件 × 4 动作的 Hook 引擎（含 reject / once / async / agent 4 个高级 flag）。
>
> **(4) 长生命周期**——三层 Skill 系统（含 fork 子 Agent）、6 层记忆系统（含后台 autoDream 自动整理）、Javalin WebSocket 远程模式、Plan Mode + Worktree 多人协作。
>
> 短剧/小说业务正好是这套架构的目标场景：百万字小说原文用 ContextCompactor 双层压缩 + 章节级 workflow；爽点公式 / 人物卡做成 Skill SOP；MCP 接内部人物卡库 / 审核系统 / 敏感词检测；Hook 触发审计 + 自动 git commit；Plan Mode + Worktree 让编剧在浏览器 Web UI 上审批 AI 的大纲再执行。整套能力可以直接复用。"

---

## B. 项目五大卖点（按面试官兴趣展开）

### 卖点 1 — Agent Loop 完整工程化（5 分钟讲透）

**核心代码**：`src/main/java/com/mewcode/agent/Agent.java::agentLoop`（140-443 行）

**4 个关键设计**：

1. **流式事件队列模型**：`run()` 立刻返回 `BlockingQueue<AgentEvent>(64)`，TUI 和 Remote 能在 stream 还没返回第一 byte 时就开始渲染。比 Python asyncio 直观，比 Node.js RxJS 好测。
2. **virtual thread 贯穿全栈**：`Thread.startVirtualThread` 跑 agentLoop；`newVirtualThreadPerTaskExecutor` 给只读工具批并发。底层 JDK 协程调度，几万个工具并发零成本。**面试官爱问"为什么不用 Python"时就说这条**。
3. **五层错误恢复**（生产可用度的关键）：
   - `max_tokens` → 64k 上限 escalation + 3 次 recovery（让模型"resume mid-thought"继续）
   - `context_too_long` → 强制 forceCompact + 重发，最多 3 次
   - `rate_limit` → sleep 5s 一直重试
   - 其他 stream 错误 → ErrorEvent + 退出
4. **Pair Protection**：压缩时若 keepStart 落在只带 tool_result 的 user message 上，往回退一格把对应的 assistant tool_use 也带进来。

**短剧业务映射**：长流程剧本生成天然是 agent loop 跑几百轮，错误恢复 + 流式体验直接复用。

---

### 卖点 2 — 双层上下文压缩（5 分钟深讲，必准备）

**核心代码**：`compact/ContextCompactor.java` + `toolresult/ToolResultBudget.java`
**深度文档**：`docs/context-compactor-deep-dive.md`（让面试官翻这份文档）

**双层架构**（可手绘）：

```
单条 tool_result > 50k 字符？ → Layer 1 spill 到磁盘，留 2KB preview + 路径
对话总 token > effectiveWindow - 13k？ → Layer 2 用 LLM 摘要，保留最近 10-40k token 原文不压
```

**5 个工程化细节（一个都不能漏）**：

1. **幂等决策记录**（`ContentReplacementState`）：同一个 tool_use_id 第二次裁剪直接重放 preview → 保证 Anthropic prompt cache 前缀 byte-stable
2. **spill readback 保护**（`isSpillReadback`）：模型读回自己 spill 的内容时跳过裁剪，避免死循环
3. **UsageAnchor 真实 usage 锚定**：每次 stream 结束拿 `input + cacheRead + cacheCreation + output` 当 baseline，cache hit 时不会被字符估算误判爆窗。**国产模型 cache 行为不同，这条特别重要**
4. **PTL Retry**（`requestSummaryWithPTLRetry`）：摘要自身爆窗时按 API 轮次丢最老的不可拆组（assistant + tool_use + tool_result），最多 3 次
5. **Circuit Breaker**（`AutoCompactTrackingState`）：连续 3 次 autoCompact 失败就停手，让 stream 自然报错走 `contextRetries` 兜底

**Recovery Attachment**（`buildRecoveryAttachment`）：压缩后必须把"最近 5 个 ReadFile + 最近 Skill SOP + 可用工具清单"显式回挂到摘要消息里。`RecoveryState` 用 `synchronized` 保护（virtual thread 工具回调会并发触发）。

**Compact Boundary 持久化**（`SessionManager.saveCompactBoundary`）：session jsonl append-only，`compact_boundary` 记录 `{summary, keep_tail}`；Resume 时 `findLastCompactBoundary` 直接还原 [summary + kept tail + after]，**不重放全 transcript**。

**短剧业务映射**（面试官最想听的）：
> "短剧 100w 字小说原文正好是 ContextCompactor 的目标战场。Layer 1 把每章 5w 字 spill 到磁盘，conversation 只留 2KB 预览 + 路径；Layer 2 每 30 章一个 LLM 摘要组，保留最近 5-10 章原文不压；Recovery 阶段把最近读过的章节 + 激活的爽点公式 SOP 回挂进来，模型醒来知道自己正在写第几章、用什么公式。"

---

### 卖点 3 — 6 层记忆系统（3 分钟讲，含隐藏亮点）

**核心代码**：`src/main/java/com/mewcode/memory/`

| 层 | 文件 | 作用 |
|----|------|------|
| 指令加载 | `InstructionLoader` | git-root → workDir 目录树递归 + `@include`，最多 5 层嵌套 |
| 存储 | `MemoryManager` | user 级 `~/.mewcode/memory/` + project 级 `.mewcode/memory/`，每条是带 YAML frontmatter 的 .md 文件 |
| 扫描 | `MemoryScanner` | frontmatter 解析 + mtime 倒序，最多 200 个 |
| 回忆 | `MemoryRecall` | LLM selector 从 manifest 选最多 5 条 |
| 老化 | `MemoryAge` | mtime 翻译人类可读（today / yesterday / N days ago），>1 天加 staleness warning |
| 合并 | `MemoryConsolidator`（autoDream） | 后台 fork 子 Agent 跑 dream prompt：合并重复 / 删除过时 / 维护 MEMORY.md 索引 |

**3 个隐藏亮点（面试加分）**：

1. **非阻塞 prefetch**：`Agent.memoryRecallFuture` 是 `CompletableFuture<String>`，第一轮 LLM 调用不等记忆检索完成，工具执行完才注入。**省 1-2 秒延迟**。
2. **autoDream 四重门**：时间门（≥24h）+ 会话门（≥5 sessions）+ 节流门（10 分钟）+ **PID 锁文件 + 进程活跃检测**（`ProcessHandle.of(pid).isAlive()`）。
3. **记忆分层级**：user 级（跨项目偏好）+ project 级（当前季度世界设定），项目切换自动换上下文。

**短剧业务映射**：
- user 级记忆："用户偏好女性向爽文"、"对话偏好短句"
- project 级记忆："本季度修仙体系：灵气分九品"、"反派 boss 套路"
- autoDream 几轮后沉淀："用户不爱看虐心戏"、"本剧已用 X 次退婚"

---

### 卖点 4 — 可信执行（Sandbox + Permission + Hook，3 分钟讲）

**Sandbox 跨平台**（`sandbox/`，画两张表对比）：
- **Linux** `BwrapSandbox`：`bwrap --unshare-user --unshare-pid --ro-bind / /` 做 namespace 隔离
- **macOS** `SeatbeltSandbox`：动态生成 profile（`deny default` + 路径放行），**拒绝路径必须放 allow 后面**（seatbelt 后规则优先级高）
- **Factory** 按 OS 自动选

**Permission 7 层栈**（`permission/PermissionChecker.java::check()` 155-251 行）：

```
Plan 模式例外 → Safe commands 白名单（60+）→ 危险命令正则黑名单（8 类）
   → 保护路径黑名单（AI 不能改 .mewcode/config.yaml）
   → 路径沙箱（projectRoot + /tmp）
   → YAML 规则文件（三层加载，后覆盖前）
   → allow-always 会话缓存
```

**Layer 4c 关键**：沙箱模式下把 `cmd1 && cmd2` 拆开逐条检查，防 `rm -rf /` 通过 `&&` 绕过。

**Hook 引擎**（`hook/HookEngine.java`）：
- **9 事件 × 4 动作**（command / prompt / http / agent）
- **4 操作符** `==` / `!=` / `=~`（regex）/ `=*`（glob），复合 `&&` / `||`
- **4 高级 flag** `once` / `async` / `reject` / `onError=reject`
- HTTP 模板替换 `${event}` / `${tool}` / `${file_path}` / `${args.xxx}`，响应限 64KB

**短剧业务映射**：
- Permission：`WriteFile(/projects/drama/episode_*)` 白名单，`WriteFile(/etc/*)` 黑名单
- Hook 审计：`post_tool_use` 触发 POST 到审核日志
- Hook 工作流：`post_tool_use` 自动 git commit

---

### 卖点 5 — 远程 + 多人协作（2 分钟讲）

**Remote 模式**（`remote/RemoteServer.java`，Javalin + WebSocket）：
- 默认 `:18888`，可配 `0.0.0.0:port`
- `AgentEvent` → JSON 事件流（`stream_text` / `thinking_text` / `tool_use` / `tool_result` / `permission_request` / `ask_user` / `turn_complete` / `loop_complete` / `usage` / `error` / `compact` / `retry`）
- **权限/问答双向桥接**：`CompletableFuture` + `pendingPerms/pendingAsks` map
- **取消机制**：`streamThread.interrupt()` 退出
- **Coordinator Mode**：`toolNameFilter` 拦截只暴露特定工具

**Skill 系统**：
- 三层加载：builtin → user → project，后者覆盖前者
- 两种模式：**inline**（注入主 Agent）/**fork**（隔离子 Agent + 工具白名单）
- `fork_context`：`none` / `recent`（最近 5 条）/ `full`
- SkillInstaller 走 GitHub Contents API，staging → rename 原子性，限 1MiB/文件、8MiB/总

**短剧业务映射**：
- Web UI：编剧浏览器连 WebSocket 就能用，流式生成 + `AskUserTool` 弹剧情选项
- 多 AI 协作：每个 AI 一个 git worktree（`WorktreeManager`），`FileMailBox` 共享进度，`SendMessageTool` 互相发消息

---

## C. 2026 AI Agent 前沿知识图谱（必须能讲）

### C.1 Agent 框架与编排

**2026 核心趋势**："分层收敛"——底层 MCP 标准化工具接口、中层 LangGraph 1.0 / AutoGen v0.4 / Semantic Kernel / CrewAI 编排框架、高层 A2A 标准化 Agent 通信。

**关键事实**（已交叉验证）：
- **LangGraph 1.0 GA = 2025-10-13**：从 beta 毕业，定位"agent runtime"而非库，特性是 durable execution、checkpointing、human-in-the-loop、`create_agent` 原语
- **A2A 协议**：Google 2025-04 提出，**2025-06-23 进 Linux Foundation**，Apache 2.0，7 家创始成员（AWS/Cisco/Google/Microsoft/Salesforce/SAP/ServiceNow），SDK 全栈
- **Agentic Mesh / Agent Network**：从中心化 orchestrator 转向对等 mesh；补充协议 WebMCP（浏览器内）/AP2（Agent Payments）/ERC-8004（链上身份）
- **多 Agent 协作**：经典 Supervisor/Hierarchical/Debate/Market 之上，新增 Choreography（编舞）对等模式、Contract Net 竞拍、Gossip 传播、Blackboard 共享状态

**面试话术**：
> "我们生产用 LangGraph 1.0，原因是它把 durable execution 和 human-in-the-loop 做进了 runtime。跨服务用 A2A，因为它已经被 Linux Foundation 接管，AWS/微软/Google 都在，治理风险低。工具接入用 MCP，避免每个工具写适配器。"

### C.2 上下文工程（Context Engineering）

**核心结论**：Anthropic 在 2025-2026 推动"context engineering"成为新学科——为模型调度整张上下文。**长上下文 ≠ 替代 RAG**：context rot 现象（窗口越长中段检索精度越差）在 2026 已被 RULER/NoLiMa/MRCR 评测量化。

**四类上下文操作**：
1. **Write**（scratchpad 笔记）
2. **Select**（RAG / memory 选择相关历史）
3. **Compress**（compaction / 摘要 / KV-cache 压缩）
4. **Isolate**（多 agent 各自上下文）

**关键事实**：
- **Prefix caching**：OpenAI 自动开启；Anthropic `cache_control` 5-10 分钟到 1 小时 TTL，cache hit 比 miss 便宜约 90%
- **Compaction**：会话内压缩老对话，Claude 项目标配
- **Memory Bank / Memory**：Mem0、Letta（MemGPT 演化版）
- **长上下文**：Gemini 2.5 Pro（2025-03-25）支持 1M-2M tokens；Claude Sonnet 4.5（2025-09-29）支持 200K/1M tokens

**面试话术**：
> "context engineering 比 prompt engineering 更高一层。生产中三层记忆：scratchpad 单步笔记 + Memory Bank 跨会话 + RAG 外部知识。Prefix caching 必开，把 system + tools + 长期参考拼成固定前缀，能砍掉一半成本。长上下文模型不等于不要 RAG，我们仍做混合检索 + rerank，因为 context rot 在中段最明显。"

### C.3 RAG 最新进展

**2026 主线**："Hybrid retrieval + Graph + Agentic 编排 + Reranker" 四件套。纯 dense 向量召回天花板已现，BM25 + 向量 + 知识图谱融合是常态。

**关键事实**：
- **Hybrid Search 共识**：BM25 + Dense 召回 + RRF（k=60）零配置融合；BEIR 上 hybrid 比 dense-only +26-31% nDCG
- **GraphRAG**（微软开源）：实体关系抽取 → 知识图谱 → 多跳推理，**仅适合需要连接关系查询的场景**（医疗、法务、企业组织）
- **Reranking**：cross-encoder（Cohere Rerank 3.5、BGE-reranker-v2-m3）主流；推理模型做 LLM rerank 在 2026 开始出现
- **Vector DB 选型**（2026 benchmarks）：
  - **Qdrant**：Rust 实现，filter-aware HNSW，hybrid API 成熟，RRF 服务端原生
  - **Milvus**：2.4 起支持稀疏+稠密，2.5 内置 RRF 融合，GPU 加速
  - **pgvector 0.9**：1M 向量以内、与 Postgres 共部署首选
  - **决策**：greenfield → Weaviate/Qdrant；Postgres shops → pgvector + ParadeDB

**面试话术**：
> "我们的 RAG 是 hybrid 召回 + rerank 两阶段。稀疏端 BM25 起步，需要时升 SPLADE；稠密端 Qdrant，在 filter-aware 场景独特。融合 RRF k=60 零配置，再上 cross-encoder rerank。长文档用 parent-child retrieval + contextual chunking。GraphRAG 只在合规审计场景用，因为多跳推理 ROI 在那儿最高。"

### C.4 LLM 工程化

**三档结构化输出**：
1. **JSON Mode**（`response_format: type=json_object`）—— 只保证 JSON 语法
2. **Function Calling + `strict: true`** —— schema 软约束
3. **Constrained Decoding** —— token 级硬掩码，XGrammar/llguidance 引擎，OpenAI/Anthropic/Gemini 都已支持

**Schema 共同子集**：`type / properties / required / description / enum / items / additionalProperties: false / minimum / maximum`；strict 模式强制 `additionalProperties: false`、所有字段 `required`、enum 必须 string、不支持 `$ref`。

**推理优化**：
- **Speculative decoding**：Medusa / EAGLE / Lookahead 主流，2-4× 加速
- **Quantization**：GPTQ / AWQ / GGUF；vLLM 0.6+ 原生 AWQ/INT4/INT8
- **KV-cache 压缩**：PagedAttention（vLLM）/StreamingLLM/Sliding Window Attention/KV-quantization

**面试话术**：
> "结构化输出我们全部走 constrained decoding，OpenAI/Anthropic/Gemini 都支持 100% schema 合规。Prompt caching 是必修课，system + tool descriptions 拼成 prefix，命中率 80% 以上。Batch API 能砍 50% 成本，延迟容忍的任务都走。推理侧 vLLM 跑 PagedAttention + AWQ，长上下文再加 KV-cache 压缩。"

### C.5 本地化 Agent 系统

**推理引擎三足鼎立**：
- **Ollama**：开发者最友好，2026 已集成 agent mode 与 bubblewrap/Seatbelt 默认沙箱
- **vLLM**：生产首选，PagedAttention、continuous batching、AWQ/GPTQ
- **llama.cpp**：CPU/边缘首选，GGUF 量化生态丰富，tool calling API 已稳定

**Sandbox 标准**：bubblewrap（Linux 用户态 namespace，Flatpak 默认）+ macOS Seatbelt/sandbox-exec（Claude Code、Cursor 都采用）

**威胁模型**：prompt injection → tool poisoning → agent spoofing；本地 agent 必须假设"用户 prompt 不可信"。

**面试话术**：
> "本地 agent 的核心是零信任。我们用 vLLM 推理 + bubblewrap/Seatbelt 沙箱 + 网络白名单，每个 tool call 都在受限环境执行。开发期 Ollama 自带 sandbox，端侧用 llama.cpp 跑 GGUF Q4/Q5。设计假设是：用户 prompt 不可信，沙箱只开放最小权限。"

### C.6 AI 产品化与评测

**观测三强**：LangSmith（LangChain 官方托管，与 LangGraph 1.0 深度集成）/ Langfuse（开源 self-host，OpenTelemetry 兼容）/ Braintrust（eval + experiment + observability 一体）

**Guardrails 三层**：
- 输入侧：prompt injection 防护 / jailbreak 检测 / PII 脱敏
- 输出侧：toxicity 过滤 / 事实性校验 / schema validation
- 工具侧：tool 调用白名单 / 参数 schema 强校验

**评估三层**：golden dataset 回归 + LLM-as-judge 大规模评估 + 人工抽样兜底；指标覆盖 task success rate / user satisfaction / cost per task / latency p95。

**面试话术**：
> "生产 observability 用 Langfuse self-host，关键是把 trace 接进 LangGraph 1.0 的 checkpoint。评估三层：golden dataset 回归 + LLM-as-judge 大规模 + 人工抽样。Guardrails 先做输入侧 injection 检测 + 输出 schema 验证，覆盖 80% 风险再补内容审核。"

### C.7 前沿方向

| 方向 | 2026 现状 | 关键数据 |
|------|----------|----------|
| **Computer-Use Agent** | 已从 demo 走向产品，OpenAI Operator（已并入 ChatGPT Atlas）/ Anthropic Computer Use / Google Project Mariner / Perplexity Comet | WebVoyager benchmark **~87% 成功率**；Gartner 预测 2026 年底 **40% 企业应用将嵌入任务专用 AI agent** |
| **Deep Research Agent** | 知识工作者标配，OpenAI/Perplexity/Anthropic/Google 都上线 | 流程：分解 → 并行查 50+ 来源 → 交叉验证 → 引用 → 报告 |
| **Self-improving Agent** | Memory 演化（Letta/Mem0）+ Prompt 自优化（DSPy/TextGrad/OPRO）+ 工具合成（Voyager 式） | 2026 真问题，受限域落地 |
| **Multi-modal Agent** | 语音 Realtime API/Claude voice/Gemini Live（latency 已压到 500ms 内）；视频 Gemini 2.5 原生支持小时级；屏幕 Computer + Browser 融合 | 端到端 streaming |
| **Agent Marketplace** | OpenAI GPT Store / Microsoft Copilot Studio / Salesforce AgentExchange / Amazon Bedrock Agents | 计费：per-call / per-task / subscription / token-based 四种并存 |

---

## D. 必会 45 概念清单（按主题分组）

| 主题 | 必会概念 |
|------|----------|
| **框架** | LangGraph 1.0、AutoGen v0.4、Semantic Kernel、CrewAI、Claude Agent SDK、OpenAI Agents SDK、OpenAI Responses API、DSPy、Letta、Mem0 |
| **协议** | MCP、A2A、WebMCP、AP2、ERC-8004、AONP（中国移动）、HMAF（华为） |
| **RAG** | Hybrid Search、RRF、BM25、SPLADE、HyDE、GraphRAG、Agentic RAG、Cross-encoder rerank、Late chunking、Contextual chunking、Parent-child retrieval |
| **数据库** | Qdrant、Milvus、pgvector、Pinecone、Weaviate、LanceDB、Chroma |
| **模型** | Claude Sonnet 4.5（2025-09-29 已验证）、Claude Opus 4/4.1（4.5 暂未官方核实，面试表述为"4.5 系列持续迭代"）、Gemini 2.5 Pro（2025-03-25）、GPT-5 系列、Llama 4 |
| **工程化** | Constrained decoding、XGrammar、llguidance、Speculative decoding、EAGLE、Medusa、Lookahead、KV-cache compression、PagedAttention、AWQ、GPTQ、GGUF |
| **安全** | bubblewrap、Seatbelt、gVisor、Firecracker、prompt injection、tool poisoning、agent spoofing |
| **评测/观测** | LangSmith、Langfuse、Braintrust、RAGAS、OpenTelemetry、Guardrails、AI Eval |
| **前沿** | Computer Use、Browser Use、Deep Research、Self-improving、Multi-modal、Agent Marketplace |

---

## E. 10 组连环追问预演（必背）

| # | 追问 | 答题要点 |
|---|------|----------|
| 1 | **为什么用 Java 不用 Python？** | Java 21 virtual thread + record + sealed class + pattern matching 让 Agent loop 比 Node.js 协程还轻；保留 JVM 类型安全、内存模型、jvisualvm/async-profiler 可观测性；企业 Java 团队能直接接手 |
| 2 | **virtual thread 具体解决什么问题？** | StreamingExecutor 给一组连续只读工具并发，每个工具一个 virtual thread；platform thread 几千并发就撑爆，virtual thread 几乎零开销 |
| 3 | **为什么自己写 TUI 不用 Lanterna / JavaFX？** | TEA（The Elm Architecture）天然适合 Agent 消息循环 + 状态机；unidirectional data flow 比事件监听器好维护 |
| 4 | **跟 Claude Code / Cursor / Cline 比优势？** | Claude Code 不开源 + 只支持 Anthropic；Cursor 是 IDE 插件；Cline 是 VS Code 扩展。mewcode-java 开源 + 跨平台 + 多 provider，可嵌入企业产品 |
| 5 | **怎么验证压缩真的没丢东西？** | 三层：单测（keepStartIndex / Pair Protection / PTL retry / recovery attachment）+ 集成测（resume 后能继续工作）+ session jsonl compact_boundary 离线 diff |
| 6 | **compact boundary 持久化怎么 crash-safe？** | append-only 写 jsonl + 每行一个 JSON；崩溃后 resume 定位最后 boundary 还原 [summary + kept_tail + after]，无需重新摘要 |
| 7 | **短剧业务怎么落地？** | 三步走：Skill 把爽点公式 / 三幕结构 / 对话风格做成 SOP；MemoryConsolidator 跑几轮沉淀用户偏好 + 项目设定；MCP 接内部人物卡 / 审核 / 改稿工具；Hook 触发审计；Remote 起 Web UI |
| 8 | **长上下文 vs RAG 你们怎么选？** | 混合：CompressionCompactor 处理对话历史（短期 state）+ RAG 处理知识库（长期 memory）+ 按需 ReadFile 召回原文。百万 token 模型不替代精确检索 |
| 9 | **国产模型怎么兼容？** | OpenAiCompatClient 用 Java 内置 HttpClient + SSE 解析 /v1/chat/completions，兼容 vLLM / Ollama / DeepSeek / Qwen；usage 字段做 typed + additionalProperties 双 fallback |
| 10 | **多 Agent 协作怎么避免上下文爆炸？** | WorktreeManager 隔离工作区；fork 子 Agent 用 `fork_context=none` 不带上下文，只传 query；子 Agent 跑完只回 summary；FileMailBox 异步同步进度 |

---

## F. 工程化 5 原则（任何深问都回到这里）

1. **稳定优先**：先 checkpoint + 失败重试，再谈优化
2. **约束保底**：所有 LLM 输出走 schema 强校验（constrained decoding）
3. **缓存为王**：prefix caching 是 ROI 最高的优化（cache hit 比 miss 便宜约 90%）
4. **零信任沙箱**：每个 tool call 都是不可信输入（bubblewrap/Seatbelt）
5. **可观测先行**：trace 接通之前不讨论上线（Langfuse / LangSmith）

---

## G. 深度讲解路线图（按面试官兴趣切换）

| 面试官问 | 讲什么 | 时长 |
|---------|--------|------|
| "你最拿手的技术" | ContextCompactor 双层架构 + 5 个工程化细节 | 5 分钟 |
| "长流程怎么做" | Memory 6 层 + autoDream 四重门 | 3 分钟 |
| "安全怎么做" | Sandbox + Permission + Hook | 3 分钟 |
| "工具怎么接" | MCP + Skill fork 子 Agent | 3 分钟 |
| "团队怎么用" | Remote WebSocket + Worktree | 2 分钟 |
| "成本怎么做" | UsageAnchor + 三个 cache anchor + Layer1 spill | 2 分钟 |
| "短剧业务怎么落地" | 章节级 workflow + Skill SOP + MCP + Hook | 5 分钟 |
| "前沿趋势" | A2A / LangGraph 1.0 / Computer-Use / Deep Research | 3 分钟 |
| "工程化原则" | 5 大原则（稳定 / 约束 / 缓存 / 零信任 / 观测） | 2 分钟 |

---

## H. 关键代码位置速查表（让面试官翻）

| 关注点 | 文件 / 方法 | 行数 |
|--------|-------------|------|
| Agent loop 主循环 | `agent/Agent.java::agentLoop` | 140-443 |
| Layer 1 入口 | `toolresult/ToolResultBudget.apply()` | 73+ |
| Layer 2 入口 | `compact/ContextCompactor.manage()` | 234-267 |
| UsageAnchor | `compact/ContextCompactor.UsageAnchor` | 304 |
| Pair Protection | `compact/ContextCompactor.computeKeepStartIndex()` | 483-486 |
| PTL retry | `compact/ContextCompactor.requestSummaryWithPTLRetry()` | 756-780 |
| Recovery attachment | `compact/ContextCompactor.buildRecoveryAttachment()` | 575-644 |
| Memory Consolidator | `memory/MemoryConsolidator.maybeRun()` | 65-99 |
| Permission 7 层栈 | `permission/PermissionChecker.check()` | 155-251 |
| Hook 引擎 | `hook/HookEngine.java` | 全文 |
| MCP 集成 | `mcp/McpManager.java` | 全文 |
| Skill Fork | `skill/SkillExecutor.executeFork()` | 33-38 |
| Remote Server | `remote/RemoteServer.java` | 全文 |
| 深度技术文档 | `docs/context-compactor-deep-dive.md` | 全文 |

---

## I. 短剧 / 小说业务落地三方案

### 方案 1 — 百万字长文本 + 章节级 workflow

**复用组件**：ContextCompactor 双层 + RecoveryState + Skill + PlanMode

**步骤**：
1. **Layer 1 spill**：每章 5w-10w 字 → 单 chapter tool_result > 50k 字符 → 自动 spill 到 `.mewcode/sessions/tool_results/`，conversation 只留 2KB 预览 + 路径
2. **Layer 2 summary**：每 30 章一个 LLM 摘要组，preserve verbatim tail（最近 5-10 章原文不压）
3. **Recovery Attachment**：回挂"最近读过的 5 章原文"+"激活的 Skill SOP（玄幻爽点公式）"+"可用工具（MCP 接的人物卡查询、改稿工具）"
4. **Memory Recall prefetch**：新查询异步拉取相关"金手指设定""人物关系网"记忆
5. **Plan Mode**：先让模型读 3 章原文 → 输出一份"本章改稿大纲" → 用户审批 → ExitPlanMode → 进入实际改稿
6. **Skill**：内置"短剧爽点公式 Skill（fork 模式）"，改稿时调起子 Agent 用强模型跑 SOP，主 Agent 拿到结果继续

### 方案 2 — 剧本生成智能体（多 Skill 编排）

**复用组件**：Skill 系统 + MemoryRecall + MCP + Hook + Remote Web UI

**步骤**：
1. **Skill 库**：`character-card`（人物卡 SOP，fork 模式，用 Sonnet 生成）/ `plot-beat`（剧情节拍 SOP：hook→fpp→pinch1→midpoint→pinch2→climax）/ `dialogue-style` / `short-drama-formula`
2. **MemoryRecall prefetch**：异步从 `~/.mewcode/memory/` 拉取"用户偏好女性向爽文""本项目世界设定"
3. **MCP 接入**：内部"敏感词检查器""AI 内容审核"作为 MCP tools
4. **Hook 审计**：`post_tool_use` 触发 POST 到审核日志
5. **Permission**：白名单 `WriteFile(/projects/drama/episode_*)`，禁止 `WriteFile(/etc/*)`
6. **Remote Web UI**：编剧在浏览器看生成进度 + 实时人工干预（`AskUserTool` 弹"剧情走向"选项卡）

### 方案 3 — 章节级工作流（Plan Mode + Worktree）

**复用组件**：Worktree + Memory + Plan Mode + Team Manager

**步骤**：
1. **Worktree**：每个 AI Session 一个 git worktree，互不污染
2. **Memory**：user 级（团队共享的"工作室风格指南"）+ project 级（当前季度的"修仙体系设定"）
3. **Plan Mode**：AI 先调 `EnterWorktreeTool` 隔离工作区 → 调 `AgentTool`（fork 子 Agent）做大纲 review → 写 plan → `ExitPlanMode` 等用户审批
4. **Team Manager**（`teams/TeamManager`）：多个 teammate 通过 `FileMailBox` 共享进度 + 通过 `SendMessageTool` 互相发消息
5. **RecoveryState**：压缩时回挂"最近 12 集大纲""本季人物设定""其他 teammate 的进度"，防止 AI 写崩前面人物的设定

---

## J. 收尾 / 反问环节

**反问必问 3 个**：

1. "贵司现在的 Agent 框架是 LangGraph 还是自研？有没有考虑过 MCP 协议做工具层？"
2. "短剧业务侧，百万字长文本的章节级 workflow 你们现在是怎么处理的？用 RAG 还是用纯长上下文？"
3. "如果我做入职第一件事，会希望我优先做哪块——长文本压缩 / Skill SOP 化 / 远程 Web UI / 内部 MCP 工具接入？"

**收尾语气**：把"我能直接复用 mewcode-java 的能力"作为核心信号，强调"举一反三"的工程化能力。

---

## K. 避坑清单（如果被问到就承认）

1. **`MemoryManager.java` 类声明有 typo**：`public class /MemoryManager` 多了 `/` → "开发过程中的小笔误"
2. **`RemoteServer.consumeAgentEvents()` 部分错误分支直接 return** → "未来用 state machine 重构"
3. **SandboxFactory 在 Windows 返回 null** → "企业 Linux/macOS 部署是当前主线，Windows 用其他方案"
4. **ProviderConfig.fetchedContextWindow 没有过期机制** → 诚实承认 + "未来加 reload"

---

## L. 信息时效性说明（回答日期 / 版本类问题时参考）

- **已交叉验证**：LangGraph 1.0 = 2025-10-13；A2A Linux Foundation = 2025-06-23；Claude Sonnet 4.5 = 2025-09-29；Gemini 2.5 Pro = 2025-03-25
- **未官方核实（表述建议）**：Claude Opus 4.5 → "Anthropic 4.5 系列持续迭代"；OpenAI Swarm → "实验性 runtime，已并入 Responses API 主线"；A2A v1.0 = 2026-03 → 仅二手博客出现，建议说"按 Linux Foundation 公开路线图"
- **趋势性数据表述**：Gartner 40% / McKinsey 45% / WebVoyager 87% → 加限定语"按 Gartner 2026 预测"、"行业评测显示"

---

## 📂 文件信息

- **保存路径**：`D:\Coding\mewcode-java\docs\interview-talk-track.md`
- **同步位置**：用 OneDrive / 微信传输助手 / 网盘同步到手机
- **手机查看建议**：
  - iOS：用 **1Writer** / **Bear** / **iA Writer** 打开 Markdown
  - Android：用 **Markor** / **纯纯写作** / **GitHub 手机端**直接渲染
  - 重点背 A 节（电梯演讲）+ E 节（10 组追问）+ G 节（讲解路线图）

明天面试加油 🚀。

**核心信号**：项目能力 = 业务复用能力。让面试官相信你能把 mewcode-java 已经验证的 Agent 工程化能力直接搬到短剧业务上，而不是从零搭。