# Interpretability (Propositional and Mechanistic) Needs Behavior

**ArXiv ID:** [2612.22864](https://arxiv.org/abs/2612.22864)

**Authors:** Daniel C. Friedman (University of Iowa), Eamon Duede (Purdue University)

**Submission Date:** December 14, 2026

**Venue:** Forty-First AAAI Conference on Artificial Intelligence (AAAI-41, main track)

## Executive Summary

This paper critiques the sufficiency of mechanistic interpretability methods for attributing beliefs, desires, and intentions to large language models (LLMs). The authors argue that internal representation analysis alone provides weak tests for such attributions and proposes "Ecologically Sensitive Behavioral Analysis" (ESBA)—a framework that integrates behavioral observation across varied deployment contexts with mechanistic analysis to establish more rigorous claims about LLM internal states and their causal roles.

## Problem Statement

### Current Limitations of Mechanistic Interpretability

Mechanistic interpretability has become a prominent approach in XAI research, particularly for understanding transformer-based language models. By probing internal activations, attention patterns, and learned representations, researchers have made impressive claims about what models "believe," "intend," or "desire."

However, the paper identifies a fundamental epistemic problem: **internal representation analysis alone cannot distinguish between genuine propositional attitudes (beliefs, desires) and alternative explanations** such as:
- Acceptance or trained disposition without genuine belief
- Representation of information without commitment to its truth
- Context-dependent encoding that doesn't reflect stable internal states
- Spurious patterns that happen to correlate with interpretable concepts

### The Ecological Gap

Standard mechanistic interpretability methods study models in idealized conditions—single prompts, isolated test cases, stable weight matrices. Yet:
- Models operate in varied deployment contexts with different instructions, tools, and conversation histories
- Behavior changes systematically across contexts, yet mechanistic claims rarely account for this variation
- A representation that probes as "believing X" in one context might behave differently when stakes or evidence change

## Core Concepts & Theory

### Propositional vs. Mechanistic Interpretability

The paper distinguishes two interpretability goals:

**Propositional Interpretability:** Understanding what can be said about a model's internal states—what it "believes," "wants," or "intends." This requires causal attribution: does a representation actually cause downstream behavior?

**Mechanistic Interpretability:** Understanding how computations flow through a model's architecture. This describes the "how" of computation but doesn't settle questions about what those computations represent or whether they should be attributed psychological properties.

### Why Representations Alone Don't Suffice

Consider belief attribution. If we find a representation R that:
- Activates when presented with statement S
- Correlates with downstream outputs consistent with believing S
- Has interpretable structure suggesting S

We still cannot rule out alternative explanations:
- **Acceptance without belief:** The model accepts S as an operative premise without believing it's true
- **Trained disposition:** The model has learned to respond as if it believes S, without internal commitment
- **Context-indexed representation:** R represents S only within a narrow deployment context

### Ecologically Sensitive Behavioral Analysis (ESBA)

ESBA proposes a three-stage framework:

**Stage 1: Behavioral Mapping**
Systematically vary deployment contexts and observe behavioral outputs. Establish what behaviors the model exhibits under different conditions (different instructions, available tools, prior context, stakes).

**Stage 2: Hypothesis Generation**
From behavioral patterns, generate hypotheses about internal states. For example:
- If behavior remains stable across changes in practical stakes but responds to new evidence → hypothesis of genuine belief
- If behavior co-varies with practical stakes → hypothesis of acceptance or trained disposition

**Stage 3: Mechanistic Testing**
Use mechanistic tools to test these hypotheses against rival explanations. Mechanistic analysis now serves as a verification tool rather than the primary evidence source.

### The Ecological Context Taxonomy

The paper proposes a taxonomy of deployment dimensions to systematically vary:

| Dimension | Examples |
|-----------|----------|
| Model specification | Weight initialization, fine-tuning, architecture variant |
| System instructions | Role-playing instructions, safety guidelines, task definitions |
| User prompts | Query formulation, implicit vs. explicit framing |
| Available tools | Access to calculators, search, external knowledge |
| Context window | Amount of prior conversation history |
| Practical stakes | Consequences for the model or hypothetical users |

## Main Ideas & Key Contributions

### 1. Critique of Current Mechanistic Claims

The authors provide worked examples showing how mechanistic findings can support multiple interpretations:

**Belief vs. Acceptance Distinction:**
- A representation that reliably activates for statement S is consistent with both believing S and accepting S as an operative premise
- To distinguish them: vary the practical stakes. A genuine belief should remain stable; acceptance should shift with stakes
- Example: A model might "accept" that the earth is flat in certain role-play contexts, but this doesn't constitute genuine belief

**Intention Attribution:**
- Mechanistic evidence of planning-like circuits doesn't establish that the model "intends" to achieve a goal
- Intentions require integration with actual goal-directed behavior and sensitivity to means-end relationships
- Testing requires varying contexts where intentions would manifest differently

### 2. The Behavioral Starting Point

A key innovation is inverting the traditional methodology: **start with behavior, not representations.**

Traditional approach:
- Probe representations → Infer internal states → Predict behavior

ESBA approach:
- Observe behavior across contexts → Form hypotheses about internal states → Use mechanistic tools to test hypotheses

This reframing leverages behavioral data's greater richness and observational security while using mechanistic analysis for mechanism identification.

### 3. Factorial Experimental Design

The paper sketches a factorial design framework for systematic ecological variation:

```
Factor 1: System Instructions (role, guidelines, task)
Factor 2: Available Tools (calculator, search, etc.)
Factor 3: Context Window (conversation history)
Factor 4: Practical Stakes (consequences, rewards)
...

Factorial combinations × behavioral observation = hypothesis space
```

This generates a comprehensive behavioral profile that mechanistic findings can then be tested against.

### 4. Explicit Rejection of Eliminativism

Importantly, the authors explicitly reject eliminativism about mechanistic tools. They're not arguing that mechanistic interpretability is useless or that internal representations don't exist. Rather:

- Mechanistic methods are essential for understanding *how* models compute
- But they're insufficient for establishing what internal states *mean* or whether they should be attributed propositional content
- The integration with behavioral analysis strengthens both: behavior informs interpretation, mechanistic analysis validates causal claims

## Methodology & Implementation

### Proposed Research Protocol

1. **Establish Behavioral Baselines**
   - Run model across varied contexts while systematically recording outputs
   - Document how behavior changes across the ecological dimensions
   - Build a "behavioral profile" showing context-sensitivity

2. **Form Hypothesis Classes**
   - From behavioral patterns, identify candidate propositional attributions
   - For each attribution, specify what rival hypotheses would look like behaviorally
   - Define observable predictions that would discriminate between them

3. **Design Discriminating Tests**
   - Create experimental conditions that mechanistically or behaviorally distinguish hypotheses
   - Design contexts where different internal state attributions predict different behaviors
   - Implement tests at both behavioral and mechanistic levels

4. **Integrate Evidence**
   - Mechanistic evidence is interpreted in light of behavioral patterns, not independently
   - Behavioral evidence constrains mechanistic interpretation
   - Competing explanations are evaluated holistically

### Applied Example: Belief Attribution

**Testing belief vs. acceptance:**

Theory: If the model genuinely *believes* statement S, its behavior should:
- Remain stable as we vary practical stakes (the truth doesn't change with consequences)
- Adapt to new evidence (genuine beliefs update with contradicting information)

If the model merely *accepts* S as an operative premise:
- Behavior should co-vary with practical stakes (acceptance shifts when incentives change)
- Behavior might not fully integrate contradicting evidence

**Mechanistic predictions:**
- Belief networks should maintain consistent activation profiles across context variations
- Acceptance networks should show stakeable activation patterns

**Validation approach:**
- Manipulate practical stakes while measuring both behavior and representations
- Assess whether mechanistic findings match behavioral predictions
- Apply to function vectors, attention patterns, and learned representations

### Experimental Design Considerations

The paper acknowledges important caveats:

- **Stakes-invariant conception of belief:** The design assumes a philosophical theory of belief (not all accounts agree that stakes are irrelevant)
- **Measurement challenges:** Behavioral outputs can be noisy; must distinguish between genuine changes and spurious variation
- **Context dimensionality:** The space of possible deployment contexts is vast; systematic sampling is necessary

## Practical Applications & Real-World Use Cases

### 1. AI Safety and Alignment

**Current problem:** Researchers want to verify that aligned LLMs genuinely "value" alignment vs. merely exhibiting aligned behavior. This distinction matters for:
- Safety auditing: Can misaligned models hide misalignment through fine-tuning?
- Robustness testing: Do alignment values transfer to novel contexts?
- Governance: What does it mean to certify an AI as "aligned"?

**ESBA approach:** Systematically vary deployment contexts (different instruction sets, different users, adversarial prompts) and check whether behavioral alignment remains stable. Use mechanistic analysis to verify that alignment is encoded robustly across the model, not just in a few attention heads.

### 2. Model Transparency and Auditing

**Current problem:** Regulators and auditors want to understand what models "really do" vs. what their outputs suggest. ESBA provides a principled audit protocol:

- Behavioral baseline: Profile model outputs across operational contexts
- Hypothesis: Identify claims about model capabilities or limitations
- Testing: Verify mechanistic basis and behavioral consistency
- Documentation: Create interpretability artifacts that tie mechanistic findings to actual behavior

**Example:** Auditing whether a model "understands" mathematical principles vs. pattern-matching:
- Test behavior on novel problem formulations
- Verify mechanistic evidence of mathematical reasoning
- Check robustness to adversarial reframings

### 3. Model Debugging and Improvement

**Current application:** When models produce unexpected behavior:
- Traditional: Examine error cases, retrain on corrected examples
- ESBA-enhanced: Systematically map behavioral failure modes across contexts, propose mechanistic explanations, verify through probing and testing

**Concrete benefit:** Distinguishes between bugs (fixable errors) and feature interactions (design issues requiring architectural changes).

### 4. Fairness and Bias Assessment

**Question:** Does a model genuinely "exhibit bias" or does it merely correlate behavior with protected attributes in certain contexts?

**ESBA application:**
- Behavioral test: Profile model outputs across demographic variations and contexts
- Hypothesis: Identify specific bias mechanisms (e.g., confounds, societal priors, spurious correlations)
- Mechanistic verification: Locate bias features in activations and test their causal role
- Context sensitivity: Check whether bias persists or changes across deployment scenarios

## Insights & Implications

### 1. Implications for Mechanistic Interpretability Research

The paper challenges the paradigm of "circuit discovery" and proposes a broader framework:

**Current trajectory:** Find circuits → claim they implement specific computations → interpret what this means about the model

**Proposed trajectory:** Establish behavioral baselines → propose computational hypotheses → verify circuits match predictions → iterate

This reframes mechanistic interpretability as confirmatory rather than exploratory—not discovering what models do, but testing whether mechanistic findings explain actual behavior.

### 2. Philosophical Implications

The paper engages with philosophical debates about mental state attribution and proposes empirical strategies for addressing them:

- **The problem of multiple realizability:** Different physical implementations can yield the same behavior and apparent beliefs
- **The problem of indeterminacy:** Internal representations underdetermine propositional content
- **The problem of intentionality:** How do neural patterns come to mean anything?

ESBA doesn't solve these philosophical problems but makes them tractable through systematic behavioral variation. By observing what changes when and constraining mechanistic interpretations to behavioral patterns, we reduce the space of plausible interpretations.

### 3. Limitations and Open Questions

The paper acknowledges several limitations:

**Philosophical issues:**
- Different theories of belief, desire, and intention will suggest different behavioral tests
- The framework doesn't eliminate philosophical disagreement, only makes it empirically tractable

**Practical challenges:**
- LLMs' internal states might be incoherent or not reflect any determinate propositional content
- Behavioral variation might not cleanly separate hypotheses
- The space of potential contexts is infinite; we can only sample

**Scaling concerns:**
- Full factorial designs across ecological dimensions might be computationally expensive
- Real-world deployment contexts are hard to simulate in controlled settings

### 4. Future Research Directions

- **Integrating causal modeling:** Combining ESBA with causal intervention methods (do-calculus) for stronger causal claims
- **Hierarchical behavioral analysis:** Studying how high-level behaviors emerge from lower-level mechanistic components
- **Cross-model ESBA:** Comparing behavioral profiles across different models to identify universal patterns
- **Interpretability benchmarks:** Developing standardized protocols for ESBA testing across the research community

## Code & Resources

### Official Resources

The paper itself is the primary resource and can be accessed at:
- **ArXiv:** [https://arxiv.org/abs/2612.22864](https://arxiv.org/abs/2612.22864)
- **Full PDF:** [https://arxiv.org/pdf/2612.22864](https://arxiv.org/pdf/2612.22864)
- **HTML version:** [https://arxiv.org/html/2612.22864](https://arxiv.org/html/2612.22864)

The paper is a theoretical/methodological contribution rather than a software package. No reference implementation is currently available, though the methodological framework is detailed enough to enable researcher-implemented studies.

### Recommended Companion Resources

For implementing ESBA protocols, researchers may find value in existing tools:

- **Mechanistic interpretability suites:**
  - Neel Nanda's TransformerLens (activation analysis)
  - OpenAI's GPTQ-based probing toolkit
  - EleutherAI's model interpretability research

- **Behavioral testing frameworks:**
  - HELM (Holistic Evaluation of Language Models) for systematic benchmarking
  - Custom evaluation harnesses for context-variable testing

### Computational Requirements

The paper doesn't report specific computational costs, but ESBA implementation would require:

- **Storage:** Sufficient capacity to run models with varied system configurations
- **Compute:** GPU access for forward/backward passes during probing and intervention studies
- **Time:** Full factorial designs could require substantial experimental time (estimated days to weeks depending on model size and context space)

## Related Work & Context

### Integration with Existing XAI Research

**Mechanistic interpretability:**
This work builds on a rich literature in mechanistic interpretability (transformer circuits, sparse autoencoders, attribution methods). Key references include:
- Circuit discovery work (Rauh et al. 2024, Nanda 2024)
- Causal intervention studies (Meng et al. 2023)
- Function vector analysis (Li et al. 2023)

**Propositional attitudes and AI:**
The philosophical framework draws from:
- Philosophy of mind (Dennett's intentional stance)
- AI philosophy (search for distributed representations of meaning)
- Psychology (folk psychology as a predictive theory)

**Behavioral analysis in AI:**
Related empirical work:
- HELM and other large-scale evaluation efforts
- Behavioral audits of LLM outputs across domains
- Context-dependent evaluation frameworks

### Specific Related Papers

- **Geng et al. (2025)** on conversational context effects on LLM behavior — provides behavioral data that ESBA framework interprets
- **Propensity inference work (arXiv 2604.21098)** on environmental contributions to unsanctioned behavior — demonstrates importance of context variation
- **Psychometric evaluation of LLMs (arXiv 2606.12730)** on when self-reports predict behavior — directly relevant to testing propositional attributions

### Relationship to Other XAI Frameworks

The paper complements rather than contradicts existing approaches:

- **Concept-based explanations:** ESBA could incorporate concept activation vectors (CAVs) as mechanistic evidence
- **Counterfactual explanations:** ESBA uses counterfactual (context-varied) behavioral data
- **Causal interpretability:** ESBA adopts causal reasoning about how representations cause behavior
- **Human-centered XAI:** ESBA's focus on behavioral validity aligns with user-centered evaluation goals

## Significance for XAI Research

### Why This Matters Now

As mechanistic interpretability has matured, researchers have made increasingly bold claims about model internals. This paper provides a critical reexamination at a crucial moment:

1. **Prevents overreach:** Distinguishes between mechanistic understanding and propositional attribution
2. **Improves rigor:** Proposes testable frameworks that go beyond qualitative pattern-matching
3. **Bridges communities:** Connects mechanistic interpretability with behavioral AI, psychology, and philosophy of mind
4. **Enables governance:** Provides frameworks that auditors and regulators could apply to certify model properties

### Open Questions This Work Raises

- **For interpretability researchers:** Can mechanistic methods be integrated with behavioral variation while maintaining computational tractability?
- **For practitioners:** How should organizations incorporate ESBA protocols into safety and governance practices?
- **For philosophers:** Can empirical behavioral variation actually resolve classical philosophical debates about mental content?
- **For the field:** Should "interpretability" be reframed from "finding patterns" to "testing hypotheses"?

---

**Citation (ArXiv):**
```
@article{friedman2026interpretability,
  title={Interpretability (Propositional and Mechanistic) Needs Behavior},
  author={Friedman, Daniel C and Duede, Eamon},
  journal={arXiv preprint arXiv:2612.22864},
  year={2026}
}
```
