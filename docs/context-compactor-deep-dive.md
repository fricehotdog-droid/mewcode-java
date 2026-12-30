# ContextCompactor 模块技术深挖（面试讲稿版）

> 面向"短剧/小说侧 AI Agent 系统工程师"面试场景，把 `com.mewcode.compact.ContextCompactor` + `RecoveryState` + `ToolResultBudget` 三件套讲清楚。
>
> 配套源码：`src/main/java/com/mewcode/compact/ContextCompactor.java`、`src/main/java/com/mewcode/compact/RecoveryState.java`、`src/main/java/com/mewcode/toolresult/ToolResultBudget.java`。
>
> 文档生成日期：2026-09-17

---

## 0. 一句话定位（开场白）

> "我们的上下文压缩是两层架构：Layer 1 做工具结果溢写（不等压缩就先腾空间），Layer 2 做 LLM 摘要（保留近期 verbatim 尾部，丢掉旧前缀）。整条链路有四个关键设计：用 API 真实 usage 锚定估算、用 PTL retry 防止摘要请求自身爆窗、用 pair-protection 防止 tool_use↔tool_result 断配、用 recovery attachment 防止模型压缩后失忆。这套设计在我们短剧这种 100w 字长文本场景里跑得很稳。"

---

## 1. 整体架构图（面试时可手绘）

```
                      ┌─────────────────────────────────────────────┐
                      │            Agent 主循环 (agentLoop)          │
                      └─────────────────────────────────────────────┘
                                       │
        ┌──────────────────────────────┼────────────────────────────────┐
        ▼                              ▼                                ▼
 ┌──────────────┐               ┌──────────────┐                ┌──────────────┐
 │  Layer 1     │               │   估算 token  │                │   Layer 2    │
 │  ToolResult  │  ─ in-place ─▶│   current     │ ─ 阈值判断 ──▶ │  autoCompact │
 │  Budget      │               │   Tokens()    │                │  (LLM 摘要)  │
 │  (就地裁剪)   │               │               │                │              │
 └──────────────┘               └──────────────┘                └──────────────┘
        │                                                              │
        │                                                              ▼
        │                                                  ┌──────────────────────┐
        │                                                  │ Recovery Attachment  │
        │                                                  │  (文件 + Skill 快照)  │
        │                                                  └──────────────────────┘
        │                                                              │
        ▼                                                              ▼
  ┌─────────────────────────────────────────────────────────────────────────────┐
  │                    替换 conv → 重新走 stream 循环                           │
  └─────────────────────────────────────────────────────────────────────────────┘
```

两个核心不变量：
1. **Layer 1 先于 Layer 2**：先把"已经能省的"省了，避免把本来能 spill 的内容也送进 LLM 摘要（浪费 token）。
2. **Layer 2 不破坏最近上下文**：永远保留 verbatim tail（10k–40k tokens）+ Recovery 快照，模型不会被"丢进真空"。

---

## 2. Layer 1：ToolResultBudget（工具结果溢写）

### 2.1 触发阈值（常量在 `ToolResultBudget.java`）

```java
SINGLE_RESULT_LIMIT      = 50_000   // 单条 tool result 字符数上限
MESSAGE_AGGREGATE_LIMIT  = 200_000  // 同一条 user message 内所有 tool_result 总字符数上限
```

### 2.2 双 Pass 裁剪策略（`apply()` 方法）

**Pass 1：单条超限 spill**
- 遍历每条 `ToolResultBlock`，长度 > 50k 直接 spill 到 `<sessionDir>/tool_results/<toolUseId>`。
- 在 conversation 里替换为 preview 字符串：
  ```
  <persisted-output>
  输出太大（xxKB），完整内容已保存到：
  /path/to/.mewcode/session/tool_results/toolu_xxx

  预览（前 2KB）：
  ...
  </persisted-output>
  ```
- 关键：**就地修改 conv**（Design A），不重建 ConversationManager，保证 prompt-cache prefix 稳定。

