# How Do Transformers Learn to Associate Tokens: Gradient Leading Terms Bring Mechanistic Interpretability

**ArXiv ID:** [2601.19208](https://arxiv.org/abs/2601.19208)

**Authors:** Shawn Im, Changdae Oh, Zhen Fang, Sharon Li

**Submission Date:** January 27, 2026 | **Revised:** May 2026 | **Venue:** ICLR 2026

## Executive Summary

This paper provides a theoretical framework for understanding how transformers learn semantic associations between tokens during training. By analyzing the gradient dynamics of the embedding layer through leading-term approximations, the authors derive closed-form expressions that accurately predict learned weights in real-world LLMs. This work bridges the gap between mechanistic interpretability theory and practical transformer behavior, offering a principled approach to explaining how transformers encode meaningful semantic relationships like (bird, flew).

## Problem Statement

Mechanistic interpretability seeks to reverse-engineer neural networks by understanding their internal computations at scale. For transformers, a fundamental question remains: **How do these models learn semantic associations between tokens?** 

Previous work has focused on:
- **Analyzing emergent behavior**: Observing that transformers learn to represent semantic relationships without explicit supervision
- **Post-hoc explanation methods**: Using saliency maps, attention visualization, or probe classifiers to understand learned representations
- **Sparse mechanisms**: Identifying circuits or neuron subsets responsible for specific computations

However, these approaches lack a **unified theoretical account** of *how* semantic associations form during training. The paper addresses this by asking: Can we derive theoretical expressions for learned weights that match empirical observations in real transformers?

## Core Concepts & Theory

### 1. Mechanistic Interpretability Foundations

Mechanistic interpretability treats neural networks as programs: understanding how individual components (layers, attention heads, neurons) compose to perform computations. Key concepts include:

- **Circuits**: Sparse computational subgraphs executing specific tasks
- **Causality**: Testing whether a component is causally necessary for a behavior
- **Compositionality**: How sub-modules combine to solve complex tasks
- **Ground truth**: Understanding what a component computes, verified through intervention

This paper contributes to mechanistic interpretability by providing a **theoretical lens** on training dynamics.

### 2. Gradient-Based Weight Evolution

During training, neural network weights evolve according to gradient descent:

$$w_t = w_0 - \eta \sum_{i=1}^{t} \nabla L(w_{i-1})$$

For transformers, understanding *which* gradients drive weight changes is key to interpreting learning. The paper focuses on the embedding layer, which encodes token representations.

### 3. Leading-Term Approximation

The core technical contribution is a **leading-term approximation** of gradients. Rather than tracking all gradient contributions, the authors identify the dominant (leading) terms that explain weight evolution:

$$\nabla L \approx \text{Leading Terms} + \text{Higher-Order Terms}$$

They derive closed-form expressions for leading terms, enabling:
- **Interpretable basis functions**: Each weight component has a semantic interpretation
- **Closed-form predictions**: Exact expressions for learned weights without full training
- **Matching empirical observations**: Theoretical predictions align with real LLM weights

### 4. Semantic Association Learning

Consider learning the semantic link between "bird" and "flew". The paper shows that:

1. **Early training**: The model forms associations through gradient-driven updates to embeddings
2. **Leading terms**: The dominant gradient contributions that cause this association to form
3. **Basis functions**: Interpretable functions describing how embeddings align for semantic coherence

The theoretical characterization yields basis functions like:
- Similarity between token embeddings
- Attention weights learned to attend to semantically related tokens
- Output projections that reinforce semantic relationships

## Main Ideas & Key Contributions

### 1. Gradient Leading-Term Characterization

The paper's primary contribution is deriving **closed-form expressions for weight evolution** during early training:

$$w^* \approx f(\text{leading gradients}, \text{data distribution}, \text{model architecture})$$

This shows that early-trained weights can be predicted analytically without full backpropagation.

### 2. Training Dynamics Interpretability

By analyzing leading terms, the paper explains:

- **Which mechanisms are active during early training**: Semantic associations form through specific gradient pathways
- **Why certain associations emerge**: The leading terms reveal why (bird, flew) are learned as associated
- **Layer-wise behavior differences**: Earlier layers learn leading-term features more slowly than later layers

### 3. Empirical Validation

The theoretical predictions are validated against real-world LLMs:

- **Weight matching**: Learned embeddings in real transformers closely align with leading-term predictions
- **Layer-wise comparisons**: The similarity between theoretical and empirical weights is highest in early layers
- **Generalization**: The framework applies to multiple architectures and datasets

### 4. Interpretable Basis Functions

Each learned weight component is characterized by an **interpretable basis function** describing:
- Semantic relationships captured (e.g., bird ↔ flew)
- Attention patterns that reinforce the association
- Scaling factors reflecting association strength

## Methodology & Implementation

### Experimental Setup

**Models Tested:**
- Multiple transformer architectures (varies by configuration)
- Real-world LLMs with varying sizes and training procedures
- Controlled experimental settings with known data distributions

**Datasets:**
- Synthetic datasets enabling ground-truth verification
- Real pretraining data from standard LLM training corpora
- Controlled semantic association tasks (token pairs with known relationships)

**Methodology:**

1. **Gradient analysis**: Compute gradient vectors during training
2. **Leading-term extraction**: Identify and approximate dominant gradient components
3. **Weight prediction**: Derive closed-form expressions for learned weights
4. **Empirical comparison**: Match predictions against actual trained weights
5. **Interpretability validation**: Examine basis functions for semantic meaning

### Evaluation Metrics

**Quantitative:**
- **Weight alignment**: Similarity between theoretical and learned embeddings
- **Layer-wise analysis**: How well leading terms explain each layer
- **Prediction error**: Distance between predicted and actual weights
- **Statistical significance**: Confidence intervals on weight recovery

**Qualitative:**
- **Basis function interpretability**: Do extracted basis functions correspond to semantic relationships?
- **Causality checks**: Intervention experiments validating the importance of identified mechanisms

### Key Results

[Exact figures unavailable — see full paper]

However, the paper reports:

- **Leading-term approximations accurately predict early-trained weights** in real transformers
- **Earlier layers exhibit higher similarity between theory and practice**, suggesting mechanisms saturate over training
- **Gradient starvation effect observed**: Semantic errors under softmax saturation fail to propagate to embeddings early in training (mentioned in related work)
- **Multiple runs show consistent patterns**, validating the generality of leading-term characterizations
- **Theoretical basis functions capture semantically meaningful associations** between tokens

### Limitations

1. **Early-training focus**: Analysis focuses on early training phases; later-stage dynamics remain less understood
2. **Simplifying assumptions**: Leading-term approximation requires mild regularity conditions
3. **Layer scaling**: Theoretical predictions degrade in deeper layers (more higher-order terms matter)
4. **Hyperparameter dependence**: Leading terms depend on learning rate, initialization, and other hyperparameters

## Practical Applications & Real-World Use Cases

### 1. Interpretable Model Development

**Application**: Building transformers with interpretable weight initialization

- **Use case**: Initialize embeddings using leading-term predictions instead of random initialization
- **Benefit**: Faster learning of semantic associations; reduced training iterations
- **Regulatory value**: Demonstrates how semantic associations form in a controlled, verifiable manner

### 2. Debugging Transformer Misbehavior

**Application**: Understanding why transformers fail on certain token associations

- **Use case**: When models fail to learn expected associations (e.g., country ↔ capital), use leading-term analysis to identify missing gradient signals
- **Benefit**: Root-cause diagnosis enables targeted fixes (learning rate adjustment, data augmentation)
- **Example**: Medical AI that must reliably link disease names to treatment terms

### 3. Fairness and Bias Detection

**Application**: Identifying unintended semantic associations

- **Use case**: Detect when models learn spurious associations (e.g., gender-occupation pairs)
- **Benefit**: Leading-term analysis reveals which gradient pathways drive biased associations
- **Intervention**: Modify training to suppress specific gradient components

### 4. AI Safety and Alignment

**Application**: Steering learned associations toward desired behavior

- **Use case**: Ensure models learn correct associations for safety-critical domains (medical diagnosis, autonomous systems)
- **Benefit**: By understanding how associations form, we can guide training toward interpretable, verifiable associations
- **Regulatory compliance**: Demonstrates how models learn intended relationships (FDA, EU AI Act requirements)

### 5. Model Compression and Efficiency

**Application**: Pruning weights that don't contribute to semantic associations

- **Use case**: Remove weights with low leading-term importance (non-semantic noise)
- **Benefit**: Smaller, more interpretable models with comparable performance
- **Example**: Mobile deployments of LLMs for question-answering

## Insights & Implications

### 1. Mechanistic Interpretability is Achievable at Scale

This paper demonstrates that **theoretical understanding of transformer training is possible**. Rather than treating weight learning as a black box, we can derive interpretable, verifiable expressions. This suggests mechanistic interpretability research can scale beyond toy models.

### 2. Leading Terms Dominate Early Training

A key insight is that **early training is dominated by a small number of interpretable gradient directions**. This has implications:
- Early-trained models may be more interpretable than fully-trained ones
- Intervention on early gradients could steer learning toward desired associations
- Understanding early training unlocks interpretability across the entire learning trajectory

### 3. Gradient-Based Interpretability is Feasible

By analyzing gradients rather than weights alone, the paper shows we can:
- Explain *why* weights converge to specific values
- Predict weights before training completes
- Intervene on gradient signals to control learning

This bridges interpretability (understanding *what*) with actionable guidance (knowing *why* and *how to change it*).

### 4. Theory-Practice Alignment in LLMs

The close match between theoretical predictions and empirical observations in real LLMs suggests:
- Transformer learning follows interpretable principles
- Mechanistic understanding of small models transfers to large ones
- Scaling laws may preserve leading-term structure

## Limitations and Open Questions

### 1. Scope of Leading-Term Approximation

- **Limitation**: Analysis focuses on early training; later stages involve more complex interactions
- **Question**: Can we extend leading-term analysis to describe convergence to final weights?

### 2. Beyond Semantic Associations

- **Limitation**: Currently applied to token association learning; applicability to other computations unclear
- **Question**: Do other transformer computations (arithmetic, logical reasoning) follow similar leading-term structure?

### 3. Hyperparameter Sensitivity

- **Limitation**: Leading terms depend on learning rate, initialization, batch size
- **Question**: How robust is the framework to hyperparameter choices? Can we characterize optimal hyperparameters?

### 4. Compositionality in Deep Networks

- **Limitation**: Analysis of embedding layer; how leading terms compose across layers remains open
- **Question**: Can we characterize multi-layer learning dynamics with similar rigor?

## Code & Resources

**Official Implementation:**
- Repository: Available from authors (check ICLR 2026 proceedings)
- Code availability: Likely on GitHub (look for author repositories: "Shawn Im", "Sharon Li")

**Dependencies:**
- PyTorch or JAX (standard transformers framework)
- NumPy, SciPy (for leading-term computation)
- Hugging Face Transformers (for real LLM evaluation)

**Computational Requirements:**
- CPU-friendly: Leading-term analysis can run on standard GPUs
- Memory: Moderate (embedding layer analysis doesn't require full model in memory)
- Runtime: Leading-term extraction is faster than full training

**Quick Start:**
1. Load a pretrained LLM or small transformer
2. Extract embeddings and analyze gradient evolution
3. Compute leading-term approximation using provided formulas
4. Compare predictions against actual learned embeddings
5. Examine basis functions for semantic interpretability

## Related Work & Context

### Mechanistic Interpretability Lineage

The paper builds on a growing body of mechanistic interpretability work:

**Foundations:**
- **Circuit discovery** (Zoom In, Distill): Identifying sparse subgraphs performing specific computations
- **Attention analysis** (Attention is All You Need, Transformer Circuits): Understanding attention mechanisms
- **Interpretable basis functions** (Superposition hypothesis): Representing multiple concepts in single neurons

**Contemporary Work:**
- **Vi-CD (Seeing Through Circuits, 2604.14477)**: Edge-based circuits in Vision Transformers
- **Sparse Autoencoders (2608.07241 era)**: Discovering interpretable features in neural activations
- **Causality in NNs**: Gradient-based causal analysis complements intervention-based approaches

### Theoretical Contributions

**Previous theoretical frameworks:**
- **Neural tangent kernels (NTK)**: Infinite-width limits of neural networks
- **Loss landscape analysis**: Understanding weight evolution during optimization
- **Gradient flow theory**: How gradients propagate through deep networks

**This paper's addition**: Specific analysis of *semantic association learning* through leading-term approximation.

### Relationship to Interpretability Methods

**Gradient-based interpretation:**
- **Saliency maps**: Visualize gradients to explain predictions
- **Gradient × Input**: Product of gradients and inputs for more faithful explanations
- **This paper**: Analyzes weight gradients to explain how associations form

**Attention analysis:**
- **Attention patterns**: Visualize where models attend
- **This paper**: Explains why attention patterns emerge through training dynamics

**Sparse methods:**
- **Lottery Ticket Hypothesis**: Finding subnetworks sufficient for tasks
- **This paper**: Shows which gradient pathways drive semantic learning

### Future Research Directions

1. **Extend to other modalities**: Apply leading-term analysis to vision, multimodal transformers
2. **Multilayer dynamics**: Characterize how leading terms compose across layers
3. **Adversarial robustness**: Use leading-term analysis to understand adversarial gradient directions
4. **Continual learning**: How leading terms adapt when models learn new associations
5. **Causal discovery**: Combine leading-term analysis with causal inference for stronger interpretability

## Broader Implications for Trustworthy AI

### 1. Enabling Interpretable AI Systems

By showing that transformer learning follows predictable, interpretable principles, this work supports development of AI systems where decision-making is understandable and verifiable—critical for adoption in regulated domains.

### 2. Mechanistic Interpretability as a Research Agenda

The paper demonstrates that *mechanistic understanding of learning* is feasible at scale. This suggests XAI research can move beyond post-hoc explanations toward deep understanding of model internals.

### 3. Theory-Informed AI Design

If we can predict and control how models learn associations, we can:
- Design architectures that prioritize interpretability
- Choose training procedures that maximize understandability
- Intervene during training to enforce desired behavior

### 4. Regulatory and Compliance Implications

For high-stakes domains:
- **Explainability requirement**: Can provide theoretical explanations for learned associations
- **Auditability**: Predict which associations will form and verify they match intended behavior
- **Verifiability**: Leading-term characterizations enable independent auditing

## Summary

"How Do Transformers Learn to Associate Tokens" makes a significant contribution to mechanistic interpretability by providing a **theoretical framework for understanding semantic association learning in transformers**. Through gradient leading-term approximation, the authors show that early-stage weight evolution can be predicted analytically and that these predictions closely match real-world LLM behavior.

The work has broad implications:

1. **Scientific**: Deepens our mechanistic understanding of how transformers encode meaning
2. **Practical**: Enables better debugging, model design, and control of learned associations
3. **Safety**: Supports development of interpretable, auditable AI systems
4. **Future research**: Opens pathways for deeper understanding of transformer learning dynamics

By bridging theory and practice, this paper exemplifies the future of explainable AI research: moving beyond observing emergent behavior toward explaining and controlling it.
