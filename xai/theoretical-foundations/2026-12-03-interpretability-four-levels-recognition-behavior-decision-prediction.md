# Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction

**ArXiv ID:** [2612.06379](https://arxiv.org/abs/2612.06379)

## Executive Summary

This paper proposes a hierarchical framework that separates interpretability into four distinct levels: Recognition, Behavior, Decision, and Prediction. The authors demonstrate that frontier-scale models show varying degrees of agreement across these levels, challenging the assumption that model alignment at one level implies alignment at others. This work addresses a fundamental gap in interpretability theory by providing a structured approach to understanding and evaluating what it means to interpret ML models at different conceptual depths.

## Problem Statement

Current interpretability research often treats explanation at the input-output level as monolithic, failing to distinguish between different types of questions we might ask about a model's decision-making process:
- Can the model correctly identify objects or concepts? (Recognition)
- Does the model understand behavioral patterns? (Behavior)
- Can we understand *why* specific decisions are made? (Decision)
- Can the model predict future outcomes given current information? (Prediction)

The lack of a unifying framework leads to:
- Ambiguity about what "interpretability" actually means
- Difficulty comparing interpretability methods across different evaluation targets
- Confusion about which level of interpretation is appropriate for specific applications

## Core Concepts & Theory

### Four-Level Hierarchy

The paper proposes a hierarchical framework where each level builds on the previous one:

**Level 1: Recognition**
- Tests whether the model can correctly identify and classify objects, entities, or concepts
- Measures basic perceptual/semantic understanding
- Forms the foundation for higher-level understanding

**Level 2: Behavior**
- Extends recognition to understand behavioral patterns and regularities
- Tests whether the model captures relational dynamics and contextual patterns
- Includes understanding affordances (what actions are possible in given contexts)

**Level 3: Decision**
- Addresses causal factors influencing specific decisions
- Uses interventions (e.g., patching, ablation) to identify decision-relevant features
- Employs Pearl's natural direct and indirect effect decomposition
- Measures which components causally influence model outputs

**Level 4: Prediction**
- Tests whether the model can forecast future states or consequences
- Requires not just understanding current decisions but predicting outcomes
- Compares actual outcomes with counterfactual alternatives
- The most demanding level requiring full causal understanding

### Mathematical Formulation

The hierarchical structure ensures each level encompasses the previous:
- Recognition (R): `R(model, input) → classification accuracy`
- Behavior (B): `B(model, input, context) → behavioral consistency`
- Decision (D): `D(model, input) → causal attribution via patching`
- Prediction (P): `P(model, state_t) → state_t+1 with accuracy over time horizon`

The paper uses mediation analysis to quantify causal flow: measuring what proportion of total effects are mediated through intermediate decision levels.

## Main Ideas & Key Contributions

### Empirical Framework

1. **Cross-Model Consistency Testing**
   - Evaluates whether independent models learn the same interpretable functions
   - Tests on frontier architectures including sparse MoE, hybrid linear attention, looped MoE, and block discrete diffusion
   - Measured consistency across Recognition (86-98%), Behavior (varying), Decisions (53-70% for cost decisions), and Predictions (38-67% for value dilemmas)

2. **Mediation Analysis Results**
   - Level 3 (Decision) mediates 73.5% to 95.0% of forecast shifts across all tested models
   - Identifies sharp transitions in causal control near middle layers
   - Reveals that decisions are primary drivers of model behavior

3. **Affordance Erasure Experiments**
   - Erasing rank-4 affordance subspaces more impairs target decisions than recognition
   - Demonstrates selective importance of different model components at different levels

4. **Steering and Control Experiments**
   - Cross-domain steering shifts forecasts in opposite directions
   - Fixing decision components nearly eliminates forecast shifts
   - Shows tight coupling between decision level and prediction

### Theoretical Significance

The framework challenges existing interpretability assumptions:
- Models can achieve high recognition accuracy (>90%) while showing only moderate agreement on behavioral patterns
- Decision-level interpretation requires causal methods beyond feature attribution
- Prediction accuracy depends critically on decision-level understanding

## Methodology & Implementation

### Experimental Setup

**Models Tested:**
- Gemma-4-26B-A4B (sparse mixture of experts)
- Qwen3.8-27B (hybrid linear attention)
- Inkling-2-Mini (looped MoE)
- DiffusionGemma-26B-A4B-it (block discrete diffusion)

**Evaluation Metrics:**

1. **Study 1 - Recognition Agreement:**
   - Direct accuracy comparison across models
   - Object identification and semantic understanding
   - Reported: 86-98% agreement for Recognition tasks

2. **Study 2 - Affordance Erasure:**
   - Removes rank-4 subspaces from affordance representations
   - Measures impact on Recognition, Behavior, Decision, and Prediction
   - Shows Decision-level impact exceeds Recognition-level impact

3. **Study 3 - Mediation Analysis:**
   - Pearl's natural direct and indirect effect decomposition
   - Reports Level 3 mediation of 73.5-95.0% of forecast shifts
   - Leave-one-object-out linear probes
   - Locates causal control transitions near middle layers

4. **Study 4 - Temporal Scrambling:**
   - Scrambles sentence blocks in operational logs
   - Measures accuracy drops by level
   - Reported accuracies: Recognition (0.91), Behavior (?), Decision (?), Prediction (0.17)

### Steering Experiments

- **Cross-domain steering:** Different rules applied across domains
- **Decision-fixing:** Holding decision-level representations constant
- Result: Steering shifts nearly eliminated when decisions are fixed

### Limitations

The authors acknowledge:
- Evaluation on frontier models only; small-scale models not tested
- Mediation analysis assumes linear relationships in some formulations
- Temporal scrambling results suggest Prediction level is most fragile
- Some experimental details limited in preprint format

## Practical Applications & Real-World Use Cases

### Autonomous Systems

**Safety-Critical Decision Making:**
- Understanding whether autonomous systems achieve each level of interpretability is crucial
- Decision-level understanding is necessary for safety certification
- Prediction-level interpretation enables proactive safety measures

### Healthcare AI

**Clinical Decision Support:**
- Recognition level: Can the system identify diseases/conditions?
- Behavior level: Does it understand patient behavioral patterns?
- Decision level: Can we explain individual clinical recommendations?
- Prediction level: Can it forecast patient outcomes?

### Finance

**Credit and Risk Assessment:**
- Recognition: Can the model identify borrower profiles?
- Behavior: Does it understand credit behavior patterns?
- Decision: Why was a specific loan denied/approved?
- Prediction: Can it predict default risk?

### Content Moderation

**Policy Enforcement:**
- Recognition: Can the system identify policy violations?
- Behavior: Does it understand context and nuance?
- Decision: Why was specific content flagged/removed?
- Prediction: Can it forecast policy violation trends?

### Regulatory Compliance

**GDPR and AI Act Requirements:**
- Decision-level interpretability meets minimum legal requirements
- Prediction-level understanding enables better risk management
- Hierarchical framework provides structured approach to audit requirements

## Insights & Implications

### Broader Implications for xAI

1. **Reframing Interpretability Research**
   - Current work often conflates different levels of interpretation
   - Community should specify *which* level they're addressing
   - Methods should be evaluated at appropriate level

2. **Model Capability Implications**
   - High performance at recognition doesn't guarantee decision-level understanding
   - Frontier models show 60-70% agreement on value judgments despite 90%+ recognition agreement
   - Suggests different model architectures learn fundamentally different reasoning patterns

3. **Trustworthiness Assessment**
   - Four-level framework provides structured approach to trust verification
   - Different applications require different levels of interpretability
   - Safety-critical systems may need Prediction-level understanding

### Limitations and Open Questions

1. **Scalability:** How do results extend to even larger models?
2. **Mediation Assumptions:** Some analyses assume linear relationships that may not hold
3. **Prediction Fragility:** Why is Prediction level so sensitive to perturbations?
4. **Model Diversity:** Results on frontier models; unclear how well framework generalizes to other architectures

### Future Research Directions

- Extending framework to multimodal models
- Investigating how four levels emerge during training
- Developing new methods specifically targeting Decision and Prediction levels
- Cross-model circuit analysis to understand shared interpretable structures

## Code & Resources

**ArXiv Resources:**
- **Full Paper:** https://arxiv.org/abs/2612.06379
- **Paper HTML:** https://arxiv.org/html/2612.06379
- **Paper PDF:** https://arxiv.org/pdf/2612.06379

**Related Work:**
- Official implementations and supplementary materials: [check ArXiv record for links]
- Code release status: [As noted in preprint, supplementary materials on ArXiv]

**Computational Requirements:**
- Experiments on frontier-scale models (26B+ parameters)
- Mediation analysis and intervention experiments likely require distributed compute
- Approximate compute: substantial GPU resources for model interventions

## Related Work & Context

### Connection to Existing XAI Methods

**Feature Attribution Methods (SHAP, LIME):**
- Primarily address Decision level (why was this decision made?)
- May not capture Behavior-level understanding
- Recognition-level understanding orthogonal to attribution

**Mechanistic Interpretability:**
- Provides tools for all four levels
- Circuit analysis can explain Recognition, Behavior, and Decision
- Prediction requires temporal circuit analysis

**Concept-Based Explanations:**
- Recognition level: Identifying concepts
- Behavior level: Understanding concept interactions
- Decision level: Concept-level decision causal attribution
- Prediction level: Forecasting concept trajectories

### Theoretical Foundations

This work builds on and relates to:
- Pearl's causal inference framework (mediation analysis)
- Behavioral economics and decision theory
- Psychophysics (hierarchical levels of perceptual understanding)
- Mechanistic interpretability literature on circuit discovery

### Positioning in xAI Landscape

The paper addresses a fundamental gap: while field has many methods, there's minimal consensus on what levels of interpretation matter. It provides theoretical structure that:
- Unifies existing work (which methods address which levels?)
- Guides method development (target appropriate level)
- Structures evaluation (level-appropriate metrics)
- Informs practice (which level for which application?)

### Broader xAI Community Impact

Expected influence on:
- Interpretability evaluation frameworks
- Mechanistic interpretability targeting strategies
- Causality and intervention research
- Model transparency and trust assessment
- Regulatory compliance approaches for AI transparency

## Summary

"Interpretability Needs Four Levels" provides a much-needed theoretical framework for distinguishing types of model understanding. By separating Recognition, Behavior, Decision, and Prediction, the paper reveals that high performance at one level doesn't guarantee understanding at others. This work is likely to influence how the xAI community designs, implements, and evaluates interpretability methods, with significant implications for trustworthy AI systems.

---

**Citation:**
Yang, G., & Liu, F. (2026). Interpretability Needs Four Levels: Recognition, Behavior, Decision, and Prediction. arXiv preprint arXiv:2612.06379.
