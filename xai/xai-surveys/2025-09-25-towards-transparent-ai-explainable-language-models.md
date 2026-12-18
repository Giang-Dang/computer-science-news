# Towards Transparent AI: A Survey on Explainable Language Models

**ArXiv ID:** [2509.21631](https://arxiv.org/abs/2509.21631)

**Authors:** Avash Palikhe, Zichong Wang, Zhipeng Yin, Rui Guo, Qiang Duan, Jie Yang, Wenbin Zhang

**Submission Date:** September 25, 2025

**Subject Area:** Computation and Language (cs.CL)

## Executive Summary

This survey provides the first comprehensive, architecture-aware taxonomy of explainable AI (XAI) methods specifically designed for large language models (LLMs). By organizing XAI techniques according to transformer architectures—encoder-only, decoder-only, and encoder-decoder—the paper reveals how interpretability methods are adapted across different model types and identifies critical gaps in evaluation methodologies. The work addresses a fundamental tension in XAI: the conflict between plausibility (intuitive, human-aligned explanations) and faithfulness (explanations that reflect actual model behavior), which is particularly acute in high-stakes applications like healthcare, finance, and law.

## Problem Statement

As large language models have become increasingly prevalent in critical decision-making domains, the opacity of their internal reasoning presents a significant challenge. While traditional explainability approaches exist, they were often designed for different types of models and do not account for the specific architectural differences in modern transformer-based LLMs. Key challenges include:

1. **Architectural Diversity:** Different transformer architectures (encoders, decoders, encoder-decoder pairs) handle information flow and attention differently, yet existing XAI methods are often applied without architectural awareness.

2. **Evaluation Ambiguity:** The field lacks standardized evaluation frameworks distinguishing between:
   - **Plausibility:** Whether explanations align with human intuition and appear reasonable
   - **Faithfulness:** Whether explanations reflect the model's actual decision-making process
   
   These two criteria are often conflated, leading to misleading but convincing explanations in high-stakes domains.

3. **Scale and Complexity:** Standard XAI methods designed for smaller models don't directly transfer to billion-parameter LLMs, requiring new computational and methodological approaches.

4. **Attention Paradox:** While attention weights are frequently used as explanations, evidence suggests they are not reliably interpretable representations of the model's reasoning process.

## Core Concepts & Theory

### Fundamental XAI Concepts for Language Models

**Feature Attribution Methods** seek to identify which input tokens or hidden representations are most influential in generating a particular output. For language models, this includes methods like:
- Gradient-based attribution (e.g., gradient × input)
- Perturbation-based attribution (LIME, SHAP variants adapted for LLMs like TransSHAP)
- Layer-wise relevance propagation (LRP) adapted for transformer attention

**Probing and Diagnostic Classifiers** train auxiliary models on hidden layer activations to determine what information is encoded at each layer. Edge probing is a technique that removes or corrupts specific types of information to test hypothesis about representation structure.

**Attention-Based Methods** treat attention weights as proxies for model reasoning. However, the survey emphasizes that attention patterns correlate with output relevance but do not reliably indicate the actual decision pathway, as multiple attention configurations can yield identical outputs.

**Chain-of-Thought (CoT) and Prompting-Based Methods** use the model itself to generate intermediate reasoning steps. These are particularly important for decoder-only models where prompting is a primary mechanism for inducing interpretable behavior.

**In-Context Learning Analysis** studies how language models adapt to new tasks from examples provided in the prompt context, crucial for understanding few-shot behavior and generalization.

**Mechanistic Interpretability Techniques** (e.g., ROME for rank-one model editing, ACDC for circuit discovery) aim to understand and isolate specific causal components within the model that implement particular behaviors. These methods treat the model as a computational graph and trace information flow through layers.

### Architecture-Specific Adaptations

The survey organizes XAI methods by how they adapt to different transformer architectures:

**Encoder-Only Models (e.g., BERT):**
- Methods: BertViz, edge probing, attention visualization
- Focus: Understanding contextual embeddings and token representations
- Key challenge: Bidirectional context means tokens see both past and future, complicating causal attribution

**Decoder-Only Models (e.g., GPT-2, GPT-3):**
- Methods: Chain-of-thought prompting, ROME, ACDC, in-context learning analysis
- Focus: Understanding auto-regressive generation and next-token prediction
- Strength: Prompting provides a direct interface for inducing explanations

**Encoder-Decoder Models (e.g., T5, BART):**
- Methods: Feature attribution, self-attention and cross-attention analysis, combined encoder-decoder probing
- Focus: Understanding both source representation and target generation
- Challenge: Bridging interpretability across two distinct components

## Main Ideas & Key Contributions

### Primary Innovation: Architecture-Aware XAI Taxonomy

The core contribution is the **first architecture-aware framework** for organizing XAI methods for language models. Rather than treating explanations generically, the survey reveals that:
- Encoder-only models benefit from representation-level analysis
- Decoder-only models leverage generation-time prompting and circuit discovery
- Encoder-decoder models require joint understanding of both components

This taxonomic lens reveals which methods are suitable for which architectures and identifies gaps where methods have not been adapted.

### Plausibility vs. Faithfulness Framework

The survey rigorously distinguishes two complementary evaluation criteria:

**Plausibility Evaluation** (Do explanations look reasonable to humans?)
- Metrics: ERASER-style rationale agreement (IoU, F1, AUPRC)
- Comparison with human annotations
- User studies on perceived interpretability
- Limitation: Humans may find misleading explanations plausible

**Faithfulness Evaluation** (Do explanations reflect actual model behavior?)
- Metrics: Comprehensiveness (can we predict output from explanation alone?)
- Sufficiency (does removing explained features degrade performance?)
- Model editing experiments (do edits guided by explanations generalize?)
- Limitation: Faithfulness metrics often test self-consistency, not groundtruth behavior

The critical insight is that **plausible explanations may not be faithful, and faithful explanations may not be plausible**. This tension is especially dangerous in high-stakes domains where stakeholders might trust convincing but inaccurate explanations.

### Comprehensive Method Categorization

The survey catalogs methods across multiple dimensions:
- **Type:** Feature attribution, attention, probing, prompting, mechanistic
- **Architecture:** Encoder-only, decoder-only, encoder-decoder
- **Model access:** White-box, black-box, or gradient-only
- **Scope:** Token-level, layer-level, or whole-model
- **Integration stage:** Pre-training, fine-tuning, inference

This multi-dimensional organization enables practitioners to identify suitable methods for their specific use case.

### Identification of Open Research Gaps

The survey identifies several critical areas lacking mature solutions:
1. Mechanistic interpretability for decoder-only models remains nascent
2. Cross-lingual and cross-domain generalization of explanations is unexplored
3. Scalable faithfulness evaluation for billion-parameter models is lacking
4. Integration of human-in-the-loop evaluation frameworks is underdeveloped
5. Tradeoffs between explanation fidelity and computational cost are not well-studied

## Methodology & Implementation

### Scope and Coverage

The survey systematically reviews:
- **Feature Attribution Methods:** Gradient-based, perturbation-based, layer-wise relevance propagation
- **Attention-Based Methods:** Attention visualization (BertViz), attention-as-explanation critiques
- **Probing Techniques:** Edge probing, structural probes, diagnostic classifiers
- **Prompting Strategies:** Chain-of-thought, natural language explanations, self-explanation prompts
- **In-Context Learning Analysis:** Few-shot adaptation, task representation learning
- **Mechanistic Interpretability:** Circuit discovery (ACDC), model editing (ROME), causal intervention
- **Self-Explaining Methods:** Models trained to output inherent explanations alongside predictions

### Experimental Models and Datasets

The papers reviewed in this survey cover:
- **Encoder-only:** BERT, RoBERTa, DistilBERT
- **Decoder-only:** GPT-2, GPT-3, Llama, Mistral
- **Encoder-Decoder:** T5, BART, mBART
- **Tasks:** Classification, sequence labeling, question answering, machine translation, text generation
- **Domains:** General language understanding (GLUE, SuperGLUE), domain-specific (biomedical, legal, clinical)

[Exact figures unavailable — see full paper at arxiv.org/abs/2509.21631]

### Evaluation Framework

The survey proposes organizing evaluation along two axes:

**Plausibility Metrics:**
- **Rationale Agreement (ERASER):** IoU, F1, AUPRC between model and human annotations
- **User Studies:** Perceived understandability, trust, usefulness
- **Alignment with Priors:** Correlation with known linguistic patterns

**Faithfulness Metrics:**
- **Comprehensiveness:** How well can outputs be predicted from explained features alone?
- **Sufficiency:** How much does removing explained features degrade performance?
- **Preservation:** Do models trained with explanations as regularization preserve behavior on out-of-distribution data?
- **Causal Intervation:** Do model edits guided by explanations transfer to related tasks?

### Key Limitations Discussed

1. **Attention as Explanation Unreliability:** Different attention patterns can produce identical outputs; attention weights do not necessarily indicate decision relevance.

2. **Plausibility-Faithfulness Gap:** Compelling explanations may not reflect true decision processes, particularly problematic in regulated domains.

3. **Scalability Challenges:** Many XAI methods scale poorly to billion-parameter models, requiring approximations that limit interpretability.

4. **Evaluation Conflicts:** Plausibility and faithfulness metrics often disagree; no universal framework reconciles them.

5. **Domain Specificity:** Explanations effective in one domain (e.g., sentiment analysis) may not transfer to another (e.g., scientific reasoning).

## Practical Applications & Real-World Use Cases

### Healthcare and Clinical Decision Support

**Use Case:** Diagnostic text classification, clinical note analysis, medical question answering

**Application of XAI Methods:**
- **Chain-of-Thought Prompting:** Encourage models to articulate reasoning step-by-step, improving clinician trust
- **Feature Attribution:** Identify which clinical terms and historical factors influence diagnostic predictions
- **Mechanistic Interpretability:** Discover specialized circuits for disease recognition patterns

**Critical Need:** False certainty in medical recommendations poses severe risks. Clinicians require both plausible and faithful explanations to make informed decisions. Plausible but misleading explanations in medical AI can lead to patient harm.

**Regulatory Context:** FDA guidance on AI/ML-based Software as a Medical Device (SaMD) increasingly requires explainability; explanations must be validated and sufficiently faithful.

### Finance and Risk Assessment

**Use Case:** Credit scoring, fraud detection, investment recommendation systems

**Application of XAI Methods:**
- **Probing and Feature Attribution:** Understand which financial indicators drive lending decisions
- **Counterfactual Explanations:** Show customers how changing income or credit history would affect decisions
- **Attention Analysis:** Track which historical events influence current risk assessments

**Critical Need:** Regulatory bodies (SEC, CFPB, ECB) require explanations for algorithmic decisions affecting individuals. Explanations must enable customers to understand and challenge decisions.

**Regulatory Context:** GDPR right to explanation, Algorithmic Accountability Act proposals, SEC AI Risk Management Framework all mandate interpretable decision processes.

### Legal and Compliance

**Use Case:** Contract analysis, legal precedent retrieval, compliance monitoring

**Application of XAI Methods:**
- **In-Context Learning Analysis:** Understand how models apply learned legal principles to new cases
- **Self-Explaining Models:** Generate explicit legal reasoning alongside predictions
- **Mechanistic Interpretability:** Discover how models encode legal principles and precedent interactions

**Critical Need:** Lawyers need to verify that legal AI systems apply statutes and precedents correctly. Hallucinations or reasoning errors in legal contexts can have profound consequences.

**Regulatory Context:** Bar association guidelines, attorney responsibility rules, and judicial oversight require explainability; courts increasingly demand that expert witnesses explain AI-assisted analysis.

### Autonomous Systems and Safety-Critical Applications

**Use Case:** Autonomous vehicle decision-making, robotics task planning, air traffic management

**Application of XAI Methods:**
- **Causal Circuit Discovery:** Identify decision-critical safety checks within the model
- **Adversarial Robustness Analysis:** Verify explanations remain stable under distribution shift
- **Mechanistic Interpretability:** Understand failure modes before deployment

**Critical Need:** Safety validation requires understanding not just what the model predicts, but why—especially in edge cases. Explanations must reveal failure modes and blind spots.

**Regulatory Context:** ISO/IEC standards for autonomous systems, FAA oversight of autonomous aviation, and NHTSA guidelines increasingly require interpretable AI in safety-critical systems.

### Implementation Challenges

1. **Computational Cost:** Some XAI methods (e.g., mechanistic interpretability, perturbation-based attribution) are expensive for billion-parameter models.

2. **Explanation Quality Tradeoff:** More interpretable models may sacrifice performance; practitioners must navigate this tradeoff explicitly.

3. **Stakeholder Alignment:** Clinicians, regulators, and customers often have different interpretability needs; explanations must be customizable.

4. **Verification Difficulty:** Validating explanation correctness for proprietary or fine-tuned models is challenging without full model access.

## Insights & Implications

### Advancing Trustworthy AI

The survey highlights that transparency alone is insufficient; **explainability must be rigorously validated**. Plausible but misleading explanations can paradoxically erode trust when discovered inaccurate, more damaging than opaque systems. The field must move toward:
- **Certified explanations** that come with formal guarantees on faithfulness
- **Layered transparency** providing plausible explanations for humans and faithful explanations for auditors
- **User-centric design** where explanation format aligns with stakeholder needs

### Impact on State-of-the-Art XAI

This survey establishes **architecture-aware XAI as the new standard**. Rather than viewing LLMs as monolithic black boxes, the field should understand that:
1. Encoder-only models enable layer-wise representation analysis
2. Decoder-only models enable generation-time reasoning capture
3. Encoder-decoder models require bridging two interpretable components

Researchers developing new XAI methods should explicitly consider architectural implications and validate across multiple model types.

### Limitations and Open Questions

1. **Mechanistic Interpretability Scalability:** Circuit discovery becomes intractable for trillion-parameter models; research on scalable mechanistic interpretability is urgently needed.

2. **Multimodal and Cross-Modal Explanation:** As LLMs incorporate vision, audio, and other modalities, XAI methods must adapt; unified explanation frameworks are lacking.

3. **Explanation Drift:** As models are continually retrained or fine-tuned, do explanations remain valid? Understanding explanation stability under model updates is an open problem.

4. **Adversarial Explanations:** Can adversaries craft inputs that produce plausible but misleading explanations? Robustness of XAI methods themselves is underexplored.

5. **Value Alignment Verification:** How can we verify that explanations honestly reflect model reasoning rather than post-hoc rationalizations matching stakeholder expectations?

### Future Research Directions

The survey identifies several promising directions:

1. **Unified Explanation Frameworks:** Develop methods that satisfy both plausibility and faithfulness simultaneously, potentially through learned importance-aware feature extraction.

2. **Interactive and Contrastive Explanations:** Move beyond single-answer explanations toward dialogue-based, contrastive formats where users can ask "why not this alternative?"

3. **Explanation-Guided Model Improvement:** Use explanations not just for understanding but actively to improve model robustness, fairness, and generalization.

4. **Cross-Model Consistency:** Understand when and why different models provide contradictory explanations for similar inputs; use disagreement as a flag for unreliable predictions.

5. **Domain-Aware Explanation Standards:** Develop field-specific guidance (medical, legal, financial) on acceptable explanation characteristics and validation procedures.

## Code & Resources

### Official Implementation and Paper Links

- **ArXiv PDF:** [https://arxiv.org/pdf/2509.21631](https://arxiv.org/pdf/2509.21631)
- **ArXiv HTML Version:** [https://arxiv.org/html/2509.21631](https://arxiv.org/html/2509.21631)
- **ArXiv Abstract:** [https://arxiv.org/abs/2509.21631](https://arxiv.org/abs/2509.21631)

### Key Tools and Libraries Referenced

The survey references implementations of methods across multiple frameworks:

- **BertViz** (attention visualization for BERT and transformer models): https://github.com/jessevig/bertviz
- **TransSHAP** (Shapley-based feature attribution for transformers): Implementations available in various XAI libraries
- **Captum** (PyTorch model interpretability library): https://captum.ai/ — provides gradient-based attribution, neuron importance, and layer-wise analysis
- **InterpretText** (Microsoft toolkit for text model interpretability): https://github.com/interpretml/interpret-text
- **LIME** (Local Interpretable Model-agnostic Explanations): https://github.com/marcotcr/lime — with LLM-specific adaptations
- **SHAP** (SHapley Additive exPlanations): https://github.com/slundberg/shap — foundation for many LLM-specific methods

### Mechanistic Interpretability Tools

- **ACDC and circuit discovery methods:** Implementations published by Anthropic and other research labs
- **ROME (Rank-One Model Editing):** Research implementations available from authors

### Computational Requirements

[Exact figures unavailable — see full paper for specific requirements]

The survey notes that:
- Feature attribution methods for billion-parameter models often require approximations (gradient checkpointing, parameter-efficient attribution)
- Mechanistic interpretability (circuit discovery) is computationally expensive and currently limited to smaller models (7B-70B parameters)
- Probing requires training auxiliary classifiers on model activations, with computational cost scaling with number of layers

### Quick Start Guidance

For practitioners starting with LLM interpretability:

1. **Start with Attention Visualization** (BertViz): Provides immediate visual intuition but remember attention ≠ explanation
2. **Layer-wise Probing:** Use diagnostic classifiers to understand what information each layer encodes
3. **Chain-of-Thought Prompting:** Use the model itself to generate intermediate reasoning for initial interpretability
4. **Feature Attribution:** Employ gradient-based methods for scalable token importance estimates
5. **Validation:** Use plausibility metrics (human evaluation, rationale agreement) and faithfulness metrics (sufficiency, comprehensiveness)

## Related Work & Context

### Relationship to Other XAI Research Domains

**Connection to Feature Attribution Literature:**
This survey builds on decades of feature attribution research (gradient methods, perturbation-based approaches) and shows how these principles adapt to transformer-specific structures. The fundamental insight that gradient information and attention patterns can diverge is particularly important for LLMs.

**Connection to Model Introspection:**
Prior work on network dissection, neuron importance scoring, and layer-wise analysis (from computer vision and older NLP models) forms the foundation for probing-based XAI methods. The survey updates this work for the scale and complexity of modern LLMs.

**Connection to Mechanistic Interpretability:**
The emerging mechanistic interpretability community (pioneered by Anthropic, Redwood Research, and others) seeks to understand individual neurons and attention heads as building blocks of model behavior. This survey situates mechanistic interpretability as one crucial XAI approach among many, with particular strength for decoder-only models.

**Connection to Fairness and Robustness:**
Interpretability and fairness are intertwined—explanations can reveal and help mitigate bias. Similarly, mechanistic interpretability can identify decision pathways vulnerable to adversarial perturbations.

### Related Recent Surveys

The paper cites and builds upon earlier XAI surveys:
- **Surveys of black-box XAI methods** (pre-LLM era): Foundation for LIME, SHAP, and perturbation-based approaches
- **Surveys on NLP interpretability** (pre-transformer era): Early work on attention, saliency maps, and probing
- **Earlier LLM-specific surveys:** Some concurrent or slightly earlier work on LLM interpretability, which this survey comprehensively updates and organizes

### Positioning Within XAI Communities

**LIME and SHAP Communities:**
The survey emphasizes that while LIME and SHAP are general-purpose methods, their LLM-specific variants (TransSHAP) show that architectural awareness improves interpretability.

**Mechanistic Interpretability Community:**
The survey positions mechanistic interpretability as a powerful but computationally expensive approach, most practical for decoder-only models, complementary to other XAI methods.

**Concept-Based XAI:**
Some recent work frames interpretability in terms of high-level concepts rather than individual features (e.g., identifying "medical severity" concepts in clinical text). The survey notes this as an emerging direction with limited LLM-specific work.

**Human-Centered XAI:**
The survey emphasizes that plausibility evaluation requires human input; purely technical metrics are insufficient. This aligns with growing emphasis on user-centric explanation design.

### Where This Research Leads

1. **Unified Architectures:** Future surveys may organize XAI not just by transformer type but by training paradigm (causal language modeling, masked language modeling, instruction-following, in-context learning), leading to even more targeted methods.

2. **Multimodal Integration:** As vision-language and other multimodal models proliferate, XAI methods must handle cross-modal explanation challenges.

3. **Explanation Governance:** Future work will likely develop standards, benchmarks, and certification procedures for explanations, similar to how ML benchmarks emerged for model performance.

4. **Active Explanation Learning:** Reverse the typical flow—use human feedback on explanations to improve model behavior, not just for auditing.

5. **Foundational Interpretability Theory:** The field may converge on theoretical frameworks that unify plausibility and faithfulness under common principles, moving beyond today's ad-hoc metrics.

## References & Citation

Palikhe, A., Wang, Z., Yin, Z., Guo, R., Duan, Q., Yang, J., & Zhang, W. (2025). Towards Transparent AI: A Survey on Explainable Language Models. *arXiv preprint arXiv:2509.21631*.

---

**Last Updated:** December 2026

**Summary prepared for the Computer Science News project by Claude**
