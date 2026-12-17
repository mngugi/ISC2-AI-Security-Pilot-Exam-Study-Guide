# ISC2 AI Security Study Series, Part 1: AI Concepts and Security Fundamentals

Prepared for Peter Mwangi Ngugi · Domain 1 · December 2026

## How to use this series

Domain 1 carries 10% of the pilot exam. The exam has 160 multiple-choice items in 3 hours, and it is linear, so you cannot skip a question and come back. Practise choosing once and moving on.

Study one or two sections per sitting (about 30 minutes). Read the notes, cover them, explain the key idea aloud, then answer the check questions.

| Sitting | Sections | Focus |
| --- | --- | --- |
| 1 | 1.1 | AI foundations |
| 2 | 1.2 | GenAI and agents |
| 3 | 1.3 and 1.4 | Limits, data, privacy |
| 4 | 1.5 | Threats |
| 5 | 1.6 and 1.7 | Controls and use cases |

## 1.1 AI concepts and building blocks

**Big picture:** AI ⊃ machine learning (ML) ⊃ deep learning ⊃ generative AI.

# The AI Hierarchy: From Artificial Intelligence to Generative AI

## 1. Big Picture

Artificial Intelligence (AI) is the broadest field, containing Machine Learning (ML), Deep Learning (DL), and Generative AI.


**Conceptual hierarchy:**
```

Artificial Intelligence (AI)
│
└── Machine Learning (ML)
    │
    └── Deep Learning (DL)
        │
        └── Generative AI
```
# The AI Hierarchy

This is the hierarchical relationship between the major areas of artificial intelligence.

## The AI hierarchy

**Artificial Intelligence (AI)**
The broadest field: machines performing tasks associated with human intelligence.

**Machine Learning (ML)**
Systems learn patterns from data.

**Deep Learning (DL)**
Uses multilayer artificial neural networks.

**Generative AI**
Generates text, images, audio, video and code.

> **Conceptual nesting:** each inner field is a subset of the broader field, although generative AI is not exclusively deep learning.

## 1. Understanding each layer

| Field | What it does | Examples |
|---|---|---|
| AI | Simulates intelligent behaviour | Expert systems, robotics |
| ML | Learns patterns from data | Regression, SVM, Random Forest |
| Deep Learning | Learns complex representations | CNNs, RNNs, Trans |

# The AI Hierarchy

This is the hierarchical relationship between the major areas of artificial intelligence.

## The AI hierarchy

**Artificial Intelligence (AI)**
The broadest field: machines performing tasks associated with human intelligence.

**Machine Learning (ML)**
Systems learn patterns from data.

**Deep Learning (DL)**
Uses multilayer artificial neural networks.

**Generative AI**
Generates text, images, audio, video and code.

> **Conceptual nesting:** each inner field is a subset of the broader field, although generative AI is not exclusively deep learning.

## 1. Understanding each layer

| Field | What it does | Examples |
|---|---|---|
| AI | Simulates intelligent behaviour | Expert systems, robotics |
| ML | Learns patterns from data | Regression, SVM, Random Forest |
| Deep Learning | Learns complex representations | CNNs, RNNs, Trans |