**Pass 2：聚合超限 spill**
- 把 Pass 1 没处理的结果按长度倒序排，从最大的开始 spill，直到 total ≤ 200k。
- 这一步是兜底：单个 tool result 不超 50k，但模型一口气调了 10 个 ReadFile，总量爆掉。

### 2.3 幂等性与缓存友好性（重点讲）

- `ContentReplacementState` 记录每个 tool_use_id 的"决策结果"（seenIds + replacements）。
- **第二次进来同一个 tool_use_id** → 直接重放上次的 preview 字符串，**不再做 I/O**。
- 这一点的收益：Anthropic prompt cache 按前缀字节匹配，如果每次裁剪出来的 preview 字符串都不一样，cache 就废了；幂等保证 cache hit。

### 2.4 spill readback 保护（`isSpillReadback()`）

- 如果工具调用本身是 `ReadFile` 且 `file_path` 落在 `.mewcode/session/tool_results/` 目录下 → **不裁剪**。
- 原因：模型刚刚"读回来"自己 spill 的内容，再 spill 一次会变成死循环/空内容。

### 2.5 失败兜底

- spill 写盘失败（IO 异常）→ `state.seenIds().add(id)` 把这条冻结为"已见但未替换"，下次重试。
- 不会因为一次写盘失败就让整个 conv 报错。

### 2.6 面试话术

> "我们的 Layer 1 不是简单截断，是 spill + preview + 幂等决策记录三件套。Spill 把超长结果落盘，preview 给模型一个 2KB 摘要+路径让模型能继续往下走，幂等决策记录保证 cache prefix 稳定。这在 Claude 的 prompt cache 模型下是必须的——你不能让同一个 tool_use_id 每次生成出来的占位符都不一样。"

---

## 3. Layer 2：ContextCompactor.autoCompact（LLM 摘要）

### 3.1 触发决策（`manage()` 方法）

```java
// 三条触发线
if (tokens < effectiveWindow − AUTO_COMPACT_SAFETY_MARGIN) return "";  // 软触发线（13k）
if (tokens >= effectiveWindow − MANUAL_COMPACT_SAFETY_MARGIN) forceCompact();  // 硬触发线（3k）
// 否则尝试 autoCompact()
```

`effectiveWindow = contextWindow − min(maxOutput, SUMMARY_OUTPUT_RESERVE)`，预留摘要输出本身的空间。

### 3.2 token 估算：UsageAnchor + 字符估算双轨

```java
public static int currentTokens(List<Message> messages, UsageAnchor anchor) {
    if (anchor == null || anchor.anchorCount() > messages.size()) {
        return estimateTokens(messages);  // cold start 兜底
    }
    List<Message> appended = messages.subList(anchor.anchorCount(), messages.size());
    return anchor.baselineTokens() + estimateTokens(appended);
}
```

**关键设计**：每次 stream 结束后，API 返回 `input + cacheRead + cacheCreation + output` 四个数字之和作为 baseline，叠加后续增量估算。

**为什么这样设计**：
- 纯字符估算会**严重漂移**：cache 命中时 API 报告的 input 远小于真实字符估算，估算会让模型以为"快爆了"提前压缩。
- UsageAnchor 把真实 usage 当起点，后续增量只估算新增消息，cache hit 的便宜就被精准算到了。

**冷启动处理**：第一次 stream 还没回来时 anchor=null，回退到字符估算（legacy 行为）。

### 3.3 messagesToKeep 选择（`computeKeepStartIndex()`）

从尾部往头部走，累计 token，满足任一条件就停：

| 常量 | 值 | 含义 |
|------|------|------|
| `KEEP_RECENT_TOKENS` | 10,000 | 至少保留这么多 token 的原文 |
| `MIN_KEEP_MESSAGES` | 5 | 至少保留这么多条消息 |
| `KEEP_MAX_TOKENS` | 40,000 | 保留尾部的硬上限（防止把整个对话都留下） |

