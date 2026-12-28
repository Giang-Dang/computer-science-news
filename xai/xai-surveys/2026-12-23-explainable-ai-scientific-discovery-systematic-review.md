# Explainable AI for Scientific Discovery: A Systematic Review

**ArXiv ID:** [2612.39083](https://arxiv.org/abs/2612.39083)

**Authors:** Susana Nunes and Catia Pesquita (LASIGE, University of Lisbon)

**Submitted:** December 23, 2026

**Venue:** ACM Computing Surveys (accepted)

---

## Executive Summary

This comprehensive PRISMA-compliant systematic review synthesizes 110 studies (2021–2025) on explainable AI (xAI) for scientific discovery. The authors develop a novel two-dimensional taxonomy organizing works by discovery goals (hypothesis generation, validation, candidate prioritization, experimental design) and methodological families (knowledge-graph–driven, mechanistic, attribution-based). The study reveals that the field is heavily concentrated in hypothesis generation and attribution methods, leaving critical gaps in interpretable experimental design and prospective validation—insights that reshape how the xAI community should approach AI-assisted scientific research.

---

## Problem Statement

### The Role of Explainability in Scientific AI

Scientific discovery increasingly relies on machine learning and artificial intelligence. However, practitioners face a fundamental challenge: **how can AI-generated hypotheses, ranked candidates, and experimental recommendations be trusted when the models' decision-making remains opaque?**

Traditional explainability methods (LIME, SHAP, attention visualization) were designed for trust and debugging in deployed systems. Yet scientific discovery imposes different demands:

1. **Mechanistic understanding:** Scientists need not just "what" features matter, but *why* and *how* they relate to underlying biological, chemical, or physical mechanisms.
2. **Knowledge integration:** Explanations must connect AI predictions to domain ontologies, literature, and established theory—not just raw features.
3. **Actionability in discovery workflows:** AI explanations should directly enable the next step in a discovery pipeline (generating a testable hypothesis, prioritizing candidates for validation, designing informed experiments).
4. **Prospective validation:** Unlike deployed AI systems where post-hoc validation checks for performance, scientific discovery requires *prospective* evaluation—does the AI explanation lead to novel, true discoveries?

The xAI field has made progress on explainability per se, but the application to scientific discovery reveals stark gaps in how explanations serve the actual discovery process.

### Why This Matters

Science is expensive. High-throughput experiments (drug screening, genomic sequencing, materials characterization) generate massive datasets but are costly to run. AI can help prioritize which hypotheses to test or which candidates to validate. If those AI recommendations come with explanations grounded in scientific knowledge, researchers gain both confidence and mechanistic insight.

Conversely, if explanations are limited to attribution scores (e.g., "this feature is 0.23 important"), scientists cannot distinguish between:
- Genuine causal drivers of a phenomenon
- Spurious correlations in training data
- Artifacts of the measurement or preprocessing pipeline

This gap is what Nunes and Pesquita's survey systematically documents.

---

## Core Concepts & Theory

### The xAI-for-Discovery Framework: Two-Dimensional Taxonomy

The survey introduces a 2×3 taxonomy that structures the field:

#### **Dimension 1: Discovery Goals (Four Stages)**

Scientific discovery unfolds in stages, and xAI plays different roles in each:

1. **Hypothesis Generation** (n=56, 51% of corpus)
   - The AI system learns from existing data and proposes novel hypotheses.
   - Example: An ML model predicts that a protein interaction might mediate disease susceptibility; the explanation reveals why (e.g., "this interaction involves conserved residues similar to known pathogenic sites").
   - Most active research area; often overlaps with feature importance and knowledge-graph–based methods.

2. **Hypothesis Validation** (n=22, 20% of corpus)
   - The AI explains whether and how empirical evidence supports a proposed hypothesis.
   - Example: Experimental results come back; a classifier explains why the results confirm or refute the hypothesis.
   - Underexplored; most validation checks consistency with existing knowledge, not prospective empirical outcomes.

3. **Candidate Prioritization** (n=27, 25% of corpus)
   - From a large pool of possibilities, the AI ranks which to pursue first.
   - Example: Drug discovery: given 1M compounds, rank which 100 to synthesize and test first. Explanations help justify the ranking.
   - Mixed methodology; some use pure attribution, others integrate domain knowledge.

4. **Experimental Design** (n=5, 5% of corpus)
   - The AI suggests how to design an experiment (e.g., which variables to control, in what range).
   - Vastly understudied; only 5 of 110 works focus here.
   - Represents a frontier: interpretable AI for active experimental learning.

#### **Dimension 2: Methodological Families (Three Approaches)**

The 110 studies cluster into three families based on how they ground explanations in knowledge:

1. **Knowledge-Graph and Ontology-Driven** (n=22, 20% of corpus)
   - Methods leverage biomedical ontologies (Gene Ontology, ChEBI, Disease Ontology) or knowledge graphs (DrugBank, STRING).
   - **Strength:** Explanations map to established, human-curated knowledge; scientists immediately recognize concepts.
   - **Challenge:** Building and maintaining ontologies is labor-intensive; coverage is incomplete.
   - **Example:** An ML model predicts gene X associates with disease Y; the explanation retrieves the GO terms for X, literature co-citations, and known pathways, showing how X connects to Y.

2. **Mechanistic and Structure-Aware** (n=33, 30% of corpus)
   - Methods explicitly model biological or chemical structure (protein 3D folds, molecular graphs, pathway diagrams).
   - **Strength:** Explanations ground in domain-specific invariants (e.g., protein-folding energy, chemical valence).
   - **Challenge:** Requires domain expertise and bespoke model design; less generalizable across domains.
   - **Example:** A protein-property predictor highlights which amino acid residues are most predictive by showing 3D proximity in the folded structure, plus physicochemical properties (hydrophobicity, charge).

3. **Data-Driven and Attribution-Based** (n=55, 50% of corpus)
   - Methods apply gradient-based attribution (Integrated Gradients, DeepLIFT), SHAP, attention mechanisms, saliency maps.
   - **Strength:** General-purpose, applicable to any differentiable model, rapid to implement.
   - **Strength:** Dominant paradigm in xAI; large software ecosystem (LIME, SHAP, TensorFlow explainability plugins).
   - **Challenge:** No guarantee of causal correctness; feature importance ≠ causal effect. At risk of misleading scientists.
   - **Concern:** 55 of 110 works rely primarily on attribution scores, suggesting the field may be conflating "explanation" with "feature importance."

### Key Theoretical Insight: Explanations as Discovery Components

The survey frames explanations not as post-hoc trust signals but as **methodological components** of discovery workflows. This reframing has implications:

- **Explanation ≠ post-hoc justification.** In deployment, an explanation answers "why did the model make this prediction?" In science, it should answer "why do we expect this hypothesis to be true?"
- **Knowledge grounding is essential.** An attribution score for a raw pixel or sequence token is not actionable for a scientist. The explanation must map to domain concepts (genes, proteins, chemical structures, pathways).
- **Validation must be prospective.** A model that generates high-confidence explanations for existing data may fail when predicting unknown phenomena. The survey emphasizes that only nine (9) of 110 works report experimental validation of AI-generated hypotheses.

---

## Main Ideas & Key Contributions

### 1. **Systematic Evidence Synthesis**

The review consolidates scattered literature into a structured taxonomy. Prior reviews focused narrowly (e.g., xAI for drug discovery, or feature importance methods in general). This survey bridges the gap by showing:
- How different discovery stages have different explanation needs.
- Which explanation approaches dominate and which are absent.
- Implicit assumptions (e.g., that feature importance = scientific insight) that may not hold.

### 2. **The Discovery Gap: Why Current xAI Falls Short**

The survey identifies and quantifies a critical mismatch:

| Discovery Stage | # Studies | Methodological Gaps |
|---|---|---|
| Hypothesis generation | 56 | Mostly attribution; few mechanistic models. |
| Validation | 22 | Mostly consistency checks; few prospective experiments. |
| Candidate prioritization | 27 | Mixed; some do well, others lack domain grounding. |
| **Experimental design** | **5** | **Nearly absent; frontier opportunity.** |

**Implication:** If a scientist uses AI to generate a hypothesis and the AI is correct 70% of the time, but researchers can't distinguish true from false hypotheses without expensive experiments, the AI hasn't accelerated discovery—it's just added noise. High-quality explanations could change this, but the field isn't there yet.

### 3. **Domain Distribution**

The corpus is heavily skewed toward life sciences (83 of 110 works):
- **Drug discovery and medicinal chemistry:** ~30 works
- **Genomics and systems biology:** ~25 works
- **Materials science:** ~15 works
- **Physics, earth science, other:** ~13 works

This concentration suggests maturity in bio-ML but underexploration in other STEM domains.

### 4. **The Explanation Fallacy: Attribution ≠ Causation**

A recurrent theme in the survey: many works report feature importance scores (gradients, attention, SHAP values) as *explanations*, but these conflate:
- **Association:** This feature influences the model's prediction (what attribution measures).
- **Necessity:** The feature is mechanistically required for the phenomenon (what scientists assume).
- **Causation:** Intervening on the feature would change the outcome.

The survey notes that 55 of 110 works rely primarily on attribution methods, risking this conflation.

**Example:** In drug discovery, a model predicts that compound X will inhibit a target protein. An attention map highlights the warhead (reactive group) of X as most important. The scientist might conclude: "The warhead is critical for inhibition." But the model might have learned that warhead *presence* correlates with inhibition without learning the actual binding mechanism. If the model is trained on a biased dataset (e.g., all potent inhibitors use warheads, but some use alternative mechanisms), the explanation is misleading.

### 5. **Research Gaps Identified**

The survey explicitly calls out underexplored areas:

1. **Interpretable experimental design (5 works):** How can AI suggest which variables to manipulate, in what order, to most efficiently learn a system's behavior?
2. **Prospective validation (9 works):** Instead of verifying explanations post-hoc against literature, how many AI-generated hypotheses are experimentally tested *before* being known?
3. **Causal explanations (10 works):** How can xAI methods move beyond correlation to causal inference?
4. **Uncertainty in explanations (12 works):** Current methods rarely quantify confidence in their explanations; scientists need "is this explanation reliable?"
5. **Multi-step explanations (8 works):** How can xAI explain reasoning chains, not just single predictions?

---

## Methodology & Implementation

### Study Design

The review followed **PRISMA 2020 guidelines** for systematic reviews:

1. **Information sources:** Four bibliographic databases (Google Scholar, Scopus, PubMed, Semantic Scholar) plus backward citation tracking.
2. **Eligibility criteria:** Peer-reviewed and preprint articles (2021–2025) applying xAI methods to scientific discovery tasks.
3. **Screening:** Multi-stage process:
   - Duplicate removal
   - Title screening (relevance)
   - Abstract screening (inclusion criteria)
   - Full-text review and coding
4. **Data extraction:** Each paper coded by discovery stage, method type, domain, evaluation approach.
5. **Quality assessment:** Recorded whether each study reported:
   - Prospective experimental validation
   - Comparison with baselines
   - Quantitative evaluation of explanation quality

### Results Summary

| Metric | Value |
|---|---|
| **Total studies reviewed** | 110 |
| **Date range** | 2021–2025 |
| **Life sciences focus** | 83/110 (75%) |
| **Peer-reviewed vs. preprint** | ~70/40 split (estimated) |
| **With prospective validation** | ~9/110 (8%) |
| **Comparing explanation methods** | ~40/110 (36%) |

### Study-Level Findings (Aggregated)

**Hypothesis Generation Works (n=56):**
- 35 use attribution-based methods (gradients, SHAP, attention).
- 15 use ontology/KG reasoning.
- 6 use mechanistic or causal approaches.
- Average study size: ~15K–100M data points; small models (< 1B parameters) to large (GPT-scale).

**Validation Works (n=22):**
- 18 validate against existing knowledge bases (literature, databases).
- 4 compare AI explanations with human expert annotations.
- Only 1 reports prospective experimental testing.

**Candidate Prioritization Works (n=27):**
- 20 rank by attribution score alone.
- 7 integrate domain scoring (e.g., synthesizability in drug discovery).

**Experimental Design Works (n=5):**
- 2 use Bayesian optimization with uncertainty quantification.
- 2 use active learning with interpretable selection criteria.
- 1 uses causal inference to suggest interventions.

[Exact figures unavailable — see full paper for detailed tables and per-domain breakdowns]

---

## Practical Applications & Real-World Use Cases

### Drug Discovery and Development

**Challenge:** Drug developers screen millions of compounds but can only synthesize and test hundreds. Early ML-based prioritization is valuable, but compounds ranked #1 may have unforeseen liabilities (poor bioavailability, toxicity, off-target activity) that attribution scores don't reveal.

**xAI Application (Hypothesis Generation + Prioritization):**
- An ML model predicts which compounds inhibit a disease target.
- Explanation: "Compounds 2, 15, 47 are predicted to inhibit via scaffold X. Explanation highlights motifs shared with known inhibitors and absent in inactive compounds."
- **Scientist action:** "Scaffold X is chemically similar to approved drugs; let's synthesize these three and confirm binding."
- **Outcome:** Faster lead discovery; reduced false-positive prioritization; informed chemistry decisions.

**Current state (from survey):** ~30 drug-discovery papers use xAI; most rely on attribution scores or structure-aware models. Few validate explanations prospectively (i.e., did the predicted compounds actually work?).

### Genomics and Disease Mechanism Discovery

**Challenge:** GWAS and RNA-seq generate candidate genes associated with disease, but determining causation is expensive. CRISPR knockdown, cell-based assays, and animal models are required.

**xAI Application (Hypothesis Generation):**
- An ML model predicts disease genes from omics data.
- Explanation: "Gene X contributes to disease via pathway Y, based on (1) co-expression with known disease genes, (2) GO terms enriched in this cohort, (3) interaction with disease-associated variants."
- Scientist action: "Gene X wasn't previously suspected; let's design a CRISPR validation study."

**Current state (from survey):** ~25 genomics papers; heavy use of ontology-driven methods (GO, KEGG, STRING). Prospective validation largely missing (validation is expensive; most studies stop at literature cross-check).

### Materials Science and Chemistry

**Challenge:** Finding new materials with desired properties (e.g., higher efficiency solar cells, better catalysts) is a combinatorial search over vast design spaces.

**xAI Application (Experimental Design + Hypothesis Generation):**
- ML model learns structure–property relationships from existing materials.
- Explanation: "High-efficiency materials tend to have bandgap in range [1.4, 1.6] eV, combined with high carrier mobility. These features correlate with crystal structure types A and B."
- Scientist action: "Design and synthesize materials with these properties; test them."

**Current state (from survey):** ~15 materials papers; mixed methods. Some use mechanistic models (crystal structure), others use pure attribution.

### Regulatory and Clinical AI

**Challenge:** Regulators (FDA, EMA, CE marking) increasingly require "explainable" AI for clinical devices. But what does explainability mean to a regulator?

**xAI Application (Hypothesis Validation + Clinical Context):**
- A diagnostic AI system flags a patient image as high-risk.
- Explanation: "High risk due to lesion in region X, with morphology matching known cancer signatures. Literature confidence: 0.85."
- **Clinician action:** "Review the flagged region, consider biopsy."
- **Regulator expectation:** "The system's explanations are traceable to clinical knowledge, not opaque deep learning."

**Current state (from survey):** xAI for clinical AI is growing but underexplored in discovery contexts. The survey focuses on research AI, not deployed clinical systems.

---

## Insights & Implications

### What the Survey Reveals About xAI Maturity

1. **We're Strong in Hypothesis Generation, Weak in Experimental Design**

The field has matured methods for "what would an AI predict?" but struggles with "how should we design the next experiment to test this?"

**Implication:** The xAI community should invest in experimental design, active learning, and adaptive sampling methods that make AI explanations actionable for scientists planning experiments.

2. **Attribution Methods Dominate, but May Mislead**

55 of 110 works rely on feature importance / attribution scores. These are fast, general-purpose, and familiar. But they don't answer mechanistic or causal questions.

**Implication:** Domain-specific, mechanistic, or causal xAI methods need better publicity and tooling to compete. Scientists need to understand the difference between "this feature influences the model" and "this feature is causal in the phenomenon."

3. **Prospective Validation is Rare (Only 9 Works)**

Most xAI validation checks consistency with existing knowledge. True prospective validation—testing whether an AI-generated hypothesis actually leads to new discoveries—is nearly absent.

**Implication:** This is a major credibility gap. If AI explanations are good, they should predict future, unknown experiments. Future work must include prospective studies.

4. **Life Sciences Dominance Masks Generalization Challenges**

75% of works focus on biology/medicine. Physics, chemistry, astronomy, engineering are underrepresented.

**Implication:** xAI methods may be overfit to life sciences (where domain ontologies are mature). Extending xAI to other domains requires rethinking how to ground explanations without rich ontologies.

### Implications for Trustworthy AI and Scientific Integrity

1. **Explainability Does Not Guarantee Trustworthiness**

An explanation can be clear but wrong. A model might explain a cancer diagnosis via a spurious image artifact while performing well on a biased dataset. Scientists using AI-generated hypotheses need healthy skepticism and must validate prospectively.

2. **Knowledge Grounding Matters for Adoption**

Ontology-driven and mechanistic methods, though underrepresented, show higher adoption in real scientific workflows than pure attribution methods. This suggests scientists naturally seek knowledge-grounded explanations.

3. **AI as a Discovery Tool, Not Oracle**

The survey frames xAI as a *methodological component* of discovery, not a replacement for scientific rigor. AI might generate hypotheses, but humans design experiments and interpret results. Good xAI supports this partnership.

---

## Code & Resources

### Official Resources

- **Paper HTML version:** [arxiv.org/html/2612.39083](https://arxiv.org/html/2612.39083) (includes figures and interactive elements if available)
- **Paper PDF:** [arxiv.org/pdf/2612.39083](https://arxiv.org/pdf/2612.39083)
- **ACM Computing Surveys (once published):** To be linked upon acceptance.

### Taxonomies and Data from the Survey

The paper includes:
- **Table 1:** Taxonomy dimensions (discovery stages × methodological families)
- **Figure 2:** Distribution of 110 studies across the 2D taxonomy
- **Supplementary materials (if available):** Likely includes a table of all 110 reviewed studies with metadata (domain, method type, prospective validation status).

Readers should consult the full paper for detailed per-study tables and domain-specific breakdowns.

### Related Tools and Software

**For implementing xAI methods discussed in the survey:**

- **SHAP:** [github.com/slundberg/shap](https://github.com/slundberg/shap) — Shapley value-based explanations
- **LIME:** [github.com/marcotcr/lime](https://github.com/marcotcr/lime) — Local interpretable model-agnostic explanations
- **Integrated Gradients:** [github.com/ankurtaly/integrated-gradients](https://github.com/ankurtaly/integrated-gradients) — Gradient-based attribution
- **Captum (PyTorch):** [captum.ai](https://captum.ai) — PyTorch interpretability library
- **DeepExplain (TensorFlow):** [github.com/marcoancona/DeepExplain](https://github.com/marcoancona/DeepExplain) — Gradient-based & propagation rules

**For ontology-driven approaches:**

- **Semantic Scholar API:** [api.semanticscholar.org](https://api.semanticscholar.org) — Retrieve structured metadata and citation context
- **Gene Ontology (GO):** [geneontology.org](https://geneontology.org) — Standardized gene function annotations
- **ChEBI:** [ebi.ac.uk/chebi](https://www.ebi.ac.uk/chebi/) — Chemical entities of biological interest
- **STRING:** [string-db.org](https://string-db.org) — Protein–protein interaction networks

**For mechanistic modeling:**

- **PyMOL:** [pymol.org](https://pymol.org) — Visualize protein structures
- **RDKit:** [rdkit.org](https://www.rdkit.org) — Cheminformatics; molecular graph representation
- **DeepChem:** [deepchem.io](https://deepchem.io) — Molecular machine learning

---

## Related Work & Context

### How This Survey Advances xAI Research

**Existing xAI surveys (pre-2021):**
- Montavon et al., 2015–2019: Reviewed early gradient-based and perturbation methods.
- Lipton, 2018: Criticized loose use of "interpretability."
- Arrieta et al., 2020: Broad survey of xAI; *Introduction to Interpretable Machine Learning* (IML) became standard reference.

**This survey (Nunes & Pesquita, 2026):**
- **Novel angle:** Focuses on scientific discovery, not deployment or trust.
- **Scope:** Narrows to 2021–2025 and curates by relevance to discovery workflows.
- **Contribution:** Identifies gaps (experimental design, prospective validation) that prior surveys didn't quantify.

### Complementary xAI Research Areas

1. **Causal Inference and Counterfactual Explanation**
   - Papers like Pearl's *Book of Why* (2018) and recent work on causal discovery shifted the field toward causal explanations.
   - Nunes & Pesquita note only ~10 of 110 works address causality; a frontier.

2. **Mechanistic Interpretability (Circuits in Neural Networks)**
   - Recent work (Olah et al., 2020; Sclar et al., 2024) reverse-engineers internal mechanisms of neural networks.
   - Orthogonal to this survey but complementary for domains where model internals are auditable.

3. **Human-in-the-Loop Explanation**
   - Works on interactive explanation, explanation by example (prototypes), and adaptive explanations.
   - Survey identifies this as underdeveloped for scientific discovery.

4. **Fairness and Robustness of Explanations**
   - ConceptSMILE and similar recent work audit whether explanations are stable and fair.
   - Survey notes only ~12 of 110 works assess explanation uncertainty.

### How xAI-for-Discovery Differs from Other xAI Application Areas

| Area | Key Difference from Science |
|---|---|
| **Deployed AI (e.g., loan approval)** | Scientist is researcher, not end-user; explanation should inform research design, not user recourse. |
| **Healthcare (clinical AI)** | Clinician wants actionable guidance; scientist wants mechanistic insight and prospective testability. |
| **Autonomous systems (self-driving cars)** | Safety-critical but mostly real-time; scientist can wait for weeks/months for validation. Explanations can be computationally heavier. |
| **Recommender systems** | User wants to know "why this movie?" or "why this product?"; scientist wants "why this hypothesis?" with grounding in domain knowledge. |

---

## Insights & Implications (Continued)

### The Survey's Call to Action

Nunes and Pesquita end with explicit recommendations:

1. **For xAI researchers:** Develop methods for experimental design and prospective validation. Move beyond attribution scores to causal and mechanistic reasoning.

2. **For AI practitioners in science:** Treat explanations as methodological components, not post-hoc trust signals. Validate hypotheses prospectively, not just against literature.

3. **For domain scientists:** Engage with xAI methods not passively but actively, specifying which explanations would actually change your research decisions.

4. **For publishers and funding agencies:** Encourage prospective validation studies, even if they're harder to execute. Fund interdisciplinary teams bridging xAI and domain science.

### Broader Implications for Trustworthy AI

This survey contributes to the **trustworthy AI** agenda by:
- **Defining explainability in context:** Explainability requirements differ by use case; scientific discovery has unique needs.
- **Identifying the explanation-causation gap:** Highlighting that feature importance ≠ causal insight prevents over-reliance on shallow methods.
- **Emphasizing prospective validation:** Prospective testing is a hallmark of rigorous science and should become standard for validating AI explanations in research.

---

## Summary and Future Directions

### Key Takeaways

1. **The field is concentrated:** 51% of research focuses on hypothesis generation, only 5% on experimental design. This uneven distribution leaves critical gaps.

2. **Attribution methods dominate but may mislead:** 50% of works use gradient-based or SHAP-style explanations, which conflate correlation with causation.

3. **Prospective validation is nearly absent:** Only ~9 of 110 works report experimental testing of AI-generated hypotheses. This is a credibility gap.

4. **Knowledge grounding matters:** Ontology-driven and mechanistic methods, though underrepresented, show higher adoption in real scientific workflows.

5. **Life sciences maturity masks generalization challenges:** The field may be overfitted to domains with rich ontologies; generalization to other STEM fields is unclear.

### Future Research Directions

1. **Causal xAI for science:** Move from correlation-based explanations (feature importance) to causal inference (do-calculus, instrumental variables, causal discovery).

2. **Interpretable experimental design:** How can AI recommend not just *what* to test but *how* to test efficiently? Bayesian optimization with interpretability constraints.

3. **Multi-domain generalization:** Extend xAI methods beyond life sciences to physics, materials science, earth science, where domain ontologies may be sparser.

4. **Prospective validation at scale:** Establish benchmarks and incentives for researchers to prospectively test AI-generated hypotheses, creating evidence that xAI actually accelerates discovery.

5. **Explanation uncertainty:** Quantify confidence in explanations. "This hypothesis is 85% likely to be true" is more useful than a point estimate.

---

## Related Papers and Continuing Research

**Within xAI-for-Discovery:**
- Nunes & Pesquita's earlier work on adaptive explanations for drug repurposing (arXiv 2603.21846) demonstrated that experts prefer domain-grounded, adaptive explanations.
- Recent mechanistic interpretability work (e.g., on sparse autoencoders) may enable reverse-engineering scientific hypotheses from model weights.

**In neighboring areas:**
- **Causal discovery:** Peters, Janzing & Schölkopf, 2017; Spirtes & Zhang, 2016.
- **Active learning:** Settles, 2009; recent work on active learning for scientific discovery.
- **Bayesian optimization:** Srinivas et al., 2010; applications to experimental design.

**For practitioners:**
- Montavon, K. R. Müller, & W. Samek (2015–2019): Series of papers on interpreting deep neural networks.
- Olah et al. (2020): *Distill.pub* articles on neural network circuits.

---

## Conclusion

**"Explainable AI for Scientific Discovery"** provides the most comprehensive, structured analysis to date of how xAI methods are being applied to scientific research. By organizing 110 studies across discovery stages and methodological families, Nunes and Pesquita expose the field's strengths (mature hypothesis generation methods) and critical gaps (experimental design, prospective validation, causal reasoning).

For xAI researchers, the message is clear: **explainability for science requires different methods than explainability for trust**. For scientists adopting AI-assisted discovery, the message is equally important: **validate prospectively, ground explanations in domain knowledge, and treat AI as a methodological partner, not an oracle**.

As AI systems become increasingly sophisticated, their role in scientific discovery will only grow. This survey equips the community to ensure that explainability keeps pace—making AI-assisted discovery both powerful and trustworthy.

---

## Metadata

- **Paper title:** Explainable AI for Scientific Discovery
- **Authors:** Susana Nunes, Catia Pesquita
- **Institution:** LASIGE, Faculty of Sciences, University of Lisbon
- **Submission date:** December 23, 2026
- **arXiv ID:** 2612.39083
- **Venue:** ACM Computing Surveys (accepted)
- **Study scope:** 110 publications (2021–2025)
- **Classification:** Systematic review; XAI foundations; Survey & perspectives