=======
>>>>>>> c258d75d2302702fb144f2b283441638ed543e5d
**Types by capability:** narrow AI does specific tasks (all of today's production systems); general AI would match humans across tasks; superintelligence would exceed them. The last two are hypothetical.

**Evolution:** rule-based expert systems → statistical ML → deep learning → transformers and foundation models → agents.

| Paradigm | Learns from | Example | Typical attack |
| --- | --- | --- | --- |
| Supervised | Labelled data | Spam classifier | Label flipping |
| Unsupervised | Unlabelled data | Anomaly detection, clustering | Slowly shifting what looks normal |
| Semi/self-supervised | Few labels, or labels made from the data | LLM pre-training | Poisoned web data |
| Reinforcement | Rewards from actions | Robotics, game agents | Reward hacking |

**Evolutionary computation** searches for solutions through selection, crossover and mutation (for example genetic algorithms). It needs no gradients. It is used in optimisation and fuzzing.

**Neural networks** are layers of weighted connections, trained by backpropagation and gradient descent.

- **CNN:** filters that detect local patterns; images and malware-as-image analysis.
- **RNN/LSTM:** processes sequences step by step and keeps a hidden state; time series and logs.
- **Transformer:** uses self-attention to relate all tokens to each other in parallel; the basis of LLMs.

**Hardware:** CPU for general control; GPU for massively parallel training and inference; TPU, a Google chip built for tensor maths; high-bandwidth memory (VRAM/HBM) limits model and batch size. Security concerns include leftover data in shared GPU memory, side channels, firmware and supply chain.

**Check yourself**

1. Which paradigm would you use to group unknown network traffic with no labels?
2. Why did transformers overtake RNNs for language?
3. Name one security risk of sharing GPUs between tenants.

## 1.2 Generative AI and modern architectures

**Models:** a large language model (LLM) predicts the next token. Multimodal models handle text plus images, audio or video, so instructions can hide in any of these.

**NLP building blocks:** tokenisation (split text into units), stemming and lemmatisation (reduce words to roots), part-of-speech tagging, named entity recognition, embeddings.

**Tokens and context window:** the context window is the maximum number of tokens the model can consider at once, covering instructions, history, retrieved text and output. Token management means budgeting, truncating, summarising and rate limiting, which also protects cost and availability.

**Embeddings and vector databases:** an embedding is a list of numbers representing meaning; similar meanings sit close together. A vector database stores them for similarity search. It needs access control, tenant separation and integrity checks.

**Prompt engineering:** system prompt (rules), user prompt (request), zero-shot (no examples), few-shot (some examples), chain-of-thought (reason step by step). A system prompt is not a security boundary and should hold no secrets.

**Retrieval-Augmented Generation (RAG):** documents are chunked and embedded → the question retrieves similar chunks → the chunks are added to the prompt → the model answers. It gives fresher, traceable answers without retraining. Risks: poisoned documents, indirect prompt injection, and retrieving data the user is not allowed to see.

**Fine-tuning** changes model weights.

- **Full fine-tuning:** updates all weights; costly.
- **PEFT:** updates only a small set of parameters.
- **LoRA:** a PEFT method that freezes the base model and trains small low-rank matrices.

Rule of thumb: use RAG for changing knowledge, fine-tuning for behaviour, style or task skill. Fine-tuning can weaken safety behaviour, so re-test afterwards.

**Agents:** a model that plans, calls tools and acts in a loop. Agent-to-agent means agents delegating to each other. Short-term memory lasts a session; long-term memory persists across sessions, so one poisoned entry can affect later ones. Give agents their own identity, least-privilege tools and human approval for high-impact actions.

**Check yourself**

4. A company policy changes weekly. RAG or fine-tuning?
5. What makes LoRA cheaper than full fine-tuning?
6. Why is persistent agent memory a security concern?

## 1.3 Limitations and performance

- **Hallucination:** fluent but false output. Reduce with grounding (RAG), citations and verification.
- **Non-determinism:** the same input can give different outputs because of sampling. Lower temperature reduces variation but does not guarantee identical or correct output.
- **Uncertainty:** confidence scores may be poorly calibrated.

| Degradation | What changes | Example |
| --- | --- | --- |
| Data drift | Input distribution | Customers start using a new channel |
| Concept/model drift | Relationship between input and correct answer | Fraudsters change tactics |
| Behavioural drift | How the model or agent responds | Tone or refusals shift after an update |
| Model collapse | Quality and diversity | Repeated training on AI-generated data |

**Metrics**

- Accuracy: share of all predictions that are correct; misleading on imbalanced data.
- Precision: of those flagged, how many were right. Matters when false alarms are costly.
- Recall: of the real cases, how many were caught. Matters when misses are costly.
- F1: balance of precision and recall. ROC-AUC: ability to separate classes across thresholds.
- Text: BLEU (translation), ROUGE (summaries), perplexity (lower is better).
- Benchmarks: MMLU (knowledge), TruthfulQA (truthfulness), HELM (broad evaluation).

**Operational modes:** human-in-the-loop approves before action; human-on-the-loop monitors and can intervene; fully automated acts alone. The higher and less reversible the impact, the more human control you need.

**Check yourself**

7. In malware detection where a miss is very costly, which metric do you favour?
8. What causes model collapse?

## 1.4 Data management and privacy

**Data types:** structured (database tables), semi-structured (JSON, logs), unstructured (text, images, audio). Collect only what the purpose needs, with consent or another lawful basis.

**Lifecycle:** acquisition → extraction → cleaning → transformation → labelling → use → retention → disposal. Each step needs access control and integrity checks.

**Quality:** accuracy, completeness, consistency, timeliness, validity, uniqueness, relevance. Poor representativeness causes bias.

**Provenance** records where data came from and what happened to it. Use metadata, hashes, signatures and dataset versioning. It helps you trace poisoning and prove licensing.

| Technique | What it does | Watch out for |
| --- | --- | --- |
| Tokenisation | Swaps a sensitive value for a token; mapping held securely | The token vault is a target |
| Masking | Hides part of a value (card ending 1234) | Remaining parts may identify |
| k-anonymity | Each record matches at least k−1 others on quasi-identifiers | Weak if the group shares one sensitive value |
| Synthetic data | Artificial data with similar statistics | Can leak real records or carry bias |
| Differential privacy | Adds calibrated noise so one person has little effect | Trades accuracy for privacy |

Pseudonymised data can be re-linked, so it is still personal data. Note that privacy tokenisation and LLM tokenisation are different things.

**Check yourself**

9. What is a quasi-identifier? Give one.
10. Which control shows that a training set was not altered?

## 1.5 Security fundamentals and threats

**Zero Trust for AI:** never trust, always verify; least privilege; assume breach. Treat model output, retrieved text and agent messages as untrusted. Enforce authorisation outside the model.

| Threat | Stage | Meaning | Key defence |
| --- | --- | --- | --- |
| Direct prompt injection | Inference | User input overrides instructions | Input filtering, least privilege |
| Indirect prompt injection | Inference | Instructions hidden in documents or web pages | Separate and sanitise external content |
| Jailbreaking | Inference | Bypassing safety rules | Guardrails, red teaming |
| Evasion | Inference | Crafted input causes a wrong prediction | Adversarial training |
| Data poisoning | Training or retrieval | Corrupted data plants errors or backdoors | Provenance, validation |
| Model inversion | Inference | Reconstructing training data from outputs | Limit output detail, differential privacy |
| Membership inference | Inference | Learning whether a record was in training | Reduce overfitting, differential privacy |
| Model extraction | Inference | Copying a model through many queries | Rate limits, monitoring |
| Exfiltration | Any | Stealing data or weights | Egress control, encryption |

**Frameworks**

- **OWASP Top 10 for LLM Applications (2026):** 1 Prompt Injection, 2 Sensitive Information Disclosure, 3 Excessive Agency, 4 Supply Chain, 5 Data and Model Poisoning, 6 Unbounded Consumption, 7 Misinformation, 8 Hidden Context Exposure, 9 Vector and Embedding Weaknesses, 10 Improper Output Handling. OWASP also has a separate list for agentic applications. Older books use the 2025 order.
- **NIST AI Risk Management Framework:** Govern, Map, Measure, Manage. NIST AI 100-2 gives an adversarial ML taxonomy.
- **MITRE ATLAS:** a knowledge base of adversary tactics and techniques against AI, modelled on ATT&CK.

Memory hook: OWASP lists **risks**, NIST manages **risk**, ATLAS maps **attackers**.

**Check yourself**

11. A CV contains hidden text telling the screening model to rank it first. What attack is this?
12. Which framework would you use to map an attacker's techniques?

## 1.6 Controls, safeguards and principles

**Guardrails** work in layers: validate input, detect injection and toxicity, restrict tools, then check output for personal data, secrets and unsafe code before anything uses it. No single filter is enough.

**Responsible AI:** transparency (people know AI is used and how), explainability (why a decision was made, for example SHAP or LIME), fairness, bias awareness, accountability, privacy and safety.

**Model verification:** check hashes and signatures, keep a model card and an AI bill of materials, avoid unsafe serialisation formats such as untrusted pickle files (safetensors is safer), and test with evaluations and red teaming before release and after every change.

**Isolation:** separate development, training and production; sandbox agent code execution; segment networks and restrict outbound traffic; use containers, virtual machines or air gaps according to sensitivity.

**Check yourself**

13. Why must LLM output be validated before it reaches a shell or database?
14. What is the difference between transparency and explainability?

## 1.7 Solutions and use cases

**Business and development:** chatbots, document processing, decision support, code generation and review. Risks include insecure generated code, invented package names that attackers register, data leakage and unapproved "shadow AI".

| Industry | Use | Main concern |
| --- | --- | --- |
| Healthcare | Imaging, clinical support | Patient safety, health data privacy |
| Finance | Fraud detection, credit scoring | Bias, explainability, regulation |
| Law enforcement | Forensics, pattern analysis | Due process, false matches, chain of custody |

**Security operations:** alert triage, threat intelligence summaries, anomaly detection, vulnerability prioritisation and automated response playbooks. Automate low-risk, reversible actions; require approval for disruptive ones.

**Check yourself**

15. Which should need human approval: enriching an alert or disabling an executive's account?

## Where to read more

- Steve Wilson, *The Developer's Playbook for LLM Security*: 1.2, 1.5, 1.6.
- John Sotiropoulos, *Adversarial AI Attacks, Mitigations, and Defense Strategies*: 1.5.
- David Ping, *The ML Solutions Architect Handbook*: 1.1 to 1.3.
- Arbuckle and El Emam, *Building an Anonymization Pipeline*: 1.4.
- Santos and Radanliev, *Beyond the Algorithm*: 1.6, 1.7.

## Check-yourself answers

1. Unsupervised learning (clustering or anomaly detection).
2. Self-attention captures long-range links and allows parallel training.
3. Data left in GPU memory, or side-channel leakage.
4. RAG.
5. It trains only small low-rank matrices; the base stays frozen.
6. Poisoned or sensitive content persists into later sessions.
7. Recall.
8. Repeated training on model-generated data.
9. An attribute that identifies someone when combined with others, such as date of birth.
10. Provenance with cryptographic hashes or signatures.
11. Indirect prompt injection.
12. MITRE ATLAS.
13. It is untrusted and could cause command or SQL injection.
14. Transparency is openness about the system; explainability is the reason for a particular output.
15. Disabling the account.

## Multiple-choice practice

Choose one answer for each. Do not go back, as in the real exam.

**Q1.** A team groups unlabelled log events to find unusual ones. Which paradigm is this?

A. Supervised  
B. Unsupervised  
C. Reinforcement  
D. Evolutionary

**Q2.** Which architecture relates all tokens to each other using self-attention?

A. CNN  
B. RNN  
C. Transformer  
D. Genetic algorithm

**Q3.** Which hardware is a Google chip built for tensor operations?

A. CPU  
B. GPU  
C. TPU  
D. HBM

**Q4.** An assistant must answer from policies that change weekly. What fits best?

A. RAG  
B. Full fine-tuning  
C. LoRA  
D. Higher temperature

**Q5.** What does LoRA do?

A. Retrains every weight  
B. Trains small low-rank matrices with the base frozen  
C. Removes tokens  
D. Encrypts weights

**Q6.** What is the main risk of persistent agent memory?

A. Slower GPUs  
B. Smaller context window  
C. Poisoned entries affecting later sessions  
D. Loss of tokenisation

**Q7.** In screening where a missed case is very costly, which metric matters most?

A. Recall  
B. Precision  
C. BLEU  
D. Perplexity

**Q8.** Fraudsters change tactics, so old input-to-answer patterns no longer hold. This is:

A. Model collapse  
B. Concept drift  
C. Non-determinism  
D. Overfitting

**Q9.** Which most directly causes model collapse?

A. Rate limiting  
B. Repeated training on AI-generated data  
C. Human review  
D. Data masking

**Q10.** Each record matches at least k−1 others on quasi-identifiers. This is:

A. Tokenisation  
B. Differential privacy  
C. k-anonymity  
D. Masking

**Q11.** What best shows that a dataset has not been altered since approval?

A. A cryptographic hash  
B. A larger sample  
C. Data labelling  
D. A system prompt

**Q12.** Which data is unstructured?

A. A database table  
B. A spreadsheet of prices  
C. A recorded phone call  
D. A relational index

**Q13.** A web page the model reads contains hidden instructions that it obeys. This is:

A. Model inversion  
B. Indirect prompt injection  
C. Model extraction  
D. Label flipping

**Q14.** An attacker reconstructs training data from model outputs. This is:

A. Evasion  
B. Data poisoning  
C. Model inversion  
D. Jailbreaking

**Q15.** Which is a knowledge base of adversary tactics and techniques against AI?

A. NIST AI RMF  
B. MITRE ATLAS  
C. ISC2 Code of Ethics  
D. k-anonymity

**Q16.** What should happen to LLM output before it reaches a database?

A. It is trusted if the system prompt is strict  
B. It is validated as untrusted input  
C. It is run as written  
D. It is only logged

**Q17.** Giving the reason for one particular credit decision is:

A. Explainability  
B. Isolation  
C. Availability  
D. Provenance

**Q18.** Which best contains code that an agent executes?

A. A longer prompt  
B. A sandbox with restricted outbound traffic  
C. A higher token limit  
D. Shared admin credentials

**Q19.** Which action most needs human approval?

A. Summarising a threat report  
B. Enriching an alert  
C. Disabling an executive's account  
D. Sorting tickets

**Q20.** A coding assistant suggests a package that does not exist. The main security risk is:

A. An attacker registers that name with malicious code  
B. The GPU overheats  
C. The data drifts  
D. Recall rises

**Q21.** A key concern for AI used in law enforcement is:

A. False matches and due process  
B. BLEU score  
C. Context window pricing  
D. Zero-shot prompting

## Multiple-choice answers

1. B. No labels are used.
2. C. Self-attention defines the transformer.
3. C. The TPU is Google's tensor chip.
4. A. Update the documents, not the model.
5. B. It is a parameter-efficient method.
6. C. Memory carries content across sessions.
7. A. Recall measures how many real cases are caught.
8. B. The input-to-answer relationship changed.
9. B. Diversity is lost over generations.
10. C. That is the definition of k-anonymity.
11. A. A changed file gives a different hash.
12. C. Audio has no fixed schema.
13. B. The instructions arrive through external content.
14. C. Inversion recovers training information.
15. B. ATLAS maps attacker behaviour.
16. B. Model output can carry injection payloads.
17. A. It explains a specific output.
18. B. Isolation limits the damage.
19. C. It is disruptive and high impact.
20. A. The invented name can be hijacked.
21. A. Errors can affect people's rights.
