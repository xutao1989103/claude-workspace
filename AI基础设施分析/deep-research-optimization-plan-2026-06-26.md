# /deep-research 优化执行计划

> **目标：** 速度从 58min → 15-25min，准确率对标 Parallel Ultra（97%），降低成本
> **原则：** 增量改进，每步可独立测试验证，不破坏现有流程

---

## 一、总览：要改什么

```
当前流程：Scope → pipeline(Search→Dedup→Fetch+Extract) → barrier → Verify → Synthesize → 输出
             5角度     15源      25声明×3票=75调用              1 Agent

优化流程：Scope → pipeline(Search→Dedup→Fetch+Extract) → stream Verify → Cross-check → Synthesize → Critic → Review → 输出
           3-6角度   8-25源    声明分级投票(1-3票)          并行验证        交叉印证      综合      完整性  对抗审查
```

| # | 优化项 | 优先级 | 预期收益 | 改动量 |
|---|--------|--------|---------|--------|
| 1 | 声明分级投票 | P0 | **-40% 验证调用** | 小 |
| 2 | Verifier 增加 WebFetch | P0 | **准确率质变** | 中 |
| 3 | 动态搜索角度 + 可配置深度 | P1 | 灵活性 | 小 |
| 4 | 验证提前终止 | P1 | -20% 时间 | 中 |
| 5 | 声明交叉印证 | P1 | 置信度提升 | 中 |
| 6 | 综合对抗审查 | P2 | 消除综合幻觉 | 小 |
| 7 | Completeness Critic | P2 | 报告完整性质变 | 中 |

---

## 二、P0：声明分级投票 + Verifier WebFetch

### 2.1 背景

当前每条声明一律 3 票验证（`VOTES_PER_CLAIM=3`）。但不同来源和重要性的声明，验证需求完全不同：

- **核心声明 + 一手来源**（如 SEC Filing 中的数字）：来源可信，1 票确认即可
- **核心声明 + 博客来源**：需要 3 票严格验证
- **边缘声明**：可以跳过验证，仅标注来源

### 2.2 代码改动

#### a) 新增常量

```js
// 替换固定的 VOTES_PER_CLAIM
const VOTE_CONFIG = {
  central:   { primary: 1, secondary: 2, blog: 3, forum: 3, unreliable: 3 },
  supporting:{ primary: 1, secondary: 2, blog: 2, forum: 3, unreliable: 3 },
  tangential:{ primary: 0, secondary: 1, blog: 1, forum: 2, unreliable: 2 },
}
// 0 票 = 跳过验证，仅标注来源
```

#### b) 修改验证循环

```js
// 当前（简化）：
rankedClaims.forEach(claim => {
  parallel(Array(VOTES_PER_CLAIM).fill().map(() => verify(claim)))
})

// 优化后：
rankedClaims.forEach(claim => {
  const votesNeeded = VOTE_CONFIG[claim.importance][claim.sourceQuality]
  if (votesNeeded === 0) {
    // 跳过验证，标记为"来源可信，未验证"
    claim.verdicts = []
    claim.refutedVotes = 0
    claim.survives = true
    claim.skipVerify = true
    return claim
  }
  parallel(Array(votesNeeded).fill().map(() => verify(claim)))
})
```

#### c) Verifier 增加 WebFetch

```js
// 当前 Verifier prompt 只有：
// "WebSearch for contradicting evidence"

// 优化后 prompt 增加：
const VERIFY_PROMPT = (claim, v) =>
  `## Adversarial Claim Verifier

**Claim:** "${claim.claim}"
**Source:** ${claim.sourceUrl}

## Step 1: WebSearch for contradicting evidence
## Step 2: If you find a contradicting source, WebFetch it to read the full article
## Step 3: Compare the fetched article against the original claim's supporting quote
## Step 4: Only then decide refuted=true or false

**CRITICAL: Do NOT refute based on search snippets alone. Read the actual source.**`
```

