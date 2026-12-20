# ISC2 AI Security Pilot Exam: Study Series, Part 2

## Domain 2: AI Governance, Ethics, Risk, and Compliance (17%)

**How to use this:** read the notes for each objective (2.1 to 2.7), then try the questions at the end before you look at the answers. The domain carries 17% of the exam, so expect roughly 27 of the 160 questions to come from here.

**Domain 2 in one sentence:** *Who decides what AI may do, by which rules, with what risk accepted, under which laws, and who is answerable when it goes wrong.*

**Memory hook for the whole domain:** **G-E-R-P-S-A-E** = **G**overnance, **E**thics, **R**isk, **P**rivacy and IP, **S**upply chain, **A**ccountability and oversight, **E**ducation.

---

## 2.1 Establish AI governance, frameworks, and policies

### Core ideas
- **Governance** = the structure of roles, policies, processes and decision rights that directs how AI is built, bought and used. **Security** protects it; **governance** decides what is allowed.
- **Typical governance structure**
  - Board / executive sponsor: sets risk appetite and strategy.
  - AI governance committee (security, legal, privacy, risk, data science, HR, business): approves use cases and policies.
  - Model owners and data owners: day-to-day accountability.
  - Independent assurance (internal audit): checks that the rules are followed.
- **Policy hierarchy:** policy (the "must", broad) → standards (the "what", measurable) → procedures (the "how", step by step) → guidelines (advice, optional).
- **Key AI policies to know:** AI acceptable use policy (including shadow AI), data classification and handling for AI, model development and release policy, third-party AI procurement policy, human oversight policy, incident response policy for AI.
- **AI inventory (register):** you cannot govern what you cannot see. List every model, dataset, AI feature, vendor and owner, including "hidden" AI embedded in SaaS tools.
- **Use-case risk tiering:** classify each AI use case (for example low, medium, high) and scale controls to the tier. Higher impact on people's rights, safety or money means more review.

### Frameworks and laws (know what each is *for*)

| Framework / law | What it is | Remember it as |
|---|---|---|
| **NIST AI RMF 1.0** | Voluntary risk framework | Four functions: **Govern, Map, Measure, Manage**. *Govern* is the cross-cutting one. |
| **ISO/IEC 42001** | Certifiable AI **management system** standard (AIMS) | Like ISO 27001 but for AI: plan, do, check, act. |
| **ISO/IEC 23894** | Guidance on **AI risk management** | Applies ISO 31000 ideas to AI. |
| **ISO/IEC 27001 / 27701** | Information security / privacy management systems | Foundation that AI controls sit on. |
| **EU AI Act** | Binding law, **risk-based** | Tiers: **unacceptable (banned)**, **high-risk** (strict duties), **limited** (transparency), **minimal**. Separate duties for general-purpose AI models. |
| **OECD AI Principles / UNESCO Recommendation** | International ethics guidance | Non-binding, shape national laws. |
| **GDPR** | EU data protection law | Lawful basis, data minimisation, DPIA, rights on automated decisions (Art. 22). |
| **Kenya Data Protection Act, 2019** | Kenyan privacy law, regulated by the ODPC | Data subject rights, registration of controllers/processors, cross-border transfer rules. |
| **MITRE ATLAS, OWASP LLM Top 10** | Threat knowledge bases | Not governance frameworks; used for threat modelling and testing. |

**Exam tip:** a question that asks for a *certifiable* standard means **ISO/IEC 42001**. A question about a *voluntary, outcome-based* framework with Govern/Map/Measure/Manage means **NIST AI RMF**. A question about *legally binding, risk-tiered* rules means **EU AI Act**.

### Governance lifecycle
Define strategy and risk appetite → inventory and classify use cases → write policies → assign roles (RACI) → apply controls → monitor and measure → audit → improve.

### Common traps
- Governance is **not** only an IT or security task. It is cross-functional.
- A policy without an owner, a metric and an enforcement path is only a document.
- Compliance with a framework does not equal being secure. It shows you followed a method.

---

## 2.2 Apply responsible AI principles and ethics

