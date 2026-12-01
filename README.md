# Jimena Jauregui, PhD, MSc
**AI Safety & Evaluation Researcher | Quantitative Social Science, NLP & Statistical Modelling**  
📍 London, UK | 🔗 [LinkedIn](https://www.linkedin.com/in/jimena-jauregui-jj) | ✉️ [jimenajauregui@gmail.com](mailto:jimenajauregui@gmail.com)

---

### About Me

I am an interdisciplinary researcher operating at the intersection of **AI Safety, Empirical Model Evaluation, and the Social Sciences**. Combining a **PhD in Social Sciences (*Summa Cum Laude*)** with an **MSc in Data Science and Artificial Intelligence** (Birkbeck, University of London), my research investigates how meaning, concepts, and discourse evolve across contexts and time—and how language models behave, degrade, or influence human beliefs in complex socio-technical environments.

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