> 注意：这一步需要确认 Verifier agent 是否有 WebFetch 工具权限。Workflow agents 默认应该有 `WebFetch` + `WebSearch`。如果没有，需要在 workflow 的 agent 调用中显式声明。

### 2.3 预期效果

| 场景 | 当前 | 优化后 |
|------|------|--------|
| 25 条声明，其中 8 条核心一手来源 | 25×3=75 调用 | 8×1 + 12×2 + 5×3 = 47 调用 (**-37%**) |
| 准确率（验证深度） | 搜摘要就判断 | 读原文再判断 |

---

## 三、P1：动态搜索角度 + 可配置深度

### 3.1 代码改动

#### a) 修改 SCOPE_SCHEMA，增加复杂度判断

```js
const SCOPE_SCHEMA = {
  type: "object", required: ["question", "angles", "summary", "complexity"],
  properties: {
    question: { type: "string" },
    summary: { type: "string" },
    complexity: { enum: ["simple", "moderate", "complex"] },
    // simple: 事实查询（单一公司财报、产品发布）
    // moderate: 比较分析（多公司对比、行业趋势）
    // complex: 跨领域研究（选股策略、产业链全景）
    angles: { type: "array", minItems: 2, maxItems: 6, items: { /* 不变 */ } },
  },
}
```

#### b) 新增 --fast / --thorough 模式

```js
// 从 args 或环境变量读取模式
const MODE = (typeof args === 'object' && args.mode) || 'normal'
// Workflow({name:'deep-research', args:{question:'...', mode:'fast'}})

const PRESETS = {
  fast:      { FETCH: 8,  MAX_CLAIMS: 12, VOTE_OVERRIDE: 2, CRITIC: false, REVIEW: false },
  normal:    { FETCH: 15, MAX_CLAIMS: 25, VOTE_OVERRIDE: null, CRITIC: false, REVIEW: false },
  thorough:  { FETCH: 25, MAX_CLAIMS: 40, VOTE_OVERRIDE: 5, CRITIC: true, REVIEW: true },
}

const CONFIG = PRESETS[MODE] || PRESETS.normal
const MAX_FETCH = CONFIG.FETCH
const MAX_VERIFY_CLAIMS = CONFIG.MAX_CLAIMS
```

#### c) 搜索角度数随复杂度自适应

```js
const ANGLE_COUNT = { simple: 3, moderate: 4, complex: 5 }
// scope agent 生成 angles 时，根据 complexity 控制数量
```

### 3.2 预期效果

| 模式 | 时间 | Agent 调用 | 适用场景 |
|------|------|-----------|---------|
| `--fast` | ~12 min | ~35 | 日常跟踪、事实查询 |
| `--normal` | ~25 min | ~65 | 标准深度研究（默认） |
| `--thorough` | ~90 min | ~200 | 完整学术级研究 |

---

## 四、P1：验证提前终止

### 4.1 逻辑

```
验证过程中动态判断：
├── 前 N 条核心声明全部通过（survive）→ 提升对来源质量的信任
│   → 后续同来源的支撑声明减少投票数
├── 连续 5 条声明 0 票反对 → 认为"来源生态健康"
│   → 后续边缘声明跳过验证
└── 出现 2 条以上核心声明被杀死 → 触发"来源生态警报"
    → 后续声明增加投票数
```

### 4.2 代码改动

```js
// 在 verify 循环中加入状态追踪
let trustState = { healthySources: 0, killedClaims: 0, consecutivePass: 0 }

rankedClaims.forEach(claim => {
  // 动态调整投票数
  let votes = VOTE_CONFIG[claim.importance][claim.sourceQuality]
  if (trustState.consecutivePass >= 5 && claim.importance === 'tangential') {
    votes = 0  // 跳过
    log("Trust established, skipping tangential claim: " + claim.claim.slice(0,40))
  }
  if (trustState.killedClaims >= 3) {
    votes = Math.min(votes + 1, 5)  // 来源不可信，加强审查
  }
  // ... 验证 ...
  // 更新状态
  if (claim.survives) trustState.consecutivePass++
  else { trustState.killedClaims++; trustState.consecutivePass = 0 }
})
```

