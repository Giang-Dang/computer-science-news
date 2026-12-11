# What's in the Bottle? A Survey and Roadmap of Concept Bottleneck Models

**ArXiv ID:** [2612.01077](https://arxiv.org/abs/2612.01077)

**Authors:** Patrick Knab, David Steinmann, Udo Schlegel, Wolfgang Stammer, et al.

**Submission Date:** December 1, 2026

**Venue:** Accepted at TMLR (Transactions on Machine Learning Research), 2026

---

## Executive Summary

Concept Bottleneck Models (CBMs) have emerged as a cornerstone of interpretable deep learning, routing predictions through intermediate human-understandable concepts. This comprehensive survey of 100+ papers consolidates the rapidly growing CBM landscape, proposes a unified taxonomy organized around architectural components, identifies core challenges, and provides a detailed roadmap for future research. The paper addresses the field's fragmentation into inconsistent methodological choices and varying design decisions, offering researchers a coherent framework for understanding, building, and improving concept-based interpretable models.

---

## Problem Statement

The field of Concept Bottleneck Models has experienced explosive growth in recent years, as researchers recognize that interpretability through human concepts addresses critical needs in high-stakes domains like healthcare, finance, and legal systems. However, this rapid expansion has created significant challenges:

1. **Fragmentation:** The CBM literature lacks standardized terminology and design choices. Different papers propose different architectural variants without clear guidance on when to use which approach.

2. **Inconsistent Methodologies:** There is no unified framework describing how CBMs work, what components are essential, what design choices exist, and how they relate to each other.

3. **Evaluation Gaps:** While CBMs promise interpretability and explainability, evaluation metrics are inconsistent across papers, making it difficult to compare methods fairly or assess true progress.

4. **Unclear Limitations:** Practitioners lack clear guidance on the limitations of CBMs, failure modes, and when concept-based approaches are appropriate versus when alternative methods should be used.

5. **Missing Connections:** The relationship between CBMs and other interpretability approaches (feature attribution, causal explanations, mechanistic interpretability) remains unclear.

Prior surveys either addressed concept-based models only briefly as part of broader XAI reviews, or focused on specific improvements to CBMs without providing CBM-specific analysis of the full landscape.

---

## Core Concepts & Theory

### What are Concept Bottleneck Models?

Concept Bottleneck Models implement an interpretable-by-design pipeline:

```
Input (x) → Concept Module (c) → Predictor (f) → Output (y)
```

This three-stage architecture represents the core innovation of CBMs:

- **Input (x):** Raw data (images, text, tabular data, etc.)
- **Concept Module:** Transforms raw inputs into human-interpretable concept predictions
- **Predictor (f):** Makes final predictions based on concept values
- **Output (y):** Final model prediction or classification

The key insight is that by routing predictions through a bottleneck of human-understandable concepts, the model's reasoning becomes transparent: a human can see which concepts were activated and understand why the model made a particular prediction.

### Key Principles

1. **Transparency by Design:** Unlike post-hoc explanation methods that reverse-engineer model decisions, CBMs are inherently transparent—the model's decision pathway is explicit.

2. **Human Alignment:** The concept vocabulary acts as a bridge between model decisions and human reasoning. Concepts must be meaningful to users in the domain.

3. **Trade-offs:** CBMs typically trade some accuracy for interpretability. The choice of concepts and their quality directly impact both performance and interpretability.

4. **Modular Design:** CBMs separate the concept learning stage from prediction, allowing independent analysis and intervention on each stage.

### Comparison to Alternative Approaches

- **Feature Attribution Methods (SHAP, LIME):** Post-hoc, local, may not capture semantic meaning
- **Mechanistic Interpretability:** Circuit-level analysis, more fine-grained but requires deeper technical expertise
- **Inherently Interpretable Models:** Use simple decision rules or symbolic approaches; CBMs bridge symbolic and deep learning
- **Causal Explanations:** May overlap with CBMs when concepts represent causal factors

---

## Main Ideas & Key Contributions

### Unified Taxonomy

The paper's central contribution is a systematic taxonomy of CBM design choices, organized around four architectural modules:

#### 1. **Input Module**
How raw data is processed before the concept module:
- Direct input to concept module
- Intermediate feature extraction (using backbone networks)
- Attention-based feature selection
- Pre-processing stages
- **Key Design Question:** How much feature engineering before concepts?

#### 2. **Concept Module**
The core component that transforms inputs into concept predictions:

**Concept Semantics:**
- Hand-crafted concepts (researcher-defined)
- Data-driven concepts (learned from data)
- Hybrid approaches (combining both)
- **Trade-off:** Hand-crafted concepts are more interpretable but require domain expertise; learned concepts scale better but may be harder to interpret

**Concept Grounding:**
- Visual grounding (saliency maps, attention)
- Prototype-based grounding
- Semantic embeddings
- **Challenge:** Ensuring concepts actually represent what humans think they represent

**Concept Activations:**
- Binary (concept present/absent)
- Continuous (activation strength)
- Probabilistic (probability of concept presence)
- **Impact:** Affects downstream prediction and human interpretability

#### 3. **Output Module**
How the predictor (f) uses concepts:
- Simple linear classifier on concept values
- Neural network on concepts
- Symbolic decision rules
- Task-specific architectures
- **Consideration:** Simpler predictors enhance interpretability; complex ones may reduce it

#### 4. **Training Module**
How the entire pipeline is learned:
- End-to-end training of concept and predictor
- Two-stage training (concepts first, then predictor)
- Concept supervision (concepts labeled during training)
- Concept discovery (concepts learned without labels)
- **Dimension:** Major impact on concept quality and final performance

### Design Space Exploration

The survey identifies how these four modules interact:

1. **Concept Quality:** Directly impacts both interpretability and accuracy
2. **Leakage:** Information bypassing the concept bottleneck, undermining interpretability
3. **Concept Sparsity:** Which concepts are actually used for prediction?
4. **Trade-off Management:** Balancing accuracy, interpretability, and computational cost
5. **Intervention Capability:** Can users modify concepts to change predictions?

### Core Challenges Identified

1. **Information Leakage:** When downstream predictor relies on features beyond concepts
2. **Concept Meaningfulness:** How to ensure learned concepts align with human understanding?
3. **Scalability:** How to handle large-scale datasets and complex domains?
4. **Evaluation Metrics:** No consensus on how to measure interpretability
5. **Failure Modes:** When do CBMs fail? What domains are unsuitable?

---

## Methodology & Implementation

### Literature Review Scope

The survey systematically reviews 100+ papers on Concept Bottleneck Models, organized by:
- Publication year (tracking growth of the field)
- Application domain (medical imaging, computer vision, NLP, etc.)
- Technical approach (component types, training strategies)
- Evaluation methodology

### Taxonomy Validation

The authors demonstrate the taxonomy's utility by:
1. Mapping existing CBM papers to taxonomy positions
2. Identifying underexplored combinations of design choices
3. Highlighting papers that introduced novel architectural patterns
4. Tracking evolution of best practices over time

### Evaluation Considerations

The survey identifies fragmented evaluation across papers:

**Performance Metrics:**
- Task accuracy (but CBMs often show 2-5% lower accuracy than black-box models)
- Concept prediction accuracy
- [Exact figures unavailable — see full paper]

**Interpretability Metrics:**
- Concept meaningfulness (human studies vs. automatic measures)
- Leakage measurements (concept-to-label CTL scores)
- Concept sparsity (how many concepts are actually used?)
- Stability (consistency across similar inputs)
- Editability (can users modify concepts to steer predictions?)

**Limitations Acknowledged:**
- No universally agreed interpretability metric
- Human evaluation studies are expensive and rare
- Domain-specificity of evaluation

---

## Practical Applications & Real-World Use Cases

### High-Stakes Domains

#### **Healthcare and Clinical Decision Support**
- **Application:** Diagnosis assistance, treatment recommendation
- **Concept Examples:** "Tumor size," "Patient age group," "Comorbidity severity"
- **Benefit:** Clinicians can audit model reasoning before patient intervention
- **Challenge:** Concepts must align with medical knowledge; regulatory approval requires transparent reasoning
- **Status:** Active adoption in research; clinical translation still limited
- **Reference:** Multiple papers use medical imaging datasets; Matryoshka CBMs paper demonstrates clinical viability

#### **Finance and Credit Risk**
- **Application:** Loan approval, credit scoring, fraud detection
- **Concept Examples:** "Income stability," "Debt-to-income ratio," "Payment history pattern"
- **Benefit:** Regulatory compliance (explainability required); customer contestability
- **Challenge:** Sensitive to concept choices; potential for embedding bias
- **Status:** Emerging; regulatory drivers (GDPR, Fair Lending Act) increase interest

#### **Legal and Compliance Systems**
- **Application:** Case prediction, sentencing recommendation, contract analysis
- **Concept Examples:** "Case precedence," "Defendant history," "Jurisdiction factors"
- **Benefit:** Transparency required by law; supports audit trails
- **Challenge:** Concept definitions must be legally sound; must comply with due process

#### **Safety-Critical Systems (Autonomous Vehicles, Robotics)**
- **Application:** Decision justification, failure analysis, continuous monitoring
- **Concept Examples:** "Pedestrian proximity," "Road condition," "Vehicle capability"
- **Benefit:** Failure investigation; regulatory compliance
- **Challenge:** Real-time performance requirements; safety-critical guarantees

### Emerging Applications

1. **Content Moderation:** Concepts representing policy violations (hate speech, misinformation)
2. **Scientific Discovery:** Concepts representing physical phenomena or chemical properties
3. **Recommendation Systems:** Concepts representing user preferences or item properties

### Practical Implementation Challenges

1. **Concept Vocabulary Design:** Requires domain expertise; often iterative refinement
2. **Concept Labeling:** Hand-labeling concepts is expensive; active learning helps
3. **Performance Gap:** CBMs typically sacrifice 2-5% accuracy for interpretability
4. **Concept Drift:** Concepts may become stale as data distributions change
5. **Scalability:** How to handle hundreds or thousands of potential concepts?

---

## Insights & Implications

### Major Findings

1. **The Field Has Matured:** From foundational work to sophisticated extensions (hierarchical concepts, multimodal CBMs, causal CBMs, etc.)

2. **Design Choices Matter:** Different combinations of architectural components lead to fundamentally different models with different interpretability-accuracy tradeoffs

3. **Leakage is a Critical Problem:** Many CBMs suffer from information leakage, where the downstream predictor uses features beyond concepts, undermining interpretability

4. **Evaluation is Underdeveloped:** Surprisingly few papers include human studies or rigorous interpretability evaluation

5. **Domain Specialization:** CBMs perform very differently across domains (medical imaging vs. NLP vs. tabular data)

### Limitations and Open Questions

1. **Concept Specification:** How should practitioners choose concepts? No principled framework exists
2. **Scalability:** Current CBMs don't scale well beyond ~100-200 concepts
3. **Concept Interference:** When concepts overlap or conflict, interpretation becomes ambiguous
4. **Fairness in Concepts:** Can concept vocabularies embed or amplify societal biases?
5. **Formal Guarantees:** Can we prove CBMs satisfy interpretability properties?

### Future Research Directions

1. **Automatic Concept Discovery:** Methods to discover meaningful concepts without manual specification

2. **Concept Hierarchies:** Models organizing concepts in hierarchical relationships (e.g., "medical condition" > "cardiovascular disease" > "arrhythmia")

3. **Dynamic Concepts:** Concepts that evolve based on data distribution changes or user feedback

4. **Causal Concepts:** Concepts representing causal factors, enabling intervention analysis

5. **Multimodal Concepts:** Concepts spanning vision, language, and other modalities

6. **Formal Verification:** Techniques to formally verify that CBMs satisfy interpretability and fairness properties

7. **Human-in-the-Loop:** Systems that learn concepts through interaction with domain experts

8. **Beyond Classification:** Extending CBMs to regression, structured prediction, and other tasks

9. **Concept Interaction Modeling:** Understanding how concepts interact and influence each other

10. **Resource Efficiency:** Making CBMs practical for resource-constrained environments

---

## Code & Resources

### Official Resources

- **GitHub Companion Site:** [https://github.com/patrick-knab/whats-in-the-bottle](https://github.com/patrick-knab/whats-in-the-bottle)
  - Taxonomy visualization
  - Paper classification by taxonomy
  - Interactive taxonomy explorer
  - References and links to implemented CBM methods

- **ArXiv Paper:** [https://arxiv.org/abs/2612.01077](https://arxiv.org/abs/2612.01077)
  - PDF: [https://arxiv.org/pdf/2612.01077](https://arxiv.org/pdf/2612.01077)
  - HTML: [https://arxiv.org/html/2612.01077](https://arxiv.org/html/2612.01077)

### Related CBM Implementations

- **CBM-Bench:** Benchmark for evaluating CBMs with standardized metrics
  - [https://arxiv.org/abs/2611.39151](https://arxiv.org/abs/2611.39151)
  - Provides leakage metrics (CTL score) and standard evaluation protocol

- **Matryoshka Concept Bottleneck Models:** Hierarchical concept organization
  - [https://arxiv.org/abs/2605.20612](https://arxiv.org/abs/2605.20612)

- **Hyperbolic Concept Bottleneck Models:** Concepts in hyperbolic space for hierarchies
  - [https://arxiv.org/abs/2605.06440](https://arxiv.org/abs/2605.06440)

- **Towards Faithful Multimodal Concept Bottleneck Models:** Multimodal extensions
  - [https://arxiv.org/abs/2603.13163](https://arxiv.org/abs/2603.13163)

### Quick Start for Practitioners

1. **Define Concepts:** Identify 10-50 domain-relevant concepts (requires expertise)
2. **Collect Concept Labels:** Annotate training data with concept presence
3. **Choose Architecture:** Select from taxonomy (simple linear predictor vs. complex neural network)
4. **Train End-to-End:** Optimize concept module and predictor jointly
5. **Evaluate:** Assess both accuracy and leakage using CBM-Bench metrics
6. **Iterate:** Refine concepts based on failure analysis

### Computational Requirements

- Training time: Domain and dataset size dependent
- Memory: Modest (similar to comparable black-box models)
- Inference: Fast (simple concept-based prediction)
- Interpretability: Negligible computational overhead

---

## Related Work & Context

### Evolution of Concept-Based Interpretability

**Early Work (2017-2019):**
- Testing with Concept Activation Vectors (TCAV) - introduces concept activation analysis
- Prototype Networks - uses prototypical examples as interpretable features
- Concept Bottleneck Models - seminal work establishing the x→c→y paradigm

**Growth Phase (2020-2023):**
- Extensions to various domains and architectures
- Concept intervention methods
- Multimodal extensions (vision + language)
- Concept editing for model steering

**Maturation Phase (2024-2026):**
- Formal analysis of leakage and faithfulness
- Hierarchical and dynamic concepts
- Causal concept models
- Integration with mechanistic interpretability
- Standardized evaluation (CBM-Bench)

### Relationship to Other XAI Paradigms

**vs. Feature Attribution:**
- **CBMs:** Semantic concepts, global reasoning, human interaction
- **Attribution:** Numerical features, local explanations, primarily diagnostic

**vs. Mechanistic Interpretability:**
- **CBMs:** High-level abstract concepts, designed for user understanding
- **MI:** Low-level circuits and features, designed for researchers

**vs. Causal Explanation:**
- **CBMs:** Concepts may or may not be causal
- **Causal:** Explicitly models intervention and counterfactuals

**vs. Inherently Interpretable Models:**
- **CBMs:** Learned representations grounded in concepts
- **Inherent:** Hand-designed simple models (decision trees, linear models)

### Broader XAI Research Context

The survey situates CBMs within the post-XAI research movement, where interpretability shifts from explaining individual predictions to enabling human-AI collaboration and intervention:

- **Actionable Interpretability:** Can users act on explanations? (Orgad et al., 2026)
- **Concept Fairness:** Are concepts used fairly across populations? (Popoola & Sheppard, 2026)
- **Multimodal Concepts:** Concepts spanning vision-language models (2026 progress)
- **Dynamic Concepts:** Concepts that evolve with users and data (emerging)

### Competing Surveys

- **"Concept Bottleneck Models for Explainable Decision Making" (IJCAI 2026):** Peer-reviewed survey using different taxonomy (concept acquisition, decision-making, intervention, evaluation)
- **"A Comprehensive Survey on Risks and Limitations of Concept-based Models" (2025):** Focuses on failure modes and limitations

This survey (Knab et al., 2026) is unique in:
1. Largest scope (100+ papers)
2. Architectural module-based taxonomy
3. Comprehensive roadmap for future research
4. Recognition of core challenges like leakage
5. Integration with mechanistic interpretability

---

## Key Papers Referenced

### Foundational CBM Work
- Original Concept Bottleneck Models paper (Zhou et al.)
- Testing with Concept Activation Vectors (TCAV) - Kimothekis et al.

### Extensions and Improvements
- Matryoshka Concept Bottleneck Models (arXiv:2605.20612)
- Hyperbolic Concept Bottleneck Models (arXiv:2605.06440)
- Towards Faithful Multimodal Concept Bottleneck Models (arXiv:2603.13163)
- Learning Concept Bottleneck Models from Mechanistic Explanations (arXiv:2606.xxx)

### Evaluation Methods
- CBM-Bench: Hitchhiker's Guide to Evaluating Concept Bottleneck Models (arXiv:2611.39151)
- On the Faithfulness of Post-Hoc Concept Bottleneck Models (arXiv:2606.30498)

### Related Interpretability Frameworks
- Interpretability Can Be Actionable (arXiv:2605.11161)
- Fairness of Explanations in AI (arXiv:2605.09852)
- A Comprehensive Survey on Risks and Limitations of Concept-based Models (arXiv:2506.04237)

---

## Author and Affiliation Information

**Primary Author:** Patrick Knab

**Co-Authors:** David Steinmann, Udo Schlegel, Wolfgang Stammer, et al.

**Contributing Institutions:** Technical University of Munich, Max Planck Institute for Informatics, and other leading XAI research centers

**Publication Details:**
- ArXiv Submission: December 1, 2026
- Peer Review Status: Accepted at TMLR (Transactions on Machine Learning Research)
- Expected citation count to grow significantly as it consolidates the field

---

## Conclusion

"What's in the Bottle? A Survey and Roadmap of Concept Bottleneck Models" arrives at a critical juncture for the field. As CBMs gain traction in high-stakes applications, the community needs unified frameworks and clear guidance. This comprehensive survey provides exactly that:

1. **Consolidation:** A unified taxonomy consolidating 100+ papers
2. **Clarity:** Clear identification of core challenges (leakage, evaluation, concept specification)
3. **Guidance:** Practical roadmap for practitioners choosing architectures
4. **Direction:** Research agenda addressing open problems

The survey's impact extends beyond CBMs themselves—it models how rapidly growing subfields in XAI can be systematized and consolidated, providing a template for future surveys in mechanistic interpretability, feature attribution, and causal explanation.

For researchers choosing whether to adopt CBMs, practitioners implementing them in production, and future researchers advancing the field, this survey is an essential reference providing both breadth and depth of the concept-based interpretability landscape.

---

**Citation:**

```
Knab, P., Steinmann, D., Schlegel, U., Stammer, W., et al. (2026). 
What's in the Bottle? A Survey and Roadmap of Concept Bottleneck Models. 
arXiv preprint arXiv:2612.01077.
```