### 3.4 Pair Protection（配对保护）—— **必讲亮点**

```java
while (keepStart > 0 && isToolResultMessage(messages.get(keepStart))) {
    keepStart--;
}
```

**问题场景**：keepStart 落在 "user message containing only tool_result blocks" 上 → 摘要后这个 user 消息被保留，但它的 assistant tool_use 已经在摘要里被吃掉 → API 报 tool_use/tool_result mismatch。

**解法**：遇到这种 user message 就再往回退一格，把对应的 assistant turn 也带进 keep 窗口。

### 3.5 PTL Retry（Prompt-Too-Long 重试）—— **必讲亮点**

摘要请求本身也可能爆窗（要摘要的内容太多）。`requestSummaryWithPTLRetry()` 处理：

1. 调 LLM 生成摘要 → 抛 `context_length` 异常。
2. 触发 PTL retry：按 API 轮次从最老开始丢一轮，每轮最多丢 1/5 摘要 token。
3. 最多重试 3 次（`MAX_PTL_RETRIES = 3`）。
4. 丢之前会插入 marker：
   ```
   [user]: [earlier conversation truncated for compaction retry]
   ```
   告诉 LLM "前面有内容被我主动丢了"。

**groupMessagesByAPIRound 的关键**：按 API 轮次分组——"assistant + tool_use + tool_result" 是一组，不能拆开丢。

### 3.6 Summary System Prompt 设计

```java
SUMMARY_SYSTEM_PROMPT = """
  ... (9 段固定结构: Primary Request / Tech Concepts / Files / Errors /
       Problem Solving / User Messages / Pending Tasks / Current Work / Next Step)
"""
```

**关键点**：要求 LLM 先输出 `<analysis>` 思考块、再输出 `<summary>`。`formatCompactSummary()` 会从原文里抽取 `<summary>...</summary>` 中间的内容。

**这套 prompt 是 Claude Code 同款结构**（Primary Request / Pending Tasks / Current Work / Next Step），专门为"让模型能继续接上工作"设计。

### 3.7 Compact Boundary 持久化（resume 能力）

```java
if (workDir != null && !workDir.isBlank() && sessionId != null && !sessionId.isBlank()) {
    SessionManager.saveCompactBoundary(workDir, sessionId, summaryText, keepRecords);
}
```

**为什么重要**：进程崩溃/用户关闭后能恢复——下次 resume 时，从 `compact_boundary` 直接还原"摘要 + kept tail"，不用重新摘要整个 transcript（原 transcript 还在 jsonl 里但不会被 replay）。

子 Agent / 一次性调用传 null → 不写 boundary（设计上区分主 Agent vs sub-agent）。

---

## 4. Recovery Attachment（压缩后防止失忆）

### 4.1 三段式重建上下文

`buildRecoveryAttachment()` 输出四个 section：

```
## Recently read files
（最近读过的 5 个文件，每个最多 5k token，附时间戳）

## Active skills
（最近调用的 Skill SOP，总预算 25k token，每个 5k token 上限）

## Available tools
（当前可用工具的 name + description 列表）

## Note
Everything above the divider is reconstructed context. ...
```

### 4.2 RecoveryState 的并发设计

```java
private final Object lock = new Object();
private final Map<String, FileReadRecord> files = new HashMap<>();
private final Map<String, SkillInvocationRecord> skills = new HashMap<>();
```

**线程安全**：用 synchronized 保护 map。因为 `StreamingExecutor` 是 virtual thread 并发执行的，ReadFile 工具回调可能在多个线程里同时触发 `recordFileRead`。

**写入策略**：同名 file/skill 后写覆盖前写（保留最新一次），不是累加。

**snapshotFiles(5)**：返回时间倒序前 5 个——模型最关心的永远是"我最近刚看过的"。

### 4.3 关键设计：snapshot 是从**磁盘重读**而非缓存