### The principles (most frameworks converge on these)
1. **Fairness and non-discrimination:** avoid unjust bias against people or groups.
2. **Transparency:** be open that AI is used and how it is used.
3. **Explainability / interpretability:** be able to give understandable reasons for outputs.
4. **Accountability:** a named human or body answers for outcomes.
5. **Privacy:** protect personal data across the lifecycle.
6. **Safety, security and robustness:** the system behaves reliably, including under attack.
7. **Human-centricity and human oversight:** people stay in control of consequential decisions.
8. **Sustainability / societal wellbeing** (increasingly included).

### Bias, fairness and explainability
- **Sources of bias:** unrepresentative training data (sampling bias), historical bias in labels, measurement bias, proxy variables (postcode standing in for ethnicity), and feedback loops.
- **Fairness metrics (conceptual):** *demographic parity* (equal positive rate across groups), *equalised odds* (equal error rates across groups), *disparate impact* (a ratio of selection rates between groups; the "four-fifths rule" is a common screening heuristic). Different metrics can conflict, so the choice is a governance decision.
- **Mitigation points:** pre-processing (fix data), in-processing (fairness-aware training), post-processing (adjust outputs). Always test across subgroups, not just overall accuracy.
- **Explainability tools:** SHAP, LIME, feature importance, model cards. Transparent (interpretable) models are preferred for high-stakes decisions, because there is a **trade-off between accuracy and interpretability**.
- **Documentation artefacts:** **model cards** (what the model does, limits, metrics), **datasheets for datasets**, **impact assessments**.

### ISC2 Code of Ethics (from your reading list)
The four canons, in **priority order**:
1. Protect society, the common good, necessary public trust and confidence, and the infrastructure.
2. Act honorably, honestly, justly, responsibly, and legally.
3. Provide diligent and competent service to principals.
4. Advance and protect the profession.

**Exam rule:** when duties conflict, the **earlier canon wins**. Protecting society beats loyalty to your employer. Check the October 2026 editions on your reading list for any wording changes, but the order of precedence is the idea examiners test.

### Common traps
- "Remove the protected attribute" does **not** remove bias, because proxies remain.
- Explainability is not the same as transparency. Transparency is disclosure; explainability is giving reasons.
- Ethics is not only a legal question. Something can be legal and still unethical.

---

## 2.3 Implement AI risk management and assessments

### Risk basics
- **Risk = likelihood × impact.** Qualitative (high/medium/low), semi-quantitative (scores), or quantitative (money, for example expected loss).
- **Risk appetite** = how much risk the organisation is *willing* to take to pursue goals. **Risk tolerance** = acceptable variation around that appetite for a specific objective. **Inherent risk** = before controls. **Residual risk** = after controls.
- **Risk treatment options:** **Mitigate** (reduce), **Transfer** (insurance, contract), **Avoid** (do not do the activity), **Accept** (formally, by the right owner). Only an authorised risk owner can accept risk.
- **Risk register:** each risk with owner, rating, treatment, status and review date.

### AI-specific risks to list
- **Technical:** adversarial examples, data poisoning, model theft, prompt injection, hallucination, drift (data and concept drift), brittleness.
- **Ethical / societal:** bias, discrimination, manipulation, misinformation, deepfakes.
- **Legal / compliance:** privacy breaches, IP infringement, non-compliance with sector and AI laws.
- **Operational:** over-reliance (automation bias), lack of fallback, vendor lock-in, unclear ownership.
- **Reputational and financial.**
- **Agentic AI:** excessive agency (too many tools or permissions), cascading actions, unintended autonomy.

### Assessments (know the names)
| Assessment | Purpose |
|---|---|
| **AI risk assessment** | Identify and rate risks of an AI system |
| **AI Impact Assessment (AIIA) / Algorithmic Impact Assessment** | Effects on people, rights, society |
| **DPIA** (Data Protection Impact Assessment) | Required under GDPR for high-risk processing; similar in Kenya's DPA for high-risk processing |
| **Threat model** | How an attacker could abuse the system (STRIDE, MITRE ATLAS) |
| **Third-party risk assessment** | Vendor and supply-chain risk (see 2.5) |
| **Conformity assessment** | Proving a high-risk system meets legal requirements (EU AI Act) |