---

## 五、P1：声明交叉印证

### 5.1 逻辑

在验证完成后、综合前，新增一个轻量步骤：检测语义相似的声明，如果多个来源独立确认同一事实，提升置信度。

### 5.2 代码改动

```js
// 在 Verify 完成后，Synthesize 之前
phase("Cross-check")

// 不需要 agent，用简单算法做语义去重
const crossChecked = [] 
const seen = new Set()

confirmed.forEach(claim => {
  // 寻找语义相似的声明（基于关键词重叠或 embedding）
  const similar = confirmed.filter(c => 
    c !== claim && 
    c.sourceUrl !== claim.sourceUrl &&
    keywordOverlap(c.claim, claim.claim) > 0.6
  )
  
  if (similar.length >= 2) {
    claim.corroborated = true
    claim.corroborationCount = similar.length + 1
    claim.confidence = 'high'
  } else if (similar.length === 1) {
    claim.corroborated = true
    claim.corroborationCount = 2
    claim.confidence = 'medium'
  } else {
    claim.corroborated = false
    claim.corroborationCount = 1
    claim.confidence = 'low'
  }
})

// 简单关键词重叠（不需要 NLP）
function keywordOverlap(a, b) {
  const wordsA = new Set(a.toLowerCase().split(/\s+/).filter(w => w.length > 3))
  const wordsB = new Set(b.toLowerCase().split(/\s+/).filter(w => w.length > 3))
  const intersection = [...wordsA].filter(w => wordsB.has(w)).length
  return intersection / Math.min(wordsA.size, wordsB.size)
}
```

---

## 六、P2：综合对抗审查

### 6.1 逻辑

Synthesis agent 在合并声明时可能引入原始声明中没有的内容（幻觉）。需要一个独立的 Reviewer agent 做对抗审查。

### 6.2 代码改动

```js
phase("Review")

const reviewSchema = {
  type: "object", required: ["passed", "issues"],
  properties: {
    passed: { type: "boolean" },
    issues: { type: "array", items: {
      type: "object", required: ["severity", "finding", "location"],
      properties: {
        severity: { enum: ["critical", "major", "minor"] },
        finding: { type: "string" },
        location: { type: "string" },
      }
    }},
  }
}

const review = await agent(
  `## Adversarial Report Reviewer

Review this synthesis report for:
1. **Hallucination**: Does the report contain claims NOT present in the verified source claims?
2. **Confidence downgrade**: Are any low-confidence claims presented as certain?
3. **Distortion**: Are any merged claims twisted from their original meaning?
4. **Citation accuracy**: Does every factual claim have a cited source?

## Verified Claims (ground truth)
${confirmed.map((c,i) => `${i}. "${c.claim}" [${c.confidence}] — ${c.sourceUrl}`).join('\n')}

## Report to Review
${draftReport}

Return passed: true ONLY if zero critical issues found.`,
  { label: "review", schema: reviewSchema }
)

if (review && !review.passed) {
  log("Review found " + review.issues.length + " issues — regenerating")
  // 把检查结果送回 synthesize，重新生成
  // 或者手工标记问题让 synthesize 修正
}
```

---

## 七、P2：Completeness Critic

### 7.1 逻辑

报告完成后，一个独立的 Critic agent 审视："还有什么遗漏？"

### 7.2 代码改动

```js
phase("Critic")

const critic = await agent(
  `## Completeness Critic

Review this research report and ask: "WHAT IS MISSING?"

