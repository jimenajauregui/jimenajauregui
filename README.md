# Jimena Jauregui, PhD, MSc
**AI Safety Researcher | PhD Social Sciences (UBA) & MSc Data Science & AI (Birkbeck, University of London) | Sociotechnical Evals & LLM behavior**  
📍 London, UK | 🔗 [LinkedIn](https://www.linkedin.com/in/jimena-jauregui-jj) | ✉️ [jimenajauregui@gmail.com](mailto:jimenajauregui@gmail.com)

---

### About Me

I'm an interdisciplinary researcher working across **AI Safety, Sociotechnical Evaluations and the Social Sciences.**

My background combines a **PhD in Social Sciences** (specialising in discourse analysis and communication) from the University of Buenos Aires with an **MSc in Data Science and AI** from Birkbeck, University of London. Here, you'll find my work investigating how meaning evolves across contexts and how language models behave, degrade and influence human beliefs in complex environments.

---

### Flagship Research Repositories

#### 1. [From Scaling to Signifiers: Manufacturing Enunciative Authority in Human-AI Persuasion](https://github.com/jimenajauregui/scaling-to-signifiers-eval)
* **Focus:** Human-AI Interaction, Persuasion RCTs, Deceptive Framing & Computational Semiotics
* **Methods:** Multilevel Mixed-Effects GLMs (`statsmodels`), Bayesian Hierarchical Modelling (`PyMC`, `Bambi`, `ArviZ`, 4-chain NUTS MCMC), Region of Practical Equivalence (`ROPE`) testing, and NLP discourse feature extraction across **N = 3,939** experimental trials and **J = 75** claims (`Anthropic/persuasion`).
* **Key Insight:** Demonstrates that persuasive capability scales monotonically toward human parity (`Claude 3 Opus`: 79.6% posterior mass in human-parity ROPE; `OR = 1.442, p < 0.0001`), and proves via multilevel mediation analysis that red-team *"Deceptive"* prompts persuade humans primarily by fabricating **3× to 5× more institutional and statistical authority signifiers** (`OR = 1.125, p = 0.0019`) rather than superior rhetorical style.

#### 2. [Temporal Concept Drift in Multi-Label Legal Classification: Encoder vs. Decoder Benchmark](https://github.com/jimenajauregui/MSc_Project)
* **Focus:** Architectural Robustness, Temporal Concept Drift & High-Stakes Domain Evaluation
* **Methods:** Strict chronological evaluation pipelines preventing temporal data leakage across **UK-LEX (1950–2018 Acts of UK Parliament)** and **EUR-LEX (1990–2019 EU statutory legislation)**.
* **Key Insight:** Benchmarks fine-tuned domain-specific encoders (`Legal-BERT`, `Legal-BERT-LWAN` with **Spectral Decoupling** regularisation) against autoregressive decoder LLMs (`Llama 3 8B` via Zero-Shot and 3-Shot In-Context Learning), evaluating Micro/Macro-F1 degradation on rare tail concepts and computational latency trade-offs across historical shifts.

---

### Technical & Methodological Toolkit

* **AI Evaluation & NLP:** Python (`PyTorch`, `HuggingFace Transformers`, `scikit-learn`, `numpy`, `pandas`, `scipy`), Encoder Fine-Tuning (`BERT`, `RoBERTa`, `Legal-BERT`), Autoregressive LLM Benchmarking (`Llama 3`, `Claude`), Multi-Label Classification, Temporal Concept Drift, Pragmatic & Semiotic Discourse Feature Engineering.
* **Statistical & Probabilistic Modelling:** Multilevel / Hierarchical Mixed-Effects GLMs (Linear & Logistic GLMMs via `statsmodels`), Bayesian Hierarchical Inference & MCMC (`PyMC`, `Bambi`, `ArviZ`), Posterior Evidence Theory (95% HDI, Probability of Direction, ROPE Equivalence), Variance Decomposition (ICC), ANCOVA, RCT Analysis.
* **Research Engineering & Reproducibility:** Git & GitHub, Automated Unit Testing (`pytest`), Modular Python Pipelines, Jupyter, SQL, Data Visualization (`matplotlib`, `seaborn`), AI-Assisted Coding Workflows (`OpenCode`, `Antigravity`).
