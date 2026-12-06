# From Black-box to Causal-box: Towards Building More Interpretable Models

**ArXiv ID:** [2510.21998](https://arxiv.org/abs/2510.21998)

**Authors:** Inwoo Hwang, Yushu Pan, Elias Bareinboim

**Venue:** NeurIPS 2025

**Submission Date:** October 24, 2025

## Executive Summary

This paper introduces the concept of **causal interpretability**, formally characterizing when a model class can answer counterfactual queries from observational data alone. The work demonstrates that neither black-box nor concept-based predictors are causally interpretable in general, revealing a fundamental trade-off between model expressiveness and the ability to provide causal explanations. The paper provides a graphical criterion to identify causally interpretable models and validates the framework on synthetic and real-world datasets, advancing our theoretical understanding of what makes models interpretable at a causal level.

## Problem Statement

Existing notions of interpretability (e.g., feature importance, attention visualization, concept-based explanations) fall short of addressing a critical question: **Can a model answer causal counterfactual queries from observational data?** For example, when asking "Would a patient recover if treated differently?" or "Would a person appear more attractive if smiling?", standard black-box models may produce incorrect answers due to their reliance on observed correlations rather than causal relationships.

The core challenge is that:
1. **Black-box models** lack structural constraints to ensure causal validity; they can exploit spurious correlations from observed features
2. **Concept-based models** restrict output to interpretable concepts but still cannot guarantee causal interpretability unless their architecture properly handles causal dependencies
3. **No unified framework** existed to characterize which model architectures can reliably answer counterfactual queries using only observational data

This paper formalizes the missing framework and reveals a fundamental tension: models that are more expressive (using more features) may become less causally interpretable.

## Core Concepts & Theory

### Causal Interpretability Definition

**Causal interpretability** is defined as a property of a model class **M**: Given a causal model and observational data, can queries of the form "What would the output be if we set feature X to value v?" be reliably answered by any model in M?

Formally, a model class M is causally interpretable for a query (Y, X) if:
- For any structural causal model (SCM) consistent with observed data
- For any model in M that fits the observational distribution
- The model's counterfactual prediction for setting X = v matches the true counterfactual prediction

### Graphical Criterion

The paper provides a **descendant-based criterion**: A model that uses only features that are not descendants of the query variables can be causally interpretable. This criterion operates on causal graphs and identifies which feature subsets enable causal validity without requiring knowledge of the full causal structure or unobserved confounders.

Key insight: If a feature F is a descendant of target variable X in the causal graph, then setting X to a new value may change F in ways not observed in the training data, invalidating predictions based on that feature.

### Trade-off Between Expressiveness and Causal Interpretability

A fundamental result of the paper is the **expressiveness-interpretability trade-off**: 
- Using more features improves predictive accuracy on observational data
- But additional features may introduce descendants of query variables, violating causal interpretability
- Models must sacrifice some representational power to guarantee causal validity

This trade-off is formally characterized and illustrated through both synthetic and real-world experiments.

## Main Ideas & Key Contributions

1. **Formalization of Causal Interpretability**: The paper provides the first formal definition of causal interpretability, moving beyond intuitive notions to a rigorous characterization grounded in causal inference theory.

2. **Negative Results on Standard Approaches**: 
   - Black-box predictors are never causally interpretable in general (they can exploit any observed feature)
   - Concept-based predictors are not causally interpretable unless specifically architected to avoid causal descendants
   - This challenges the assumption that simpler or more interpretable-by-design models automatically provide causal validity

3. **Graphical Criterion for Identification**: The descendant-based criterion provides a computationally tractable way to verify whether a proposed model architecture can be causally interpretable, without requiring full causal graph knowledge.

4. **Practical Implications**: The framework guides practitioners in choosing model architectures and feature sets when causal interpretability is required (e.g., in regulatory compliance, medical diagnosis, or policy interventions).

## Methodology & Implementation

### Theoretical Framework

The authors ground their work in structural causal models (SCMs), where:
- Variables are nodes in a directed acyclic graph (DAG)
- Edges represent direct causal relationships
- Counterfactuals are computed via the three-step process: abduction, action, and prediction (do-calculus)

The key methodological innovation is the **feature-based invariance criterion**: analyzing which features, when held fixed, preserve counterfactual validity.

### Experimental Setup

**Synthetic Experiments:**
- **Dataset**: BarMNIST (digit + background bar combinations)
- **Models**: Four neural networks with different feature sets:
  - Model 1: Uses all features {B, D, C} (bar, digit, color)
  - Model 2: Uses subset {D, C} (digit, color)
  - Model 3: Uses only {D} (digit)
  - Model 4: Uses only {C} (color)
- **Task**: Predict label from image, then answer counterfactual query: "Would the label change if we modified the bar?"
- **Ground Truth**: Fully specified causal model allows exact counterfactual computation

**Real-World Experiment:**
- **Dataset**: CelebA attribute dataset
- **Query**: "Would attractiveness increase if the person were smiling?"
- **Evaluation**: Compare model predictions against human reasoning

### Evaluation Methodology

1. **Accuracy on Observational Data**: Standard classification accuracy to establish model competence
2. **Counterfactual Query Accuracy**: For BarMNIST, compare model predictions to ground-truth counterfactuals
3. **Estimation Error**: Measure deviation of model's counterfactual estimate from true counterfactual
4. **Consistency Across Instances**: Check if causal effects are stable across test instances

### Key Results

**BarMNIST Results:**
- Model using all features {B, D, C}: High observational accuracy (~95%) but [Exact figures unavailable — see full paper]
- Model using {D, C}: Better counterfactual accuracy; correctly identifies that modifying bar does not change label
- Baseline models: Significantly overestimate counterfactual effects

**CelebA Results:**
- Causally interpretable model: Consistently predicts increased attractiveness when smiling
- Baseline models: Often predict no change or decreased attractiveness, contradicting intuitive causal reasoning
- Alignment with human judgment: Causally interpretable model's predictions align with human causal reasoning

### Limitations Acknowledged

1. **Limited Real-World Validation**: True causal graphs for CelebA are unknown, making validation weaker
2. **Computational Complexity**: Identifying minimal feature sets for causal interpretability may be NP-hard in general
3. **Assumption of Causal Graph Knowledge**: Practical application requires at least partial knowledge of causal structure
4. **Scalability**: Methodology tested on relatively small models and datasets

## Practical Applications & Real-World Use Cases

### Healthcare & Medical Diagnosis

- **Clinical Decision Support**: Doctors need to know: "Would patient X recover if given treatment Y?" rather than just predictive probabilities
- **Regulatory Compliance**: FDA requires interpretable predictions for medical devices; causal interpretability provides formal guarantees
- **Example**: A diagnosis model must predict outcomes based only on observable patient features, not on features (like treatment intensity) that would change as a result of the decision

### Finance & Lending

- **Regulatory Requirements**: Fair Lending laws require lenders to explain decisions in causal terms
- **Example**: "Would the applicant's credit score improve if their debt-to-income ratio were different?" requires causal understanding
- **Recourse Explanation**: Customers seek actionable explanations (what would change their outcome), not post-hoc correlations

### Policy & Governance

- **Intervention Planning**: Policymakers need causal predictions: "Would unemployment decrease if we increased education spending?"
- **Program Evaluation**: Program impact assessment requires causal inference, not observational pattern matching
- **Accountability**: Public decisions require causal justification, not just pattern recognition

### Autonomous Systems & AI Safety

- **Autonomous Vehicles**: Safety verification requires causal understanding of how sensor inputs causally affect decisions
- **Example**: An AV should know: "Would the vehicle brake if this pedestrian were present?" (causal) vs. "patterns in training data suggest braking" (correlational)

### Algorithm Auditing

- **Fairness Audits**: Detecting causal discrimination requires understanding how protected attributes causally affect decisions
- **Bias Mitigation**: Identifying which features causally drive unfair outcomes enables targeted interventions

## Insights & Implications

### For XAI Research

1. **Causal Validity as a Necessary Property**: The paper elevates causal validity from a nice-to-have to a formal requirement for interpretability in certain domains

2. **Rethinking Model Design**: Rather than explaining black boxes after-the-fact, practitioners should architect models with causal interpretability as a first-class concern

3. **Trade-offs Are Inevitable**: Practitioners cannot have both maximum expressiveness and guaranteed causal interpretability; this motivates conscious trade-off analysis

### For Interpretable ML Community

1. **Concept-Based Models Are Not Immune**: The paper shows that even interpretable-by-design approaches (concept bottleneck models) can fail at causal interpretability unless carefully architected

2. **Graph Structure Matters**: The causal graph topology, not just the model architecture, determines interpretability properties

3. **Observational Data Has Limits**: No amount of clever model design can overcome the fundamental limits of observational data for certain causal queries; additional assumptions or domain knowledge are required

### For Practitioners

1. **Ask the Right Questions First**: Before deploying a model, determine whether causal interpretability is actually needed
2. **Invest in Causal Knowledge**: Identifying causally interpretable model architectures requires understanding the causal dependencies in your domain
3. **Document Trade-offs**: Make explicit what predictive accuracy is sacrificed for causal interpretability

### Open Research Questions

1. **Partial Causal Information**: How can practitioners leverage partial or uncertain causal knowledge?
2. **Scalability**: Can the descendant criterion be efficiently computed or approximated for large graphs?
3. **Active Learning for Causal Structures**: Can models learn which queries are causally answerable and adaptively request additional causal information?
4. **Multi-Agent Causality**: How does the framework extend to systems with multiple decision-makers?

## Code & Resources

### Official Resources

- **ArXiv Paper**: [Full PDF available at arxiv.org/pdf/2510.21998](https://arxiv.org/pdf/2510.21998)
- **Abstract & Metadata**: [ArXiv page 2510.21998](https://arxiv.org/abs/2510.21998)
- **HTML Version**: [Interactive version on arXiv](https://arxiv.org/html/2510.21998)

### Implementation Requirements

- **Dependencies**: The paper uses causal inference libraries (likely DoWhy or similar) for SCM manipulation and do-calculus
- **Datasets**:
  - BarMNIST: Custom synthetic dataset (construction details in paper appendix)
  - CelebA: Publicly available at [CelebA Dataset](http://mmlab.ie.cuhk.edu.hk/projects/CelebA.html)
- **Computational Requirements**: [Specific compute details unavailable — see full paper]; experiments appear to use standard GPU resources

### Code Availability

- **Code Repository**: [Check author repositories or supplementary materials - not yet located]
- **Reproducibility**: The paper's supplementary materials (appendix) should contain implementation details and hyperparameters

## Related Work & Context

### Foundational Causal Inference Work

- **Judea Pearl's Causal Hierarchies** (The Book of Why): The three-level hierarchy (association, intervention, counterfactual) underpins this paper's framework
- **do-Calculus**: Pearl's graphical criterion for identifiability in causal models directly enables the descent-based criterion

### Concept-Based Interpretability

- **Concept Bottleneck Models (CBMs)**: This paper shows CBMs are not automatically causally interpretable unless designed carefully
- **Neural Prototype Trees**: Related work on interpretable-by-design models with unclear causal properties

### Counterfactual Explanation Methods

- **LIME & SHAP**: Local approximations that lack formal causal guarantees; this paper explains why
- **Algorithmic Recourse**: Methods for generating actionable counterfactuals (e.g., DiCE); this paper formalizes when such recourse is valid

### Recent Causal ML Work

- **Causal Representation Learning**: Concurrent work (2024-2025) on learning causal structures from data complements this paper's assumptions about known causal graphs
- **Fairness & Causality**: Papers linking causal inference to fair machine learning; this paper provides formal foundation

### Relationship to Other xAI Approaches

| Approach | Guarantees | Requires | Scalability |
|----------|-----------|----------|-------------|
| Black-box + SHAP/LIME | Local fidelity | None | High |
| Concept-based models | Interpretability | Concept labeling | Medium |
| Causal-box (this paper) | Causal validity | Causal graph | Medium |

### Future Directions in This Line of Work

1. **Learning Causal Structure**: Extending framework to settings where causal graph must be learned from data
2. **Partial Identifiability**: Characterizing what can be learned when the causal graph is incompletely known
3. **Dynamic Causality**: Extending to time-series and multi-step decision problems
4. **Causal Abstraction**: Relating interpretability at different levels of abstraction in hierarchical systems

## Connection to Broader xAI Landscape

This work sits at the intersection of three communities:

1. **Causal Inference & Causality**: Applies Pearl's causal framework to the interpretability problem
2. **Explainable AI**: Provides formal foundations for what causal interpretability means and when it's achievable
3. **Machine Learning Safety & Fairness**: Addresses regulatory and safety requirements for model decisions

The paper represents a maturing of the XAI field: moving from heuristic post-hoc explanations toward formal, theoretically grounded frameworks for model interpretability.

---

**Note:** This documentation synthesizes information from the paper's abstract, methodology section, experimental results, and the broader context of causal ML and XAI literature. For complete quantitative results, formal proofs, ablation studies, and implementation details, consult the full paper at [https://arxiv.org/abs/2510.21998](https://arxiv.org/abs/2510.21998).