Checklist:
1. **Angle coverage**: Did we cover ALL search angles from the scope?
2. **Source diversity**: Any source type missing? (academic? primary? contrarian?)
3. **Counter-arguments**: Did we address the strongest counter-argument?
4. **Time sensitivity**: Any data that needs updating?
5. **Quantitative gaps**: Any claims that should have numbers but don't?
6. **Geographic balance**: Any regional bias? (US-only vs global)

## Original Search Angles
${scope.angles.map(a => `- ${a.label}: ${a.query}`).join('\n')}

## Report
${finalReport}

If you find gaps, specify EXACTLY what search query would fill each gap.`,
  { label: "critic" }
)

// 如果 critic 发现了缺口 → 追加搜索 → 提取新声明 → 追加验证 → 合并
```

---

## 八、完整的优化后脚本结构

```
Phase 0: Scope
  ├── 输出: question, angles(3-6), complexity(simple/moderate/complex), summary
  └── 根据 complexity 设置 FETCH/MAX_CLAIMS/VOTE 参数

Phase 1: Pipeline (Search → Dedup → Fetch+Extract)  [不变，优化参数]
  └── FETCH 数量从固定的 15 → 动态 8-25

Phase 2: Stream Verify  [重写]
  ├── 声明分级 → 核心 3 票 / 支撑 1-2 票 / 边缘 0-1 票
  ├── Verifier 增加 WebFetch 原文验证
  ├── 提前终止检测
  └── 输出: 每条声明带 survived/refuted/confidence 标记

Phase 3: Cross-check  [新增]
  ├── 声明语义去重 → 多源印证 → 提升置信度
  └── 输出: 声明带 corroborated/corroborationCount

Phase 4: Synthesize  [不变，增强 prompt]
  └── 综合时显式标注 corroborated vs single-source

Phase 5: Review  [新增]
  └── 对抗审查综合报告 → 检测幻觉/歪曲/过度自信

Phase 6: Critic  [新增，仅 --thorough 模式]
  └── 完整性审查 → 如有遗漏 → 追加搜索 → 补充验证 → 重新综合
```

---

## 九、实施步骤

| 步骤 | 内容 | 风险 | 验证方式 |
|------|------|------|---------|
| **1** | 声明分级投票 | 低（纯参数调整） | 跑同一个问题，对比新旧 agent 调用数 |
| **2** | Verifier + WebFetch | 中（prompt 改动） | 手动抽查 5 条声明的验证深度 |
| **3** | 动态复杂度 + --fast/--thorough | 低（新参数） | 分别跑 fast/normal，确认差异 |
| **4** | 验证提前终止 | 中（状态逻辑） | 对比新旧结果，确认无漏杀/误杀 |
| **5** | 声明交叉印证 | 低（纯算法） | 抽查 corroborated 标记是否正确 |
| **6** | 综合对抗审查 | 低（加一个 agent） | 人工看 reviewer 的 issues 是否合理 |
| **7** | Completeness Critic | 中（可能延长总时间） | 仅 --thorough 模式启用 |

建议按顺序实施，每步完成后测试一个已知问题（如"美光最新财报怎么样"），对比新旧结果后再进入下一步。

---

## 十、风险提示

1. **Verifier + WebFetch 会增加单次验证的时间。** 每个 verifier 多 1 次 WebFetch 调用（~3-5 秒），但大幅减少"基于搜索摘要误判"的概率。权衡：准确率 > 速度。

2. **声明分级投票可能导致低质量声明的漏判。** 边缘声明被跳过验证 → 综合时依赖它们 → 报告掺水。缓解：综合阶段标注每个 finding 的 "最低置信度声明来源"。

3. **Completeness Critic 可能无限循环。** Critic 说"缺 X"→ 补充 → Critic 说"缺 Y"→ 补充 → …。缓解：限制最多 2 轮补充，或在 `--thorough` 模式才启用。

4. **动态搜索角度可能漏掉关键角度。** Scope agent 误判问题为"simple"→ 只搜 3 个角度 → 错过重要维度。缓解：Scope agent 的 prompt 增加"宁可高估复杂度"的指示。