```java
// StreamingExecutor.snapshotForRecovery()
String content = Files.readString(Path.of(path));
recoveryState.recordFileRead(path, content);
```

不直接用工具返回的字符串，而是重读磁盘。**好处**：和工具格式化逻辑（行号前缀等）解耦，recovery 时给模型的永远是"原始文件内容"。

### 4.4 面试话术

> "很多团队的压缩方案都是摘要完就完了，模型下次不知道自己刚才读过哪个文件、调过哪个 skill。我们的 RecoveryState 把这些'工作上下文'在压缩时显式保存到摘要消息里——模型醒来第一眼就能看到'你刚才读过 X、Y、Z 文件，你正在用 Skill A'。这在长流程任务里是质变。"

---

## 5. 估算与触发线的数值直觉

面试官常问："为什么是 13k 和 3k 这两个 magic number？"

| 常量 | 值 | 解释 |
|------|------|------|
| `SUMMARY_OUTPUT_RESERVE` | 20,000 | 摘要请求本身可能要输出 20k token（9 段详细结构），prefill 算一下预留 |
| `AUTO_COMPACT_SAFETY_MARGIN` | 13,000 | 软触发线——已用 < effectiveWindow − 13k 就不压缩，给"对话自然增长"留空间 |
| `MANUAL_COMPACT_SAFETY_MARGIN` | 3,000 | 硬触发线——已用 ≥ effectiveWindow − 3k 强制压缩，不等下次 LLM 调用失败 |
| `KEEP_RECENT_TOKENS` | 10,000 | 摘要后至少保留 10k token verbatim，太少模型会失忆 |
| `KEEP_MAX_TOKENS` | 40,000 | 保留上限，否则压缩没意义 |
| `RECOVERY_FILE_LIMIT` | 5 | 最多回挂 5 个文件，超了截断 |
| `RECOVERY_SKILLS_BUDGET` | 25,000 | Skill 总预算 |
| `MAX_PTL_RETRIES` | 3 | 摘要请求本身爆窗最多重试 3 次 |

**soft + hard 双层触发的意义**：
- soft 触发让"提前规划"成为可能——可以在工具调用间隙早早开始压缩。
- hard 触发是保险——万一下一次 stream 之前预估失准，也不会真的把对话喂爆。

---

## 6. 电路熔断（AutoCompactTrackingState）

```java
public static class AutoCompactTrackingState {
    private int consecutiveFailures;
    public boolean isTripped() { return consecutiveFailures >= 3; }
}
```

**设计**：连续 3 次 autoCompact 失败（LLM 摘要 API 异常），直接停手，不再触发自动压缩。

**为什么需要**：
- LLM 摘要 API 挂了/超时 → 重试 3 次都失败 → 此时再触发只会浪费 latency 拖垮主循环。
- Trip 之后让 stream 自然失败，让上层（Agent 主循环）走"context too long"分支，那边还有 `contextRetries < 3` 的兜底（手动触发 forceCompact）。

**重置时机**：autoCompact 成功一次就 reset。

---

## 7. 与 Claude Code / Anthropic 生态的对齐

我们的设计与 Claude Code 高度对齐，方便面试时横向对比：

| 设计点 | mewcode | Claude Code |
|--------|---------|-------------|
| 两层压缩 | ✅ Layer 1 spill + Layer 2 摘要 | ✅ |
| messagesToKeep tail 保留 | ✅ 10k–40k tokens | ✅ |
| Pair protection | ✅ keepStart 回退 | ✅ |
| PTL retry | ✅ 3 次轮次丢弃 | ✅ |
| Recovery attachment | ✅ file + skill + tools | ✅ |
| Compact boundary 持久化 | ✅ session jsonl | ✅ |
| Token 锚定 | ✅ UsageAnchor | 类似 |

**可以这样讲**："我们的压缩策略不是凭空设计的——是把 Claude Code 那套已经被工业验证过的方案翻译成了 Java 21 + virtual thread 的实现，同时针对我们的 Agent loop 做了工程化封装（circuit breaker、幂等决策、并发安全）。"

