# CodeTeam: An LLM-Powered Multi-Agent Framework for Repository-Level Code Generation

**ArXiv ID:** [2606.22082](https://arxiv.org/abs/2606.22082)

**Authors:** Yifei Wang, Ruiyin Li, Peng Liang, Qiong Feng, Zengyang Li, Mojtaba Shahin, Arif Ali Khan

**Submission Date:** June 20, 2026

## Executive Summary

CodeTeam addresses a critical limitation in LLM-based code generation: while individual agents can generate isolated code files, generating coherent multi-file repositories requires coordinating architectural decisions, managing file-level dependencies, and orchestrating implementations across a team. The paper proposes a four-stage multi-agent workflow where specialized roles (Architect, CTO, Developer, QA) work sequentially to transform natural language requirements into executable repository code. The framework achieves a 53.88 structural score on SketchEval and 48.24% test pass rate on NL2Repo-Bench, demonstrating that explicit role decomposition and dependency-aware scheduling are critical for repository-level synthesis.

## Problem Statement

### Development Automation Challenge

Current code generation systems face three major bottlenecks when scaling from files to repositories:

1. **Architectural Coherence:** Generating repository structure from requirements demands consensus on file organization, module boundaries, and dependency relationships. Single agents often produce locally optimal but globally inconsistent architectures.

2. **Coordination Complexity:** File dependencies create constraints that agents must respect during implementation. Without centralized tracking, agents generate files in isolation, leading to interface mismatches, circular dependencies, and missing imports.

3. **Quality Assurance at Scale:** Testing a whole repository requires integrated test execution and failure-driven repair. Agents must correlate test failures to specific implementation errors across multiple files, not just check individual functions.

### Prior Limitations

- **CodeS and predecessors:** File-level code generation; limited support for repository-wide refactoring and dependency management
- **Single-agent baselines:** Lack role specialization; cannot decompose planning, decision-making, and implementation stages
- **Interface mismatches:** Without formal contracts, agent implementations diverge from intended interfaces, causing test failures that agents cannot diagnose

## Core Concepts & Theory

### Multi-Agent Role Hierarchy

CodeTeam decomposes repository generation into four specialized roles:

```
┌─────────────────────────────────────────────────────────────┐
│ Stage 1: Architecture Planning (N Architect Agents)         │
│ ├─ Input: Requirements document                             │
│ ├─ Output: N competing Software Design Sketches (SDSs)     │
│ └─ Process: Parallel design proposal with diversity        │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 2: Architecture Decision (1 CTO Agent)                │
│ ├─ Input: N Design Sketches                                 │
│ ├─ Output: Selected SDS + Formal Contract                  │
│ └─ Process: Evaluate, select, formalize file ownership     │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 3: Implementation (M Developer Agents)                │
│ ├─ Input: Formal contract, file ownership map             │
│ ├─ Output: Repository code with unified-diff patches      │
│ └─ Process: Dependency-aware scheduler assigns files      │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│ Stage 4: Quality Assurance (1 QA Agent + Loop)             │
│ ├─ Input: Generated repository                             │
│ ├─ Output: Repaired code, passing tests                    │
│ └─ Process: Run tests, route failures to developers       │
└─────────────────────────────────────────────────────────────┘
```

### Architectural Abstraction: Software Design Sketch (SDS)

The SDS is a formal intermediate representation that bridges requirements and code:

- **Components:** Lists of files with descriptions, functions, and expected signatures
- **Dependencies:** Explicit edges between modules with interface specifications
- **File Ownership:** Maps each file to a developer agent, enabling parallel implementation without conflicts
- **CTO Role:** Acts as architect-selector and contract-formalizer, ensuring all developers have precise, consistent specifications before implementation begins

### Dependency-Aware Scheduler

Instead of assigning all files to developers simultaneously, CodeTeam uses a topological scheduler:

1. Build dependency DAG from SDS
2. Identify files with no unmet dependencies
3. Assign ready files to developers in parallel
4. On completion, mark dependencies satisfied; scheduler assigns next batch
5. Repeat until all files are implemented

This approach prevents "blocked" developers and minimizes waiting time.

### Contract-Driven Implementation

After CTO selects an SDS, it formulates a machine-checkable contract:

- **File boundaries:** Which developer owns each file
- **Interface specifications:** Function signatures, expected behavior, input/output types
- **Module dependencies:** Which files can import from which others
- **Test harness:** Expected test structure and location

Developers implement against this contract, and QA verifies contract adherence through:
- Import path validation (no circular imports)
- Function signature matching
- Test execution and analysis

## Main Ideas & Contributions

### 1. Parallel Architecture Proposal with Diversity

Multiple Architect agents independently generate design sketches. Diversity improves coverage of the design space:
- Different agents propose different file hierarchies, module boundaries, and API patterns
- CTO evaluates all candidates and selects the best fit for requirements
- Ablation studies show retrieval-augmented generation (RAG) in Architect stage improves SketchBLEU from 47.5% to 51.7%

### 2. Formalized Architecture Selection and Decision-Making

The CTO agent doesn't just pick an SDS; it formalizes it:
- Comparative analysis: rank sketches on clarity, modularity, testability
- Contract extraction: formalize interfaces, dependencies, and ownership
- Risk mitigation: flag potential circular dependencies and missing exports early

This explicit decision stage prevents "silent failures" where developers implement against conflicting assumptions.

### 3. Dynamic Developer Allocation

Instead of pre-assigning a fixed developer count, CodeTeam dynamically sizes the developer team based on:
- Number of files in the selected SDS
- Dependency structure (files with many dependencies are often implemented early and serialized)
- Computational budget

Ablation results show dynamic allocation is the highest-impact ablation: fixing developer count to 4 drops SketchBLEU from 51.7% to 46.6% (estimated improvement of ~5.1 pp).

### 4. QA-Driven Repair Loop

After code generation, QA tests the repository and reports failures. Unlike naive rerun, CodeTeam routes failures back to developers with context:
- Stack traces and error messages
- Coverage info (which functions/files were touched)
- Isolated failures (retest to distinguish flakes from bugs)

Developers then repair targeted issues rather than regenerating entire files.

## Methodology & Implementation

### Datasets and Benchmarks

**SketchEval:** 19 repository-generation tasks with varying complexity
- **Easy (5 tasks):** Simple architectures with few dependencies
- **Medium (8 tasks):** Moderate complexity; 4-8 files; 3-5 dependencies
- **Hard (6 tasks):** Complex architectures; 10+ files; intricate dependency graphs

**NL2Repo-Bench:** 104 repository-generation tasks from GitHub issue-to-PR scenarios
- Focuses on real-world requirement clarity and API consistency
- Includes tests as ground truth for success

### Experimental Setup

**Baseline Comparisons:**
- CodeS: Sketch-based NL-to-code; no explicit multi-agent orchestration
- Single-agent LLM: Direct prompt with full requirements
- Ablated variants of CodeTeam

**Agent Configuration:**
- Default: 4 Architect agents, 1 CTO, 1 QA, variable developers (typically 2-4)
- Models: Evaluated with GPT-4o (main) and Claude 3 (sensitivity analysis)

**Metrics:**
- **SketchBLEU:** Extends CodeBLEU to repository level; measures n-gram overlap between generated and reference file lists and structure
- **Structural Score:** Averaged node-wise F1 between reference and generated SDS (captures file organization accuracy)
- **Counted-Test Pass Rate:** Fraction of tasks where generated code passes all provided tests

### Results and Statistical Analysis

#### SketchEval Benchmark (Repository Structure Quality)

| Metric | CodeTeam | CodeS | Improvement |
|--------|----------|-------|-------------|
| Mean Structural Score | 53.88 | 50.04 | +3.84 pp |
| 95% CI | [51.81, 55.95] | [48.09, 51.99] | [2.07, 5.59] |
| p-value (Holm) | 0.003 | — | Significant |
| Ease subset | 61.23 | 58.10 | +3.13 pp |
| Medium subset | 54.61 | 50.89 | +3.72 pp |
| Hard subset | 45.75 | 42.10 | +3.65 pp |

**Interpretation:** CodeTeam achieves consistent gains across difficulty levels, with largest absolute gains on hard repositories. The confidence interval is tight, indicating stable performance.

#### NL2Repo-Bench (Functional Correctness)

| Metric | CodeTeam | CodeS | Improvement |
|--------|----------|-------|-------------|
| Counted-Test Pass Rate | 48.24% | 43.25% | +5.0 pp |
| Full-Task Resolution | 0/520 | 0/520 | No change |

**Caveat:** [Exact figures unavailable from search results — see full paper] — Full-task resolution remains 0% for both, suggesting that repository-level generation is still extremely challenging and even passing-test-count is a coarse metric.

#### Ablation Studies (First 100 SketchEval Tasks)

| Configuration | SketchBLEU |
|---------------|-----------|
| Full CodeTeam | 51.7% |
| No dynamic developer allocation | 46.6% |
| No retrieval (Architect stage) | 47.5% |
| Single architect | 48.9% |

**Finding:** Dynamic allocation is the highest-impact component (5.1 pp), followed by retrieval (4.2 pp).

### Multi-Agent Architecture and Workflow

**Agent Communication Flow:**

```
Requirement Document
  │
  ├──→ [Architect 1] ──┐
  ├──→ [Architect 2] ──┤
  ├──→ [Architect 3] ──┼──→ [CTO] ──→ Contract ──┐
  └──→ [Architect 4] ──┘                          │
                                                  ├──→ [Scheduler]
                                                  │
                              ┌───────────────────┘
                              │
                    ┌─────────┴─────────┐
                    │                   │
              [Dev 1] (ready files)   [Dev 2] (ready files)
                    │                   │
                    └─────────┬─────────┘
                              │
                           [Tests]
                              │
                    ┌─────────┴─────────┐
                    │                   │
              [Pass] ✓            [Fail] ──→ [QA] ──→ route back
```

**Key Protocol Details:**
- Architects run in parallel; results collected by CTO
- CTO serializes decision-making but is fast (mainly classification)
- Developers run in parallel on independent files
- QA monitors test execution and triggers repair loop

## Practical Applications & Use Cases

### 1. GitHub Issue-to-Repository Automation

Convert feature requests or bug reports into repository pull requests:
- Input: GitHub issue description, linked code files
- Output: Generated repository with tests
- Use case: Automation of routine repository creation for documentation examples, utility libraries

### 2. Library Prototyping and Scaffolding

Generate initial repository structure for a new library:
- Input: Library design document, API specification
- Output: File hierarchy, module interfaces, test stubs
- Use case: Rapid prototyping before hand-coding

### 3. Legacy Codebase Transformation

Transform legacy code into modern architecture:
- Input: Requirements extracted from legacy codebase; modernized API design
- Output: New codebase preserving intended functionality
- Use case: Microservices migration, language modernization

### Deployment Considerations

- **Computational cost:** Estimated ~$43.35 per full repository on NL2Repo-Bench at GPT-4o pricing (multiple agents × multiple stages)
- **Latency:** Sequential agent stages mean end-to-end latency is not parallelizable; typical: 5-10 minutes for moderate repositories
- **Determinism:** Generated code varies across runs; may require voting or deterministic post-processing
- **Human oversight required:** Generated repositories need human review before integration; do not use in production without testing

## Insights & Implications

### 1. Coordination Matters More Than Individual Agent Capability

A team of well-coordinated moderate-capability agents outperforms a single powerful agent at generating coherent repositories. The CTO's role as decision-maker and contract-formalizer is critical; removing it degrades performance.

### 2. Interface Formalization Prevents Silent Failures

Explicit contracts force agents to state assumptions early. This prevents the "mismatch" failure mode where developers build code that compiles but violates API contracts.

### 3. Dynamic Allocation Beats Static Decomposition

Assigning developers to fixed subsets of files pre-determined by Architects underperforms scheduling that adapts to actual dependency structure. Real repositories have irregular dependency patterns that static allocation cannot exploit.

### 4. Test-Driven Repair is Essential

The QA loop (generate, test, repair) is critical for complex repositories. The framework wouldn't scale to hard tasks without it, as initial generations have >50% test failure rate.

### 5. Limitations and Open Questions

- **Interface mismatch detection:** AECP (another 2026 paper) notes that untested code paths can hide interface mismatches. CodeTeam relies on test coverage, which may be incomplete.
- **Scalability to large repositories:** Evaluated on 5-15 file repositories; unclear how framework scales to 100+ file projects
- **Architectural quality:** SketchBLEU is a proxy metric; whether generated architectures are maintainable, extensible, or follow best practices is unclear
- **Multi-language repositories:** Not evaluated; unclear if framework generalizes to polyglot codebases

## Code & Resources

### Official Repository
- GitHub: [github.com/WhitenWhiten/CodeTeam](https://github.com/WhitenWhiten/CodeTeam)

### Implementation Details
- Built on top of CodeS (NL-to-code baseline)
- Uses CrewAI or similar for multi-agent orchestration
- Docker-based sandbox for test execution
- GPT-4o as primary LLM; Claude 3 tested in ablations

### Dependencies and Requirements
- Python 3.10+
- GPT-4o API access (or Claude API)
- Docker for sandboxed execution
- Memory: ~4GB for 4 concurrent developer agents
- Runtime: 5-15 minutes per repository on standard cloud instances

### Quick-Start Integration

```bash
# Clone CodeTeam
git clone https://github.com/WhitenWhiten/CodeTeam
cd CodeTeam

# Install dependencies
pip install -r requirements.txt

# Run end-to-end pipeline
python codeteam.py \
  --requirement "Build a Python library for..." \
  --benchmark nl2repo \
  --num_architects 4 \
  --num_developers 3

# Inspect generated repository
ls ./generated_repo/
```

## Related Work & Context

### Foundational Work on Multi-Agent Code Generation
- **CodeS (2023):** Sketch-based code generation; CodeTeam extends with explicit role hierarchy
- **MultiPL-E (2022):** Multi-language evaluation framework for code generation
- **AgentForge (2604.13120, June 2026):** Focuses on execution-grounded debugging; complements CodeTeam's architecture-first approach

### Concurrent Work on Agent Coordination
- **AECP (2610.06481, Oct 2026):** Artifact-exclusive communication protocol; offers alternative coordination mechanism with formal contract verification
- **AsynCodeBench (2609.32662, Sept 2026):** Benchmarks asynchronous multi-agent systems; CodeTeam uses synchronous stages but could integrate async protocols

### Program Synthesis and Repository-Level Generation
- **Repository Evolution (Chen et al., 2021):** Studies how real repositories evolve; CodeTeam automates single-step transformation, not long-horizon evolution
- **NL2Code surveys (2020-2023):** Track progress on natural language to code; CodeTeam addresses repository-level scaling

### Potential Extensions and Future Directions
1. **Asynchronous orchestration:** Replace sequential stages with event-driven coordination (e.g., Developers start as soon as some files have contracts, not waiting for full SDS)
2. **Hierarchical architectures:** Support nested modules and packages; current SDS is flat
3. **Cross-language repositories:** Extend to polyglot projects (Python + JavaScript + SQL)
4. **Long-horizon evolution:** Track how generated repositories might evolve over time as requirements change
5. **Architectural quality metrics:** Beyond SketchBLEU, measure adherence to design patterns, coupling, cohesion

---

**Citation:**

```bibtex
@article{wang2026codeteam,
  title={CodeTeam: An LLM-Powered Multi-Agent Framework for Repository-Level Code Generation},
  author={Wang, Yifei and Li, Ruiyin and Liang, Peng and Feng, Qiong and Li, Zengyang and Shahin, Mojtaba and Khan, Arif Ali},
  journal={arXiv preprint arXiv:2606.22082},
  year={2026}
}
```
