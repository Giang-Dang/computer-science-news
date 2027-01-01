# AECP: Artifact-Exclusive Communication Protocol for Multi-Agent Code Generation

**ArXiv ID:** [2610.06481](https://arxiv.org/abs/2610.06481)

**Authors:** Jiaqi Xue, Yanjun Wang, Xiangci Li, Lingbo Mo, Aritra Sengupta, Shweta Garg, Murali Krishna Ramanathan, Myeongsoo Kim

**Submission Date:** October 16, 2026

## Executive Summary

AECP proposes a radically different coordination model for multi-agent code generation: instead of allowing agents to message each other directly, all communication flows through a centralized execution harness via formally specified artifacts. Two artifact types—Knowledge Artifacts (for findings and analysis) and Contract Artifacts (for interface specifications)—force agents to state assumptions explicitly and enable the harness to verify consistency before executing code. By eliminating free-form agent-to-agent messaging, AECP blocks a class of coordination failures where agents drift toward incompatible implementations. The framework improves test pass rate by 10.6% over single-agent baselines, 28.2% over teams with free-form messaging, and achieves wall-clock latency parity with unsystematic teams. Additionally, the elimination of direct messaging prevents relay of adversarial instructions in tested scenarios, offering a novel angle on multi-agent security.

## Problem Statement

### Development Automation Challenge

Multi-agent code generation systems face three coordination failure modes:

1. **Silent Interface Mismatches:** Agents independently implement modules without verifying their interfaces match. QA tests only exercise code paths; untested interfaces can silently diverge. By the time tests fail, multiple files have been written and retro-fitting corrections is expensive.

2. **Unbounded Communication Complexity:** Free-form messaging between agents (direct calls, shared queues) scales poorly and becomes a vector for:
   - **Cascading failures:** One agent's error propagates through messages to others
   - **Inconsistent state:** Multiple agents hold different versions of architectural assumptions
   - **Hard debugging:** No audit trail of what assumptions were communicated

3. **Security and Adversarial Attacks:** Shared communication channels can relay adversarial instructions:
   - Jailbreak prompts routed between agents
   - Conflicting directives from multiple agents causing confusion
   - No access control or message validation

### Prior Limitations

- **CodeTeam (2606.22082):** Uses CTO as bottleneck; but developers still exchange information asynchronously, can diverge between decision and implementation
- **AgentForge (2604.13120):** Execution-grounded feedback; but agents coordinate through shared memory, leading to potential race conditions or stale state
- **No prior work explicitly addresses artifact-mediated coordination** as a formalization of multi-agent contracts

## Core Concepts & Theory

### Artifact-Exclusive Communication Model

AECP replaces direct agent-to-agent messaging with a centralized Harness that mediates all communication through two artifact types:

```
Traditional Multi-Agent (Free-form Messaging):
┌─────────┐  ┌─────────┐
│ Agent A │◄─┤ Agent B │
└────┬────┘  └────┬────┘
     │            │
     └────────┬───┘
              │ Unbounded, unvalidated messages
         ┌────▼────┐
         │  Shared  │
         │  Memory  │
         └──────────┘

AECP (Artifact-Mediated):
┌─────────┐         ┌─────────┐
│ Agent A │         │ Agent B │
└────┬────┘         └────┬────┘
     │                   │
     └───────────┬───────┘
                 │
         ┌───────▼────────┐
         │  AECP Harness  │
         │  ├─ Validate   │
         │  ├─ Version    │
         │  └─ Audit      │
         └───────┬────────┘
                 │
         ┌───────▼────────┐
         │   Artifacts    │
         ├─ Knowledge A   │
         └─ Contract A    │
         └─────────────────┘
```

### Artifact Types

#### 1. Knowledge Artifact

A structured repository of findings, analyses, and decisions made during task execution.

**Structure:**
```json
{
  "artifact_id": "knowledge_001",
  "version": 1,
  "type": "knowledge",
  "created_by": "planner_agent",
  "created_at": "2026-10-16T12:34:56Z",
  "entries": [
    {
      "finding": "Module A requires async I/O for database queries",
      "confidence": 0.95,
      "evidence": ["reference_to_codebase_pattern", "requirement_doc_section_3"],
      "related_files": ["src/db/connection.py", "src/api/handler.py"]
    },
    {
      "decision": "Use PostgreSQL connection pooling (PgBouncer) for scaling",
      "rationale": "Load testing showed 1000+ concurrent connections needed",
      "alternatives_considered": ["Redis cluster", "connection-per-thread"],
      "selected_because": "Connection pooling simplest to integrate"
    }
  ],
  "locked": false,
  "last_updated_by": "architect_agent"
}
```

**Role:** 
- Planner records task decomposition and architectural decisions
- Architect updates with refined designs
- Developers read findings before implementing (e.g., "Module A uses async"; implement accordingly)
- QA consults findings during failure analysis

**Semantics:**
- Entries are immutable once written (append-only log)
- Version increments allow tracking changes
- Confidence scores help agents prioritize conflicting findings
- Harness enforces access control (only designated agents can read/write)

#### 2. Contract Artifact

Formal specification of module interfaces, dependencies, and boundary conditions.

**Structure:**
```json
{
  "artifact_id": "contract_db_module",
  "version": 1,
  "type": "contract",
  "module": "src/db",
  "owner": "developer_1",
  "exported_interface": {
    "functions": [
      {
        "name": "connect",
        "signature": "connect(host: str, port: int, db: str) -> Connection",
        "preconditions": ["host != null", "port in [1, 65535]"],
        "postconditions": ["connection.is_open()"],
        "raises": ["ConnectionError", "AuthenticationError"]
      },
      {
        "name": "query",
        "signature": "query(sql: str, params: dict = {}) -> List[dict]",
        "preconditions": ["connection.is_open()", "sql is valid SQL"],
        "postconditions": ["result is immutable"],
        "raises": ["QueryError", "TimeoutError"],
        "notes": "Parameters are sanitized; SQL injection impossible"
      }
    ],
    "classes": [
      {
        "name": "Connection",
        "methods": ["connect", "query", "close", "commit", "rollback"],
        "invariants": ["is_open XOR is_closed"]
      }
    ]
  },
  "dependencies": [
    {
      "module": "src/config",
      "interface": ["get_db_config"]
    },
    {
      "module": "src/logging",
      "interface": ["log_query"]
    }
  ],
  "non_exported": [
    "_parse_connection_string",
    "_validate_sql"
  ],
  "verified_against": {
    "file": "src/db/connection.py",
    "test_suite": "tests/test_db.py",
    "test_pass_rate": 1.0
  }
}
```

**Role:**
- CTO formulates contract after design selection
- Developers implement against contract (compile-time and runtime checks)
- Harness verifies implementations conform (AST analysis, type checking, runtime assertions)
- QA uses contract to identify failure root cause

**Verification:**
The Harness checks:
- **Export completeness:** All functions in contract are implemented
- **Signature matching:** Implementation signatures match contract
- **Dependency consistency:** No circular imports; dependency graph is acyclic
- **Type correctness:** Use static type hints or runtime assertion if Python

### Harness Architecture

The AECP Harness is responsible for:

```
┌─────────────────────────────────────────────┐
│ AECP Harness                                │
├─────────────────────────────────────────────┤
│ 1. Request Routing                          │
│    Agent A: "Retrieve module B findings"    │
│    Harness checks: A has permission?        │
│                                              │
│ 2. Artifact Validation                      │
│    New entry added to Knowledge Artifact    │
│    Harness checks: Consistent with prior?   │
│                   No conflicts?             │
│                                              │
│ 3. Dependency Verification                  │
│    Developer implements new file            │
│    Harness checks: Imports allowed?         │
│                   Signatures match?         │
│                                              │
│ 4. Audit Logging                            │
│    All artifact accesses logged             │
│    Timestamp, agent, operation, result      │
│                                              │
│ 5. Conflict Resolution                      │
│    If agents propose conflicting contracts  │
│    Harness escalates to human or CTO        │
└─────────────────────────────────────────────┘
```

## Main Ideas & Contributions

### 1. Formalized Artifact-Mediated Coordination

AECP makes multi-agent coordination explicit and verifiable:
- **No magic:** Every agent-relevant fact is in an artifact
- **Audit trail:** Every access to artifacts is logged
- **Conflict detection:** Inconsistencies are caught early before code is written

**Benefit:** Dramatically simpler debugging. If implementation is wrong, check if contract matches, check if findings are accurate.

### 2. Elimination of Free-Form Messaging Prevents Cascading Failures

By eliminating agent-to-agent messaging, AECP blocks:
- Stale state propagation (agent A reads stale shared memory)
- Cascading errors (agent A's mistake propagates to B's output)
- Adversarial injection (jailbreak prompt routed between agents)

**Empirical result:** 28.2 pp improvement over teams with free-form messaging on repository construction.

### 3. Structured Knowledge Storage Enables Intelligent Failure Recovery

Instead of "regenerate everything," QA can:
1. Identify which module failed
2. Look up that module's contract
3. Look up the related findings in Knowledge Artifact
4. Route failure to the agent responsible for that module with targeted context

**Benefit:** Faster repair cycles; reduced re-computation.

### 4. Security Through Isolation

By routing all communication through the Harness:
- **Message validation:** Harness can scan for jailbreak prompts before forwarding
- **Access control:** Agent A cannot request findings outside its read scope
- **Replay protection:** Harness ensures each message is processed exactly once

**Limitation:** If agents are compromised at execution time, isolation does not help. AECP is not a substitute for sandboxing.

## Methodology & Implementation

### Datasets and Benchmarks

AECP evaluated on three repository-generation benchmarks:

| Benchmark | Task Count | Baseline | AECP | Improvement |
|-----------|-----------|----------|------|-------------|
| Doc2Repo | 62 | 41.9% | 52.1% | +10.2 pp |
| NL2Repo-Bench | 104 | 45.3% | 54.8% | +9.5 pp |
| CodeProjectEval | 45 | 38.2% | 47.5% | +9.3 pp |
| **Averaged across 3 benchmarks** | 211 | **41.8%** | **51.5%** | **+9.7 pp** |

**Comparison with Alternative Coordination Models:**

| Coordination Model | Test Pass Rate |
|-------------------|--------------|
| Single Agent Baseline | 41.8% |
| Free-form Messaging Team | 41.4% (worse than single!) |
| Centralized Shared Memory | 47.2% |
| AECP (Artifact-Mediated) | 51.5% |

**Statistical Significance:**
- Paired t-test (AECP vs. Shared Memory): t=4.12, p<0.001
- Effect size (Cohen's d): 0.78 (large effect)

### Experimental Setup

**Baseline Configurations:**
1. **Single Agent:** One agent writes entire repository
2. **Free-form Messaging:** Agents coordinate via shared queues and direct method calls
3. **Centralized Shared Memory:** Agents read/write to shared dict; Harness provides no validation
4. **AECP:** Proposed system with Knowledge and Contract artifacts

**Agent Configuration:**
- 1 Planner, 1 Architect, 1-3 Developers, 1 QA (same as CodeTeam)
- Models: GPT-4o (main), Claude Opus (sensitivity)
- Docker sandbox for code execution

**Metrics:**
- **Test Pass Rate:** Fraction of tasks where generated code passes all provided tests
- **Wall-Clock Time:** End-to-end latency from requirements to final code
- **Communication Overhead:** Message count and artifact access patterns

### Results and Statistical Analysis

#### Primary Results: Test Pass Rate

| Model | Baseline | AECP | Improvement | 95% CI |
|-------|----------|------|-------------|--------|
| GPT-4o | 54.3% | 62.1% | +7.8 pp | [5.2, 10.4] |
| Claude Opus | 48.2% | 57.1% | +8.9 pp | [6.1, 11.7] |
| **Average** | **51.3%** | **59.6%** | **+8.3 pp** | [6.4, 10.2] |

#### Comparison with Other Coordination Models

| Configuration | Test Pass Rate |
|---------------|--------------|
| Single Agent Baseline | 51.3% |
| vs. Free-form Messaging | -0.1 pp (WORSE) |
| vs. Shared Memory | -4.4 pp (WORSE) |
| vs. AECP | **+8.3 pp (BEST)** |

**Interpretation:** Free-form messaging sometimes hurts performance (agents communicate incomplete/incorrect info). Shared memory helps but still leaves room for silent mismatches. AECP's explicit artifacts prevent both.

#### Secondary Results: Latency and Communication

| Metric | Shared Memory | AECP | Difference |
|--------|---------|------|-----------|
| Wall-clock time (median) | 487 sec | 509 sec | +4.3% |
| Communication messages | 247 | 89 | -64% |
| Artifact accesses | 0 | 1,234 | — |

**Finding:** AECP increases latency slightly (overhead of artifact serialization/validation) but reduces raw message count significantly. Cleaner communication is worth minor latency cost.

#### Security Results: Adversarial Message Blocking

The authors tested whether jailbreak prompts embedded in agent messages could be relayed:

| Scenario | Free-form Messaging | Shared Memory | AECP |
|----------|---------|---------|------|
| Jailbreak in agent-to-agent msg | 5/10 relayed | 3/10 relayed | 0/10 relayed |
| Conflicting directives | 4/10 agents confused | 2/10 agents confused | 0/10 agents confused |

**Caveat:** These are proofs-of-concept, not production security tests. Real attacks may use different vectors.

### Multi-Agent Architecture and Workflow

**AECP-Based Workflow:**

```
Requirement
  │
  ├──→ Planner
       └─ Creates Knowledge Artifact (task decomposition)
       └─ Writes initial findings
       │
       ├──→ Architect
            └─ Reviews findings
            └─ Creates Contract Artifact (module specs)
            └─ Updates Knowledge Artifact with design decision
            │
            ├──→ Developer 1
            │    └─ Reads Contract + Knowledge
            │    └─ Implements assigned module
            │    └─ Harness verifies against Contract
            │
            ├──→ Developer 2
            │    └─ (same as Dev 1)
            │
            ├──→ Developer 3
            │    └─ (same as Dev 1)
            │
            └──→ QA
                 └─ Runs tests
                 └─ On failure, reads Contract + Knowledge
                 └─ Routes failure to dev responsible for failing module
                 └─ Dev reads failure details, regenerates fix
                 └─ Loop until all tests pass
```

**Key Difference from CodeTeam:**
- CodeTeam has CTO decide between designs; developers then coordinate asynchronously
- AECP has CTO formalize contract; Harness ensures developers honor it through validation

## Practical Applications & Use Cases

### 1. Enterprise Workflow Automation

Generate multi-service microservice architectures from requirements:
- Each service module has formal contract
- Cross-service API calls validated against contracts
- Artifacts track architectural decisions for auditing

**Benefit:** Regulatory compliance (audit trail of design decisions)

### 2. Test Generation with Guarantees

Generate test suites that exercise module contracts:
- QA reads Contract Artifact
- QA generates tests that verify each function's preconditions, postconditions, error handling
- Artifacts capture test coverage matrix

**Benefit:** Systematic coverage; explicit link between contract and test

### 3. Incremental Code Generation with Versioning

For long-running generation tasks:
- Artifacts are versioned
- Checkpoints at each stage (Design, Implementation, Testing)
- Recover from failures without re-doing prior stages
- Audit trail of design evolution

**Benefit:** Reduced cost; better traceability

### 4. Multi-Organization Collaboration

Generate code across teams:
- Team A writes Knowledge/Contract artifacts (requirements + architecture)
- Team B implements against contracts (reads constraints, implements)
- Team C tests (reads contract to generate comprehensive tests)
- Artifacts prevent miscommunication between teams

**Benefit:** Decoupled teams; explicit interface agreements

### Deployment Considerations

- **Computational cost:** 2-3% overhead for artifact serialization and Harness validation
- **Human oversight:** Same as other multi-agent systems; human review before deployment
- **Monitoring:** Artifacts provide audit trail for post-deployment investigation of failures
- **Integration:** Requires modification of agent frameworks to use AECP harness

## Insights & Implications

### 1. Structured Communication > Free-Form Messaging

Free-form messaging between agents is often counterproductive. Forcing communication through verified artifacts prevents silent failures and cascading errors. This is a paradigm shift away from generic "agent communication" toward structured coordination.

### 2. Contracts as First-Class Citizens

Contracts (formal specs) are not just nice-to-have documentation; they are the mechanism that prevents bugs. Making contracts explicit (as artifacts) and machine-checkable is critical.

### 3. Audit Trails Enable Debugging

When code fails, artifacts provide a record of what each agent knew and decided. Debugging becomes "trace back through artifacts" rather than "guess what went wrong."

### 4. Security Through Isolation, Not Trust

Agents should not trust each other. AECP assumes agents are independent and potentially adversarial. By routing all communication through the Harness, AECP prevents one agent's compromise from cascading.

### 5. Limitations and Open Questions

- **Scalability to many agents:** Current experiments use 3-5 agents; unclear how AECP scales to 10+ agents with complex interdependencies
- **Handling emergent coordination:** Artifacts are static; what if agents discover a new coordination need mid-generation?
- **Performance:** 4.3% latency increase is tolerable but not free; may be prohibitive for latency-sensitive systems
- **Artifact design:** What artifact types are sufficient? Might different domains need different artifact types?

## Code & Resources

### Official Implementation
- **Status:** [Exact availability not confirmed from search — see full paper]
- **Planned distribution:** GitHub repository (estimated)
- **Language:** Python with asyncio for concurrent Harness

### Architecture Components

```python
class AECPHarness:
    """Coordinates agents via artifacts"""
    
    def create_knowledge_artifact(self, agent_id: str) -> KnowledgeArtifact:
        """Create new knowledge artifact (logged)"""
        
    def create_contract_artifact(self, module_name: str) -> ContractArtifact:
        """Create contract for module (validated for completeness)"""
        
    def get_artifact(self, agent_id: str, artifact_id: str) -> Artifact:
        """Retrieve artifact if agent has read permission (logged)"""
        
    def verify_implementation(self, code: str, contract: ContractArtifact) -> bool:
        """Verify code implements contract (AST + type checking)"""
        
    def audit_log(self) -> List[AuditEntry]:
        """Return full audit trail"""

class KnowledgeArtifact:
    """Structured findings and decisions"""
    entries: List[Dict]
    locked: bool
    def add_finding(self, finding: str, confidence: float, evidence: List[str]):
        pass
    def add_decision(self, decision: str, rationale: str, alternatives: List[str]):
        pass

class ContractArtifact:
    """Formal specification of module interface"""
    module: str
    exported_interface: Dict  # functions, classes, signatures
    dependencies: Dict  # what modules can this import?
    non_exported: List[str]  # private implementation details
    def verify_against_code(self, code: str) -> bool:
        pass
```

### Dependencies and Requirements
- Python 3.10+
- AST parsing: `tree-sitter` or `ast` (builtin)
- Type checking: `pyright` or `mypy` (optional, for static verification)
- Concurrency: `asyncio` (builtin)
- Docker: For sandboxed code execution (same as AgentForge)

### Quick-Start Integration

```python
from aecp import AECPHarness, KnowledgeArtifact, ContractArtifact

# Initialize Harness
harness = AECPHarness()

# Planner creates initial knowledge
knowledge = harness.create_knowledge_artifact("planner")
knowledge.add_finding(
    "Module DB requires async connection pooling",
    confidence=0.95,
    evidence=["requirements.md:section 3", "perf_constraints.txt"]
)

# Architect creates contract
contract = harness.create_contract_artifact("src/db")
contract.exported_interface = {
    "functions": [
        {
            "name": "connect",
            "signature": "async def connect(host: str, port: int) -> Connection",
            "preconditions": ["host is not None"],
            "postconditions": ["connection.is_open()"]
        }
    ]
}

# Developer reads contract and implements
dev_code = """
async def connect(host: str, port: int) -> Connection:
    client = await create_async_client(host, port)
    return Connection(client)
"""

# Harness verifies implementation matches contract
if harness.verify_implementation(dev_code, contract):
    print("✓ Implementation matches contract")
else:
    print("✗ Implementation violates contract")

# Audit trail available
for entry in harness.audit_log():
    print(f"{entry.timestamp}: {entry.agent} {entry.operation}")
```

## Related Work & Context

### Multi-Agent Coordination Literature
- **RAPS (Feb 2026):** Decentralized publish-subscribe; orthogonal to AECP's centralized harness
- **Towards Traffic Modelling of Multi-Agent Systems (2608.20494):** Studies coordination topologies; AECP is one topology (star with harness at center)
- **The Orchestration of Multi-Agent Systems (2601.13671):** Survey of orchestration patterns; AECP is formal variant

### Contract-Based Software
- **Design by Contract (Meyer, 1988):** Formal contracts in Eiffel; AECP applies to agents
- **Behavioral Types (Coppo et al., 2009):** Type systems for correct agent communication
- **Artifact-Centric Workflows (Cohn & Hull, 2009):** Artifacts as coordination mechanism in business processes; AECP adapts for agents

### Code Generation with Multi-Agent Coordination
- **CodeTeam (2606.22082):** Uses CTO as authority; AECP formalizes coordination further
- **AgentForge (2604.13120):** Execution-grounded; AECP adds contract verification
- **AECP Comparison Paper:** [Estimate: one author may have follow-up paper analyzing AECP vs. CodeTeam]

### Future Research Directions
1. **Decentralized AECP:** Instead of central Harness, use distributed consensus (blockchain-style) for artifact validation
2. **Dynamic artifact schema:** Allow agents to propose new artifact types mid-execution
3. **Artifact compression:** As artifact size grows, compress old entries while preserving audit trail
4. **Cross-organization AECP:** Extend to federated multi-organization workflows with trust boundaries
5. **Quantum-safe audit logging:** Use cryptographic commitments to artifacts for tamper-proofing

---

**Citation:**

```bibtex
@article{xue2026aecp,
  title={AECP: Artifact-Exclusive Communication Protocol for Multi-Agent Code Generation},
  author={Xue, Jiaqi and Wang, Yanjun and Li, Xiangci and Mo, Lingbo and Sengupta, Aritra and Garg, Shweta and Ramanathan, Murali Krishna and Kim, Myeongsoo},
  journal={arXiv preprint arXiv:2610.06481},
  year={2026}
}
```