---

## 8. 与短剧/小说侧业务的映射（杀手锏）

### 8.1 100w 字小说原文怎么放进 Agent？

- **不要全塞**：Layer 1 先把单章超长结果 spill，留下 2KB preview + 路径。
- **分层**：人物卡/世界观/大纲索引化（做成 MCP 工具），最近 1–2 章原文进上下文，历史章节摘要化。
- **Pair protection 保证**：剧本"第 12 集大纲 + AI 改稿" 这种 assistant + tool_result 配对永远不会被拆散。

### 8.2 跨集创作不漂移

- **RecoveryState** 沉淀"本季人物设定""已用爽点公式"，压缩后自动回挂，模型不会"忘"。
- **Skill 系统**：玄幻打脸节奏 / 都市情感结构 / 短剧爽点公式做成 Skill，Recovery 时主动回挂。

### 8.3 失败恢复（崩溃后继续写）

- `saveCompactBoundary` 让 session 崩溃后 resume 时不用从头摘要。
- 子 Agent 不写 boundary，避免污染主 session。

---

## 9. 高频面试追问与推荐回答

### Q1: "压缩会丢信息怎么办？"

> 三层保障：
> 1. **verbatim tail**——最近 10–40k token 原文不压。
> 2. **recovery attachment**——最近读过的 5 个文件 + Skill SOP 显式回挂。
> 3. **session jsonl**——原文其实还在磁盘上，模型如果真不确定，可以用 ReadFile 工具读 `compact_boundary` 提示里给它的路径。
>
> 此外用户消息系统级 reminder 里会显式告诉模型："如果你需要压缩前的具体细节（代码片段、报错信息等），请用 ReadFile 读取完整会话记录"。

### Q2: "token 估算准吗？"

> 字符估算（除以 3.5）只是 fallback；正式方案是 UsageAnchor——API 真实返回 input + cacheRead + cacheCreation + output 当 baseline，后面叠加增量估算。cache hit 时不会因为"字符看起来很多"误判为爆窗。

### Q3: "为什么是两层而不是只做一次 LLM 摘要？"

> 成本/延迟。单条 tool result 50k+ 字符很常见，全送进 LLM 摘要会让 prompt 直接爆。Layer 1 用 spill + preview 把"已经能省的"先省了，Layer 2 只摘要"必须 LLM 才知道怎么压"的语义内容。一次 LLM 摘要调用 ~3-10 秒，省一次就省一次。

### Q4: "压缩并发安全吗？Agent 在压缩的同时还在 stream 怎么办？"

> 压缩在主循环里同步执行——`manage()` 返回之前不会继续下一轮 stream。RecoveryState 用 synchronized 保护并发读写（virtual thread 工具回调可能多线程触发）。Layer 1 用幂等决策记录保证重放安全。

### Q5: "怎么验证压缩真的没丢东西？"

> 三层验证：
> 1. **单元测试**：`ContextCompactorTest` 覆盖 keepStartIndex / Pair Protection / PTL retry / recovery attachment。
> 2. **集成测试**：`RecoveryAttachmentTest` 验证"压缩 → 恢复 → 工具仍可调用"。
> 3. **trace 对比**：session jsonl 里保留 `compact_boundary` 记录，可以离线 diff 压缩前后 diff。

---

## 10. 一段 5 分钟讲稿（面试用）