### Process
Establish context → **identify** → **analyse** → **evaluate** → **treat** → **monitor and review** → communicate throughout. In NIST AI RMF terms: **Map** (context and risks), **Measure** (test and quantify), **Manage** (prioritise and treat), all under **Govern**.

### Common traps
- Risk assessment is **continuous**, not a one-off before launch. Models drift.
- You cannot reduce all risk to zero. The goal is risk *within appetite*.
- Do the assessment **before** deployment and again on any major change.

---

## 2.4 Ensure data privacy, protection, and Intellectual Property (IP) rights

### Privacy principles (GDPR-style, also reflected in Kenya's DPA)
Lawfulness, fairness and transparency; **purpose limitation**; **data minimisation**; accuracy; **storage limitation**; integrity and confidentiality; accountability.

### Privacy in the AI lifecycle
- **Training data:** do you have a lawful basis and consent for this use? Was it collected for a compatible purpose?
- **Rights of individuals:** access, correction, erasure ("right to be forgotten"), objection, portability, and rights regarding **solely automated decisions** with significant effects. *Machine unlearning* is hard, so prevention (data minimisation up front) is better than cure.
- **Privacy risks unique to AI:** memorisation and **training-data extraction**, **membership inference** (was this person's record in the training set?), **model inversion**, and leaking personal data via prompts or outputs.
- **Privacy-enhancing technologies (PETs):** anonymisation, **pseudonymisation** (still personal data!), **differential privacy**, federated learning, homomorphic encryption, secure enclaves / confidential computing, synthetic data.
- **Cross-border transfers:** need a legal mechanism (adequacy, standard clauses, local rules). Data residency can matter for cloud AI services.
- **Controls:** classification, DLP, access control, encryption, retention schedules, logging, privacy by design and by default.

### Intellectual property
- **Training-data copyright:** scraping and using copyrighted material is legally contested and varies by jurisdiction. Governance answer: **know provenance and licences** of data, keep records, prefer licensed or opt-in data.
- **Output ownership:** whether AI-generated content is protected, and who owns it, varies by law (many systems require human authorship). Check vendor terms.
- **Trade secrets and confidentiality:** staff pasting code or customer data into public AI tools can leak it. Use enterprise tools with no-training and retention guarantees, plus DLP.
- **Open-source and model licences:** some model licences restrict commercial use or require attribution. Check before use.
- **Provenance and watermarking:** content credentials (for example C2PA), watermarks and logging help show origin of AI-generated content.
- **Indemnification:** some vendors offer IP indemnity. Read the conditions.

### Common traps
- **Pseudonymised data is still personal data**. Truly **anonymised** data is not, but re-identification risk must be assessed.
- Consent is only one lawful basis. It is not always the right or only one.
- "It is on the public internet" does not mean "free to use for training".

---

## 2.5 Manage third-party and AI supply chain risks

### What is in the AI supply chain
Pre-trained models and weights, datasets, ML libraries and frameworks, model hubs, plugins and tools for LLMs, APIs, cloud and GPU providers, data labelling vendors, and MLOps platforms.

### Key risks
- Backdoored or **poisoned pre-trained models**; unsafe serialisation formats (for example pickle files that can execute code on load).
- Vulnerable or malicious dependencies (typosquatting, compromised packages).
- Unknown training-data provenance (legal and bias risk).
- Vendor outage, lock-in, change of terms, or vendor using your data to train their models.
- Fourth-party risk (your vendor's vendors).
- Insecure plugins or tool integrations given broad permissions.

### Controls
- **Due diligence before onboarding:** security questionnaires, certifications (ISO 27001, ISO 42001, SOC 2), data handling and model training terms, incident history.
- **Contracts:** data ownership and use limits, confidentiality, breach notification timelines, **right to audit**, SLAs, sub-processor approval, exit and data return/deletion, IP indemnity, liability.
- **Technical:** source models only from trusted registries, **verify hashes and signatures**, scan model files and dependencies, pin versions, sandbox untrusted models, keep an **AI Bill of Materials (AI-BOM)** / SBOM covering models, data and libraries.
- **Ongoing:** continuous monitoring, periodic reassessment, tiered by vendor criticality, exit plan tested.
- **Shared responsibility:** with cloud and AI-as-a-service, the provider secures the platform, **you** remain responsible for your data, configuration, access and use.

### Common traps
- Using a vendor does not transfer **accountability**. You can transfer some *risk* (contract, insurance) but not responsibility.
- Due diligence is **before** onboarding and **recurring**, not once.

---

## 2.6 Enforce accountability, human oversight, and auditing

### Accountability
- Assign a named **owner** for every AI system (business owner, model owner, data owner). Use a **RACI** chart so roles are clear.
- Keep **decision records and documentation** so outcomes can be traced to people and choices.
- Define escalation paths and what happens when the AI harms someone (redress, appeal, remediation).

### Human oversight models
| Model | Meaning | Use when |
|---|---|---|
| **Human-in-the-loop (HITL)** | A person approves each decision before it takes effect | High-stakes, low volume (medical, credit, hiring) |
| **Human-on-the-loop (HOTL)** | System acts; a person monitors and can intervene | Medium risk, higher volume |
| **Human-in-command (HIC)** | Humans decide whether and how the system is used at all, can switch it off | Strategic oversight |

Oversight must be **meaningful**: the reviewer needs authority, competence, time and information. Beware **automation bias** (trusting the machine too much) and "rubber-stamping". Provide a **kill switch** and fallback process.

### Auditing and assurance
- **Three lines model:** 1st line = owns and manages risk (business/engineering); 2nd line = oversight (risk, compliance, security); 3rd line = independent assurance (internal audit).
- **Audit types:** internal, external/third-party, certification (for example ISO 42001), regulatory, and **algorithmic/bias audits**.
- **Audit evidence:** inventory, policies, risk assessments, model cards, test and bias results, change records, access logs, incident records, training records.
- **Logging for accountability:** inputs, outputs, model version, prompts and tool calls (with privacy protection), approvals, overrides. Logs should be **tamper-resistant** and retained per policy.
- **Monitoring metrics:** accuracy, drift, fairness, override rates, incident counts, policy exceptions.
- **Findings workflow:** finding → risk rating → remediation owner and date → verification → closure.

### Common traps
- Oversight that cannot actually override the system is not oversight.
- Audit independence matters: the people who built the system should not be the only ones auditing it.
- "The algorithm did it" is never an acceptable accountability answer.

---

## 2.7 Develop AI security education and awareness

### Why it matters
People are a major attack surface: social engineering with deepfakes and AI-written phishing, accidental data leakage into public AI tools (shadow AI), and over-trust in AI answers.

### Programme design
- **Role-based training:**
  - All staff: acceptable use, what data never goes into AI tools, spotting AI-enabled phishing and deepfakes, verifying outputs, how to report.
  - Developers and data scientists: secure coding with AI assistants, prompt injection, data poisoning, model supply chain, secure MLOps.
  - Security and SOC: AI threats, detection, AI incident response.
  - Legal, risk, compliance: AI laws, impact assessments, auditing.
  - Executives and board: strategy, risk appetite, accountability.
- **Methods:** onboarding and annual training, microlearning, phishing and deepfake simulations, tabletop exercises, red team demos, champions network, clear reporting channel with no-blame culture.
- **Measure effectiveness:** completion rates (weak alone), simulation click/report rates, policy-violation trends, incident reports from staff, knowledge assessments.
- **Keep it current:** content must be updated as threats and laws change.

### Common traps
- Training completion is an **activity** metric. Behaviour change is the **outcome** metric.
- Awareness alone does not replace technical controls (DLP, approved-tool lists).

---

## Quick-revision sheet (cram table)

| Topic | Must remember |
|---|---|
| NIST AI RMF | Govern, Map, Measure, Manage |
| ISO/IEC 42001 | Certifiable AI management system |
| EU AI Act | Unacceptable / High / Limited / Minimal |
| Risk | Likelihood × impact; mitigate, transfer, avoid, accept |
| Appetite vs tolerance | Willingness vs acceptable variation |
| Residual risk | What is left after controls |
| Fairness | Test across subgroups; proxies remain after removing attributes |
| ISC2 Ethics | Society first, then honour/law, then principals, then profession |
| Pseudonymised data | Still personal data |
| DPIA | Before high-risk processing |
| AI-BOM | List of models, data, libraries |
| HITL / HOTL / HIC | Approve / monitor / command |
| Three lines | Own / oversee / assure |
| Accountability | Cannot be outsourced |

## Reading list map (where to look for each objective)

- **2.1 Governance and policy:** *AI Strategy and Security* (Wendt); *Principles of AI Governance and Model Risk Management* (Sayles); *AI Trust, Risk, and Security Management* (Manoj et al.); *Security Policies and Implementation Issues* (Johnson, Easttom).
- **2.2 Ethics:** *Beyond the Algorithm* (Santos, Radanliev); ISC2 Code of Ethics; ISC2 Code of Professional Conduct.
- **2.3 Risk:** *AI Trust, Risk, and Security Management*; *Principles of AI Governance and Model Risk Management*; *Adversarial AI Attacks, Mitigations, and Defense Strategies* (Sotiropoulos).
- **2.4 Privacy and IP:** *Privacy and Security for Large Language Models* (Lin); *Building an Anonymization Pipeline* (Arbuckle, El Emam); *Beyond the Algorithm*.
- **2.5 Supply chain:** *Software Supply Chain Security* (Crossley); *Combating Cyberattacks Targeting the AI Ecosystem* (Sood); *Security Architecture for Hybrid Cloud* (Buckwell et al.).
- **2.6 Accountability and audit:** *Principles of AI Governance and Model Risk Management*; *Defensive Security Handbook* (Brotherston et al.); *Core Software Security* (Ransome, Misra).
- **2.7 Awareness:** *The Developer's Playbook for Large Language Model Security* (Wilson); *AI-Native LLM Security* (Malik, Huang, Dawson); *Defensive Security Handbook*.

---

# Practice Questions (Domain 2)

Choose the **best** answer. Answers and explanations follow after the questions.

**Q1.** A company wants a certifiable standard it can be audited against to show it runs a structured management system for AI. Which should it adopt?
- A. NIST AI RMF
- B. ISO/IEC 42001
- C. OWASP Top 10 for LLM Applications
- D. MITRE ATLAS

**Q2.** In the NIST AI RMF, which function is cross-cutting and underpins the other three?
- A. Map
- B. Measure
- C. Manage
- D. Govern

**Q3.** Under the EU AI Act's risk-based approach, an AI system used for social scoring by public authorities falls into which category?
- A. Minimal risk
- B. Limited risk
- C. High risk
- D. Unacceptable risk

**Q4.** A hiring model is trained without the "gender" column, yet it still selects far fewer women. What is the most likely explanation?
- A. Proxy variables correlated with gender remain in the data
- B. The model is underfitted
- C. Differential privacy was applied
- D. The model has too many layers

**Q5.** A security professional is asked by management to hide a known flaw in an AI system that could harm the public. According to the ISC2 Code of Ethics, which canon takes precedence?
- A. Provide diligent and competent service to principals
- B. Advance and protect the profession
- C. Protect society, the common good, necessary public trust and confidence, and the infrastructure
- D. Act in the best financial interest of the employer

**Q6.** Which statement about explainability is most accurate?
- A. It is identical to transparency
- B. It means giving understandable reasons for a model's outputs
- C. It always improves model accuracy
- D. It is only needed for unsupervised models

**Q7.** A risk analyst calculates risk by multiplying the probability of a prompt-injection attack by its estimated financial loss. What is this an example of?
- A. Qualitative assessment
- B. Quantitative assessment
- C. Risk transfer
- D. Risk avoidance

**Q8.** The business buys cyber insurance to cover losses from an AI-related data breach. Which risk treatment is this?
- A. Mitigate
- B. Accept
- C. Transfer
- D. Avoid

**Q9.** After applying controls, a risk remains. What is this called, and who may formally accept it?
- A. Inherent risk; the security team
- B. Residual risk; the authorised risk owner
- C. Residual risk; the vendor
- D. Inherent risk; the auditor

**Q10.** Which is the BEST description of risk appetite?
- A. The amount of risk left after controls
- B. The level of risk an organisation is willing to pursue to meet its objectives
- C. A list of all identified threats
- D. The cost of a security control

**Q11.** A team plans to process customer data to train a high-risk scoring model. Which assessment should typically be completed BEFORE processing starts?
- A. Penetration test report
- B. Data Protection Impact Assessment (DPIA)
- C. Quarterly vulnerability scan
- D. Business continuity test

**Q12.** A dataset has had names replaced with random tokens, but a separate table maps tokens back to names. How should this data be treated?
- A. As anonymous data outside privacy law
- B. As pseudonymised data that is still personal data
- C. As public data
- D. As synthetic data

**Q13.** An attacker queries a model to work out whether a specific individual's record was in the training set. Which attack is this?
- A. Model inversion
- B. Membership inference
- C. Prompt injection
- D. Evasion

**Q14.** Employees keep pasting proprietary source code into a free public chatbot. Which combination BEST addresses the risk?
- A. Ban all discussion of AI at work
- B. Approved enterprise AI tools, an acceptable use policy, DLP and training
- C. Rely on employees' judgment
- D. Block only the chatbot's mobile app

**Q15.** Which technique adds calibrated statistical noise so that individual records cannot be reliably identified from model outputs?
- A. Federated learning
- B. Differential privacy
- C. Tokenisation
- D. Hashing

**Q16.** Before using a pre-trained model from a public hub, what is the BEST first control?
- A. Deploy it directly to production to test performance
- B. Verify provenance, hashes and licence, scan the file, and test it in a sandbox
- C. Rename the file
- D. Check only the download count

**Q17.** An organisation uses a cloud AI service from a provider that holds ISO 27001 and ISO 42001 certificates. Who remains accountable for how the organisation's customer data is used in the AI application?
- A. The cloud provider only
- B. The organisation
- C. The certification body
- D. The regulator

**Q18.** Which contractual clause lets a customer verify that an AI vendor's controls actually operate as claimed?
- A. Force majeure
- B. Right to audit
- C. Non-compete
- D. Automatic renewal

**Q19.** A loan-approval AI makes final decisions that significantly affect applicants. Which oversight model gives the strongest control, with a person approving each decision before it takes effect?
- A. Human-out-of-the-loop
- B. Human-on-the-loop
- C. Human-in-the-loop
- D. Fully autonomous operation with logging

**Q20.** Reviewers approve 99.8% of AI recommendations within seconds and never override. Which risk does this MOST suggest?
- A. Data poisoning
- B. Automation bias and rubber-stamping
- C. Model theft
- D. Concept drift

**Q21.** In the Three Lines model, which group provides independent assurance?
- A. Business and engineering teams
- B. Risk and compliance functions
- C. Internal audit
- D. The AI model itself

**Q22.** Which is an OUTCOME metric of a security awareness programme (not just an activity metric)?
- A. Number of training emails sent
- B. Percentage of staff who completed the course
- C. Increase in the rate of staff reporting simulated deepfake phishing
- D. Number of slides in the training deck

**Q23.** An AI system's training data came from scraping websites with unclear licences. What is the BEST governance response?
- A. Ignore it because the data was public
- B. Document provenance, assess legal risk with counsel, and prefer licensed or opt-in data going forward
- C. Delete the model's logs
- D. Rename the dataset

**Q24.** Which statement about AI governance is TRUE?
- A. It is purely a technical responsibility of the security team
- B. It requires cross-functional roles, policies and decision rights
- C. It ends once the model is deployed
- D. It replaces risk management

**Q25.** A fairness test shows a model's overall accuracy is 95%, but accuracy for one minority group is 70%. What is the correct conclusion?
- A. The model is fair because overall accuracy is high
- B. The model needs subgroup analysis and mitigation before deployment
- C. Fairness is not measurable
- D. Only the minority group's data should be deleted

---

# Answers and Explanations

**Q1. B.** ISO/IEC 42001 is the certifiable AI management system standard. NIST AI RMF is voluntary and not certifiable. OWASP and MITRE ATLAS are threat knowledge bases.

**Q2. D.** *Govern* is cross-cutting. Map, Measure and Manage operate within the culture, policies and accountability that Govern sets.

**Q3. D.** Social scoring by public authorities is a practice the EU AI Act prohibits (unacceptable risk). High-risk systems are allowed with strict obligations; limited-risk has transparency duties; minimal has none.

**Q4. A.** Removing a protected attribute does not remove bias because correlated proxies (for example job history, postcode, hobbies) can reconstruct it. Test outcomes across groups.

**Q5. C.** The ISC2 canons are in priority order. Protecting society and the public trust comes first, above duty to employers or the profession.

**Q6. B.** Explainability is about giving understandable reasons for outputs. Transparency is about disclosure of use and design. They are related but not identical, and explainability does not necessarily improve accuracy.

**Q7. B.** Using probability × monetary loss is quantitative analysis (for example expected loss). Qualitative uses ratings such as high, medium and low.

**Q8. C.** Insurance shifts financial impact to another party: risk transfer. Accountability for the underlying risk still stays with the organisation.

**Q9. B.** Risk remaining after controls is residual risk. Only an authorised risk owner (with the authority for that risk level) formally accepts it, not the security team by default and not the vendor.

**Q10. B.** Risk appetite is how much risk the organisation is willing to take in pursuit of its goals. A is residual risk, C is a threat list, D is control cost.

**Q11. B.** A DPIA is required before high-risk processing of personal data (GDPR, and similar in Kenya's Data Protection Act). Pen tests, scans and BC tests are valuable but not the prerequisite for this question.

**Q12. B.** If re-identification is possible using additional information, the data is pseudonymised and remains personal data. Only properly anonymised data (irreversibly de-identified) falls outside privacy law.

**Q13. B.** Membership inference determines whether a record was part of the training data. Model inversion reconstructs training features or attributes; prompt injection manipulates instructions; evasion alters inputs at inference time.

**Q14. B.** Layered governance works best: provide a sanctioned tool, set clear policy, technically enforce with DLP, and train users. Bans and hope do not work and drive shadow AI.

**Q15. B.** Differential privacy adds calibrated noise to limit what can be inferred about any individual. Federated learning keeps data local, tokenisation and hashing are different techniques.

**Q16. B.** Check provenance, integrity (hashes or signatures), licence, scan for malicious payloads (for example unsafe serialisation) and sandbox test first. Popularity alone is not assurance.

**Q17. B.** Certifications of the provider do not transfer accountability. Under shared responsibility, the customer remains accountable for its data, configuration, access and use.

**Q18. B.** A right-to-audit clause lets the customer, or its auditor, verify the vendor's controls. The other options are not assurance mechanisms.

**Q19. C.** Human-in-the-loop requires approval of each decision before it takes effect. Human-on-the-loop only monitors. Out-of-the-loop and fully autonomous are the weakest in oversight terms.

**Q20. B.** Near-total approval in seconds suggests reviewers are trusting the system without real scrutiny (automation bias). Meaningful oversight needs time, authority, competence and information.

**Q21. C.** Internal audit is the third line and gives independent assurance. The first line owns and manages risk, the second provides oversight, and a model cannot assure itself.

**Q22. C.** A rise in reporting of simulated attacks shows changed behaviour, an outcome. Emails sent, completions and slides are activity measures.

**Q23. B.** Document provenance, get legal input, and move to licensed or opt-in data. "It was public" is not a licence, and hiding evidence worsens the situation.

**Q24. B.** Governance is cross-functional and continuous, covering roles, policies and decision rights across the whole lifecycle. It complements, and does not replace, risk management.

**Q25. B.** Overall accuracy can hide poor performance on subgroups. Do subgroup analysis, find the cause (data representation, labels, features) and mitigate before deployment. Deleting the group's data would make things worse.

---

## Self-score

- 22 to 25: strong. Move on to Domain 3.
- 17 to 21: good. Re-read the objectives where you missed questions.
- Below 17: re-read the notes, then retry the questions after a day.

*Next in the series: Part 3, Domain 3: AI Data Management, Privacy, and Model Security (19%).*
