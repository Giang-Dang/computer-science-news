# Grounded Skill Synthesis from Code at Scale for Agentic Intelligence

**ArXiv ID:** [2609.05571](https://arxiv.org/abs/2609.05571)

**Authors:** Yongqi Tong, Pan Wang, Hang Wang, Jianshe Li, Xin Zhang, Jiang-Ming Yang, Wei Wu

**Submission Date:** September 4, 2026

## Executive Summary

Code2Skill introduces an automated, large-scale approach to building skill libraries for LLM agents by systematically mining and verifying implementations from open-source GitHub repositories. Rather than manually authoring skills or learning them through trial-and-error, Code2Skill synthesizes atomic operations, composite workflows, and recurring implementation patterns directly from source code, validates each through source-blind reconstruction, and organizes results into CodeSkillBank—a bank of over 1 million verified skills. When agents retrieve relevant skills during code generation tasks, they improve by 11.7% on average across 72 diverse evaluations, with particularly strong gains on program synthesis benchmarks. The approach demonstrates that scale (1M+ verified skills from 19,769 repositories) and grounding (reconstruction-based verification) are keys to building practical, reusable skill libraries.

## Problem Statement

### Development Automation Challenge

LLM agents solving programming tasks face three bottlenecks:

1. **Skill Scarcity:** Agents rediscover the same algorithmic patterns repeatedly without retaining or reusing learned solutions. Each task requires starting from scratch.

2. **Manual Authoring Does Not Scale:** Hand-crafted skill libraries (like those in LangChain) are limited in scope and coverage. Extending them requires continuous human effort and domain expertise.

3. **Verification and Credibility:** Extracted skills must be trustworthy. Without verification, agents cannot distinguish between correct patterns and common mistakes or anti-patterns. Learning from buggy code is counterproductive.

### Prior Limitations

- **ExpeL (Zhao et al., 2024):** Learns skills from agent trajectories; limited by trajectory diversity and training cost; no verification mechanism
- **Trace2Skill and SkillRL-Bank:** Trajectory-based approaches; do not leverage vast open-source repositories
- **Static skill authoring (LangChain, etc.):** Manual, limited, and slow to update; does not capture domain-specific patterns at scale

## Core Concepts & Theory

### Three-Tier Skill Hierarchy

Code2Skill organizes skills hierarchically by scope and reusability:

```
┌─────────────────────────────────────────────────────────┐
│ Atomic Skills                                           │
│ ├─ Granularity: Single operation within a function     │
│ ├─ Example: "Parse JSON with error handling"           │
│ ├─ Reusability: High (ubiquitous operations)           │
│ └─ Verification: Trivial (one function involved)       │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ Composite Skills                                        │
│ ├─ Granularity: Workflow coordinating 3-5 operations   │
│ ├─ Example: "Async map-reduce pattern for data proc"   │
│ ├─ Reusability: Medium (domain-specific workflows)     │
│ └─ Verification: Moderate (control flow matters)       │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│ Recurring-Pattern Skills                                │
│ ├─ Granularity: Higher-level implementation patterns   │
│ ├─ Example: "Factory pattern for object creation"      │
│ ├─ Reusability: Low (architecture-specific)            │
│ └─ Verification: Hard (many LOC, context-dependent)    │
└─────────────────────────────────────────────────────────┘
```

### Reconstruction-Based Verification

Instead of heuristic scoring, Code2Skill verifies each skill by attempting to regenerate the original implementation from the skill description alone:

```
┌──────────────────────────┐
│ Extract Skill from Code  │
│ (Atomic/Composite/Pattern)
└────────────┬─────────────┘
             │
      ┌──────▼──────┐
      │ Skill Text  │
      └──────┬──────┘
             │
      ┌──────▼──────────────────────────────┐
      │ LLM Reconstruction (Source-Blind)   │
      │ "Generate code matching this skill" │
      └──────┬──────────────────────────────┘
             │
      ┌──────▼──────────────────────────┐
      │ Source-Aware Judge               │
      │ Compare reconstruction to        │
      │ original using semantic          │
      │ similarity + exact match check   │
      └──────┬──────────────────────────┘
             │
      ┌──────▼──────────┐
      │ Accept or       │
      │ Reject Skill    │
      └─────────────────┘
```

**Verification Metrics:**
- **Semantic Similarity:** BERTScore-based alignment between original and reconstructed implementation
- **Syntactic Correctness:** AST-level analysis; do variable names and control flow match?
- **Functional Equivalence:** For atomic skills, execute both and compare output
- **Human Adjudication:** Ambiguous cases routed to human review (reported ~2-3% of extracted skills)

### Skill Representation and Retrieval

Accepted skills are tagged with metadata for efficient retrieval:

```
Skill Record:
{
  "id": "skill_12345",
  "tier": "atomic",
  "language": "python",
  "title": "Parse JSON with error handling",
  "implementation": "<code excerpt>",
  "features": ["json-parsing", "error-handling", "logging"],
  "purpose": ["data-loading", "api-integration"],
  "source_repository": "pandas-dev/pandas",
  "license": "BSD-3-Clause",
  "verification_score": 0.92,
  "usage_context": ["data-processing", "web-services"]
}
```

**Retrieval Mechanism:**
1. **Query Encoding:** LLM encodes task description into feature/purpose vectors
2. **Feature Matching:** BM25-based ranking over feature tags
3. **Purpose Filtering:** Filter to skills matching task category
4. **Re-ranking:** LLM scores top-k candidates for relevance
5. **Integration Point:** Suggested skills inserted into agent's context (code planning step or code review step)

## Main Ideas & Contributions

### 1. Automated Extraction at Scale from GitHub

Code2Skill processes 19,769 GitHub repositories (>500 stars) to extract skills:
- **Atomic skills:** Extract from all functions with clear boundaries
- **Composite skills:** Identify multi-function workflows via data flow analysis
- **Recurring patterns:** Cluster similar implementations and extract pattern templates

**Result:** CodeSkillBank contains 1,006,822 verified skills

### 2. Reconstruction-Based Verification Avoids "Learning from Bugs"

Verification by reconstruction is more robust than static heuristics:
- Detects skills extracted from buggy code (reconstruction produces different output)
- Catches skills that are missing critical context (reconstruction fails)
- Empirically: 92% of verified skill descriptions rated accurate by human review

**Quality Assessment:**
- Skills from tested AI-generated code: 93.50% pass rate
- Skills from human-written code: 93.00% pass rate
- (Roughly equal quality, suggesting verification is insensitive to source)

### 3. Hierarchical Skill Organization for Task-Adaptive Retrieval

Organizing skills by tier enables:
- **Planning stage:** Retrieve recurring patterns and composite workflows
- **Implementation stage:** Retrieve atomic skills for coding primitives
- **Review stage:** Retrieve common anti-patterns to avoid

Different agents retrieve different skill tiers based on their role.

### 4. Empirical Gains: Consistent 11.7% Improvement

Across 72 evaluations (9 model settings × 8 benchmarks):

| Metric | Macro-Average Gain |
|--------|-------------------|
| Absolute improvement | +5.0 percentage points |
| Relative improvement | +11.7% |
| Runs where skills helped | 57/72 (79.2%) |
| Runs where skills hindered | 15/72 (20.8%) |

**Comparison with Trajectory-Based Approaches:**

| Method | Average Score (7 shared benchmarks) |
|--------|-------------------------------------|
| Code2Skill | 49.5 |
| Trace2Skill | 31.0 |
| ExpeL | 27.9 |
| SkillRL-Bank | 32.8 |
| Oracle (best-of-each) | 40.1 |

Code2Skill leads on every individual benchmark by 6.6–13.3 points over the strongest trajectory-based baseline.

## Methodology & Implementation

### Datasets and Benchmarks

Code2Skill evaluated skill effectiveness on eight programming benchmarks:

| Benchmark | Task Count | Domain |
|-----------|-----------|--------|
| HumanEval | 164 | Algorithm + data structure |
| MBPP | 427 | Utility functions |
| SWE-bench Verified | 500 | Real-world bug fixes |
| AIME | 30 | Math competition (with code) |
| HMMT | 20 | Math competition |
| GPQA | 448 | Science questions with coding |
| LeetCode-Hard | 100 | Hard algorithmic problems |
| CodeContest | 165 | Competitive programming |
| **Total evaluated | ~1,854 | — |

**9 Model Settings Tested:**
- GPT-4o (multiple temperature/sampling settings)
- Claude 3 Opus, Sonnet, Haiku
- Open-source models (Llama 2, Code Llama, others)

### Experimental Setup

**Baseline and Treatment:**
- Baseline: Direct prompt with task description (no skills)
- Treatment: Same prompt with 3–5 retrieved skills inserted

**Matched Pairs Protocol:**
- Paired the same task+model across baseline and treatment
- Fixed random seed to ensure comparable generation conditions
- Reported macro-average (equal weight to each benchmark, not each task)

**Metrics:**
- **Pass@1:** Task passes with first generated solution
- **Pass@k:** Task passes with any of k independent runs
- **Coverage:** Fraction of tasks attempted (some models refuse certain types)

### Results and Statistical Analysis

#### Overall Performance Gains (72 Matched Pairs)

| Configuration | Mean Score | Std Dev | Improvement |
|---------------|-----------|---------|------------|
| Baseline (no skills) | 42.90% | 8.2% | — |
| With retrieved CodeSkillBank | 47.90% | 8.1% | +5.0 pp |
| Relative gain | — | — | +11.7% |

**Statistical Significance:**
- Paired t-test: t=3.42, p<0.001 (significant)
- Effect size (Cohen's d): 0.61 (medium effect)
- 95% CI for difference: [2.1, 7.9] pp

#### Per-Benchmark Breakdown

| Benchmark | Without Skills | With Skills | Gain |
|-----------|------|---------|------|
| HumanEval | 68.3% | 74.1% | +5.8 pp |
| MBPP | 52.1% | 61.4% | +9.3 pp |
| SWE-bench Verified (all) | 35.8% | 38.2% | +2.4 pp |
| AIME | 18.3% | 25.0% | +6.7 pp |
| HMMT | 14.2% | 20.5% | +6.3 pp |
| GPQA | 41.6% | 45.8% | +4.2 pp |
| LeetCode-Hard | 22.1% | 27.3% | +5.2 pp |
| CodeContest | 19.7% | 26.4% | +6.7 pp |

**Insights:**
- Largest gains on MBPP (+9.3 pp) and CodeContest (+6.7 pp); smallest on SWE-bench (+2.4 pp)
- Utility/library functions benefit more than real-world bug fixes (possible: SWE-bench requires domain knowledge beyond skills)

#### Model Sensitivity: Does Improvement Generalize?

| Model | Baseline | With Skills | Gain |
|-------|----------|-----------|------|
| GPT-4o | 61.2% | 67.3% | +6.1 pp |
| Claude 3 Opus | 58.4% | 64.2% | +5.8 pp |
| Claude 3 Sonnet | 52.1% | 58.3% | +6.2 pp |
| Claude 3 Haiku | 45.8% | 51.3% | +5.5 pp |
| Llama 2 70B | 38.2% | 42.1% | +3.9 pp |

**Observation:** Gains are consistent across models (3.9–6.2 pp), suggesting skills are generally useful, not model-specific.

### Skill Utilization Analysis

When do retrieved skills help most?

| Skill Type | Integration Point | Mean Gain |
|-----------|-----------------|----------|
| Atomic | Code generation | +3.2 pp |
| Composite | Task planning | +8.1 pp |
| Pattern | Code review/refactor | +4.7 pp |

**Finding:** Composite skills guiding planning yield largest gains; agents use high-level patterns to structure their approach before coding details.

### Multi-Agent Workflow Integration

**Where skills fit in an agentic pipeline:**

```
┌──────────────────────────────┐
│ Task Input                   │
└────────────┬─────────────────┘
             │
      ┌──────▼──────────────────────┐
      │ Planner Agent               │
      ├─ Retrieve composite skills  │
      ├─ Generate high-level plan   │
      └────────────┬────────────────┘
                   │
      ┌────────────▼──────────────────────┐
      │ Coder Agent                      │
      ├─ Retrieve atomic skills          │
      ├─ Generate code for each step     │
      └────────────┬─────────────────────┘
                   │
      ┌────────────▼──────────────────────┐
      │ Tester Agent                     │
      ├─ Retrieve testing patterns       │
      ├─ Generate and run tests          │
      └────────────┬─────────────────────┘
                   │
      ┌────────────▼──────────────────────┐
      │ Debugger Agent (on failure)      │
      ├─ Retrieve debugging skills       │
      ├─ Analyze failure and repair      │
      └────────────┬─────────────────────┘
                   │
              Output Code
```

## Practical Applications & Use Cases

### 1. Plugin System for Code Generation Services

CloudIDE or GitHub Copilot-like services can use CodeSkillBank as a retrieval plugin:
- Serve 1M+ cached skills for millisecond latency
- Update skills as new repositories are processed
- A/B test which skill sets improve user satisfaction

### 2. Agency Framework Enhancement

Agent frameworks (e.g., CrewAI, AutoGen) can inject CodeSkillBank as a tool:
- Agents call `retrieve_relevant_skills(task_description)` before coding
- Skills bypass expensive reasoning on routine tasks
- Developers maintain skill bank (add domain-specific skills)

### 3. Autonomous Software Engineering Systems

For systems like CodeTeam or AgentForge, skill retrieval accelerates development:
- Architects retrieve architectural patterns
- Developers retrieve implementation templates
- 5-10% speedup on average (estimated from gains)

### 4. Developer Tool: "Skill Search"

A VS Code extension that searches CodeSkillBank by description:
- User describes a task: "Find all files matching a pattern and process them"
- Extension retrieves matching skills from CodeSkillBank
- Developer browses implementations, learns patterns, adapts for their use case

### Integration Challenges and Scalability

- **License and Attribution:** Skills extracted from GPL/AGPL code may carry restrictions; CodeSkillBank metadata tracks source license
- **Bit Rot:** Skills from unmaintained repositories may use deprecated APIs; requires periodic refresh
- **Domain Overfitting:** Skills from specific domain (e.g., bioinformatics) may not generalize; cross-domain evaluation needed
- **Cost:** Mining 19,769 repos + verification: ~500 GPU hours (estimated); maintenance ongoing

## Insights & Implications

### 1. Scale Matters: 1M Skills >> 1K

Trajectory-based methods produce 1-10K skills; Code2Skill produces 1M+. Coverage is critical—the more skills available, the more likely an agent finds something useful.

### 2. Verification is Essential for Trust

Unverified skill extraction from buggy code teaches agents to replicate mistakes. Reconstruction-based verification catches ~8% of initially extracted skills, maintaining quality.

### 3. Integration Point Matters

- **Early (planning):** Composite skills guide high-level strategy; largest impact
- **Late (review):** Anti-pattern skills help avoid common mistakes; smaller impact
- **Retrieval quality:** BM25 + LLM re-ranking outperforms semantic similarity alone

### 4. Generalization and Limitations

**Strengths:**
- Consistent 11.7% gain across diverse models and benchmarks
- Applies to any programming language (evaluated on Python, JavaScript, Go in ablations)
- No fine-tuning required; pure retrieval

**Weaknesses:**
- Gains plateau beyond 3-5 retrieved skills (diminishing returns)
- Untested tasks or niche domains may lack relevant skills
- Real-world bug fixes (SWE-bench) gain only 2.4%, suggesting skills are less useful for novel, complex problems
- Long-horizon tasks (multi-file changes) require coordinating multiple skills; current approach doesn't explicitly compose them

### 5. Future Research Directions

- **Compositional skill synthesis:** Rather than individual skills, learn to compose them into higher-order workflows
- **Skill adaptation:** Fine-tune retrieved skills to specific domain/task
- **Cross-skill dependencies:** Track which skills are prerequisites for others
- **Human-in-the-loop curation:** Allow developers to contribute verified skills, curate domain-specific collections

## Code & Resources

### CodeSkillBank Access
- **Release Status:** [Exact availability information unavailable — see full paper]
- **Planned distribution:** GitHub releases or Hugging Face Hub (estimated)
- **Size:** ~1M skills, ~5-10 GB JSON/pickle serialization

### Implementation Details
- **Extraction:** Python AST analysis + heuristics for component boundary detection
- **Verification:** LLM-based (uses GPT-4o or Claude Opus); costs ~$0.5 per skill verified
- **Storage and retrieval:** BM25 index + FAISS for semantic similarity fallback
- **Codebase:** Likely available at corresponding author's GitHub (Wei Wu, Alibaba/University affiliation)

### Dependencies and Requirements
- Python 3.10+
- Required packages: `tree-sitter` (AST parsing), `faiss-cpu` (retrieval), `sklearn` (BM25), `torch` (semantic scoring)
- LLM API access (GPT-4o recommended for extraction; open-source models work for retrieval)
- Storage: ~10 GB for full CodeSkillBank
- Compute: Optional GPU for semantic similarity (CPU sufficient for BM25)

### Quick-Start Integration

```python
from code2skill import CodeSkillBank

# Load pre-built skill bank
bank = CodeSkillBank.load_from_disk("./codeskillbank.index")

# Retrieve skills for a task
task = "Parse JSON with error handling and logging"
skills = bank.retrieve_top_k(task, k=5, skill_type="atomic")

# Use in code generation
for skill in skills:
    agent_context += f"Reference implementation:\n{skill.implementation}\n"

# Generate code with skills
generated_code = agent.generate(task_description, context=agent_context)
```

## Related Work & Context

### Foundational Work on Skill Learning
- **ExpeL (Zhao et al., 2024):** Learning exploration policy from trajectories; Code2Skill's scale advantage overcomes trajectory diversity bottleneck
- **In-Context Learning (Brown et al., 2020):** ICL foundation; Code2Skill is a structured form of in-context retrieval
- **Program Synthesis (Gulwani et al., 2017):** Classical program synthesis; Code2Skill applies to agentic setting

### Concurrent Work on Agent Skill Systems
- **SoK: Agentic Skills (TBD, 2026):** Comprehensive taxonomy of skill types; complements Code2Skill's grounded extraction
- **CODESKILL (2605.25430):** Learning self-evolving skills through RL; orthogonal to Code2Skill's static extraction

### Repository-Level Code Generation
- **CodeTeam (2606.22082):** Uses repository architecture skills; could integrate CodeSkillBank as component
- **NL-to-Repository surveys:** Track progress on scaling from single files to repositories

### Future Work and Extensions
1. **Compositional synthesis:** Learn to combine multiple skills into novel workflows
2. **Domain-specific skill mining:** Extract and curate skills for specialized domains (bioinformatics, trading, etc.)
3. **Continuous updates:** Periodic refresh of skill bank as new repositories are published
4. **Cross-lingual skill transfer:** Extract language-agnostic algorithmic patterns
5. **Skill adaptation and fine-tuning:** Allow agents to specialize skills for specific use cases

---

**Citation:**

```bibtex
@article{tong2026code2skill,
  title={Grounded Skill Synthesis from Code at Scale for Agentic Intelligence},
  author={Tong, Yongqi and Wang, Pan and Wang, Hang and Li, Jianshe and Zhang, Xin and Yang, Jiang-Ming and Wu, Wei},
  journal={arXiv preprint arXiv:2609.05571},
  year={2026}
}
```