> "我们的 ContextCompactor 是个两层架构。Layer 1 是 `ToolResultBudget`，它做的事情很简单：单条 tool result 超 50k 字符就 spill 到磁盘，在 conversation 里替换成 2KB 的 preview + 文件路径。这一步的核心不只是省 token，是幂等——我们对每个 tool_use_id 做了决策记录，下次同一 id 直接重放 preview，保证 Anthropic prompt cache 的前缀稳定。
>
> Layer 2 是 LLM 摘要，触发阈值是 effectiveWindow − 13k（软）和 effectiveWindow − 3k（硬）。这里有个关键设计：我们的 token 估算不是纯字符，是 UsageAnchor——API 每次返回的真实 input + cacheRead + cacheCreation + output 拿来当 baseline，后面增量才用字符估算。这样 cache hit 不会被误判。
>
> 摘要的时候我们做四件事：第一，按 messagesToKeep 选保留窗口，从尾部走，凑够 10k–40k token 原文不压。第二，pair protection——遇到只带 tool_result 的 user message 就往回退一格，把对应的 assistant turn 一起带进来，不然 API 会报 tool_use / tool_result 不配对。第三，PTL retry——摘要请求本身爆窗时，按 API 轮次丢最老的几组，最多 3 次。第四，recovery attachment——把最近读过的 5 个文件、最近调用的 Skill SOP、可用工具列表回挂到摘要消息里。
>
> 这套设计在我们这种长文本业务（短剧 100w 字小说）下特别重要——压缩不能让模型失忆，pair 不能断，cache 不能废。"

---

## 11. 代码地图速查

| 关注点 | 文件 / 方法 |
|--------|-------------|
| Layer 1 入口 | `ToolResultBudget.apply()` |
| Layer 1 spill 物理写盘 | `ToolResultBudget.spillAndPreview()` |
| Layer 1 幂等决策 | `ToolResultBudget.apply()` + `ContentReplacementState` |
| Layer 1 spill readback 保护 | `ToolResultBudget.isSpillReadback()` |
| Layer 2 入口 | `ContextCompactor.manage()` |
| Layer 2 触发阈值 | `ContextCompactor.computeCompactThreshold()` |
| token 估算 | `ContextCompactor.currentTokens()` + `estimateTokens()` |
| UsageAnchor record | `Agent.java` 流结束后 `new UsageAnchor(baseline, conv.size())` |
| 保留窗口选择 | `ContextCompactor.computeKeepStartIndex()` |
| Pair Protection | `ContextCompactor.computeKeepStartIndex()` 末尾 while 循环 |
| PTL retry | `ContextCompactor.requestSummaryWithPTLRetry()` + `truncateHeadForPTL()` |
| Group by API round | `ContextCompactor.groupMessagesByAPIRound()` |
| Summary prompt | `ContextCompactor.SUMMARY_SYSTEM_PROMPT` 常量 |
| Summary 输出抽取 | `ContextCompactor.formatCompactSummary()` |
| Compact boundary 持久化 | `SessionManager.saveCompactBoundary()` |
| Recovery attachment 渲染 | `ContextCompactor.buildRecoveryAttachment()` |
| Recovery 状态记录 | `RecoveryState.recordFileRead()` + `recordSkillInvocation()` |
| Recovery 数据来源 | `StreamingExecutor.snapshotForRecovery()`（磁盘重读） |
| Circuit breaker | `ContextCompactor.AutoCompactTrackingState` |

---

## 12. 进一步可以聊的延伸方向

1. **Adaptive threshold**：根据历史压缩后还能跑多少轮，动态调整 AUTO_COMPACT_SAFETY_MARGIN。
2. **Hierarchical summary**：超过 1M token 的会话可以做"分段摘要 → 摘要再摘要"，避免单次摘要窗口不够。
3. **Semantic diff**：用 embedding 比对压缩前后相似度，量化"丢了多少信息"。
4. **Compression-aware tool design**：让工具返回结构化数据（JSON / AST）而非纯文本，减少 Layer 1 spill 频率。
5. **Multi-tier memory**：当前是 in-memory recovery state + 磁盘 session。生产环境可以接 Redis / PG 做跨 session 记忆。

---

> **文档版本**：v1.0
> **适用对象**：明天面试"AI Agent 应用工程师 / LLM 工作流工程师"
> **业务背景**：短剧/小说侧 AI 工作流
