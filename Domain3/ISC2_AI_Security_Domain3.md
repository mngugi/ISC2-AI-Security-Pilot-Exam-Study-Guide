---
title: "ISC2 AI Security Study Series — Domain 3"
subtitle: "AI Data Management, Privacy, and Model Security (19% of the exam)"
---

# Revision Notes

**Big picture:** protect the *data*, then the *model*, then everything you borrow from others.

## 3.1 Data Governance, Lineage and Accountability

- **Roles:** the *owner* is accountable and sets classification and access. The *steward* looks after quality and metadata. The *custodian* runs storage and technical controls. The *controller* decides why and how personal data is processed; the *processor* acts on the controller's instructions.
- **Sovereignty vs residency:** residency is *where* data is stored; sovereignty is *whose laws* apply. Cross-border transfers need a lawful mechanism.
- **Classification and tagging:** label sensitivity so controls can follow the data, including into embeddings and vector stores. Impact assessments (e.g. a DPIA) come before high-risk processing.
- **Provenance and lineage:** provenance is the origin; lineage is the path and transformations since. Label real and synthetic data.
- **Chain of custody:** an unbroken, tamper-evident record of who handled what and when.
- **Lifecycle:** collect → validate → transform → retain → archive → delete.

## 3.2 Privacy and Compliance Controls

- **Privacy by Design:** privacy is built in from the start and on by default: lawful basis, consent where relied on, purpose limitation, data minimisation.

| Technique | What it does | Watch out |
|:--|:----|:----|
| Tokenisation | Swaps a value for a token mapped in a vault | Reversible; protect the vault |
| Masking | Hides part of a value | Format stays visible |
| Anonymisation | Irreversibly removes identifiability | Linkage attacks can re-identify weak attempts |
| Differential privacy | Calibrated noise limits any one person's influence | Smaller epsilon: more privacy, less utility |
| Noise injection | Adds randomness | No formal guarantee on its own |

- **GDPR:** personal data of people in the EU; privacy by design (Art. 25), DPIA (Art. 35), erasure (Art. 17), 72-hour breach notice to the regulator (Art. 33).
- **HIPAA:** US health information; de-identify by Safe Harbor or Expert Determination.
- **PCI DSS:** payment card data; never store the CVV after authorisation.
- **AI challenges:** bias can persist through proxy variables. Erasure is hard once a model has memorised data: it may require retraining or machine unlearning.

## 3.3 Securing Training Data

- **Poisoning:** malicious samples that degrade or steer the model.
- **Backdoor:** hidden trigger; the model behaves normally until it appears.
- **Label flipping:** unauthorised changes to labels.
- **Extraction:** pulling memorised training data out of a model.
- **Defences:** trusted sources, hashing, signed and versioned datasets, restricted write access, separation of duties for labelling, outlier detection, output filtering, deduplication, differential privacy.
- **Recursive training:** training on model-generated data can cause *model collapse*. Keep verified human data and track synthetic content.

## 3.4 Cryptography and Data Protection

- **DSPM** finds sensitive data and shows its exposure. **DLP** and semantic filtering stop it leaving through prompts or outputs.
- **Data states:** at rest (e.g. AES-256), in transit (TLS 1.3), in use (confidential computing, trusted execution environments).
- **Keys:** generate → store → distribute → use → rotate → revoke → destroy. A KMS manages them; BYOK means the customer supplies the key. Keep secrets out of code and prompts.
- **Agentic access:** give agents only the data needed for the task and purpose, through a governed data catalogue.
- **Sanitisation:** cryptographic erasure destroys the key; micro-shredding destroys the media. Degaussing does not work on SSDs.

## 3.5 Model Lifecycle and Governance

- Every model needs an **owner**, a **risk classification** and an **approval workflow**.
- A **model card** documents purpose, data, performance and limits. The **registry** holds approved versions only.
- **Pipeline:** validate, package in a safe format (safetensors rather than untrusted pickle, which can execute code), sign, serve with short-lived credentials.
- Sanitise inputs and outputs; have a tested **rollback**.
- Monitor **drift**, **bias** and **anomalies**. Audit trails record events while masking or hashing personal data.

## 3.6 Model Confidentiality, Integrity and Availability

- **Confidentiality:** encrypt and restrict access to weights and code.
- **Extraction (model theft):** many queries used to build a copy. Use authentication, rate limits, query monitoring and less detailed outputs.
- **Watermarking** embeds a mark to show ownership; **fingerprinting** identifies a model by its distinctive traits.
- **Integrity:** hashing detects change; signing also proves who released it.
- **Availability:** rate limits, quotas and graceful degradation.

## 3.7 Supply Chain Risk

- Assess public and third-party datasets for licence, consent, quality, bias and poisoning.
- Verify vendor provenance with signatures, checksums and an AI bill of materials (AIBOM).
- Pre-trained models can carry backdoors, bias or unsafe serialised code. Fine-tuning does not reliably remove them.

# Exam Traps

- Pseudonymised or tokenised data is still personal data; truly anonymised data is not.
- A hash alone does not prove the author; a signature does.
- Poisoning attacks training; evasion attacks inference.
- Encryption at rest does not protect data while it is being processed.

# Suggested Reading

- Privacy: Arbuckle and El Emam, *Building an Anonymization Pipeline*; Lin, *Privacy and Security for Large Language Models*.
- Model attacks: Sotiropoulos, *Adversarial AI Attacks, Mitigations, and Defense Strategies*; Wilson, *The Developer's Playbook for LLM Security*.
- Supply chain: Crossley, *Software Supply Chain Security*.

# Practice Questions

**1. Who is accountable for classifying a training dataset and approving access to it?**

A\) Data custodian\
B\) Data owner\
C\) Data processor\
D\) Data steward

**2. A firm stores EU customer data in Kenya. Which concern is about which country's laws apply?**

A\) Data lineage\
B\) Data minimisation\
C\) Data sovereignty\
D\) Data tagging

**3. Which record shows every transformation a dataset went through from source to model?**

A\) Data lineage\
B\) Model card\
C\) Retention schedule\
D\) Access list

**4. Which control best proves a dataset was not altered as it passed between teams?**

A\) Verbal sign-off\
B\) Shared folder\
C\) Weekly backup\
D\) Chain of custody with hashes

**5. Data collected for billing is now to be used to train a chatbot. Which principle is at risk first?**

A\) Availability\
B\) Purpose limitation\
C\) Non-repudiation\
D\) Graceful degradation

**6. Which technique gives a mathematical limit on what reveals one individual's participation?**

A\) Masking\
B\) Tokenisation\
C\) Differential privacy\
D\) Encryption at rest

**7. Card numbers must be replaced but recoverable by an authorised service. Use:**

A\) Tokenisation\
B\) Anonymisation\
C\) Hard deletion\
D\) Noise injection

**8. A user asks for erasure, but the model has memorised their data. What is the most complete remedy?**

A\) Delete the chat log only\
B\) Add a system prompt\
C\) Lower the temperature\
D\) Retrain without the data

**9. Which may NOT be stored after card authorisation under PCI DSS?**

A\) Cardholder name\
B\) CVV code\
C\) Expiry date\
D\) Truncated card number

**10. A vision model misreads stop signs only when a yellow sticker is present. This is:**

A\) Model drift\
B\) Model extraction\
C\) A backdoor attack\
D\) Membership inference

**11. An insider changes 'fraud' labels to 'legitimate'. Best preventive control?**

A\) Restricted write access and dual review of labels\
B\) Larger context window\
C\) Rate limiting the inference API\
D\) Model watermarking

**12. Repeatedly training on a model's own outputs mainly risks:**

A\) Key exposure\
B\) Model collapse\
C\) Denial of service\
D\) Token theft

**13. Which tool discovers where sensitive AI data sits and how exposed it is?**

A\) DLP\
B\) KMS\
C\) WAF\
D\) DSPM

**14. Which stops a chatbot from returning national ID numbers in a reply?**

A\) Output DLP with semantic filtering\
B\) Encryption in transit\
C\) Model registry\
D\) Key rotation

**15. Which protects data while it is being processed?**

A\) Full-disk encryption\
B\) TLS\
C\) Confidential computing\
D\) Archiving

**16. BYOK means the:**

A\) Provider picks and hides the key\
B\) Customer supplies the encryption key\
C\) Model generates its own key\
D\) Key is embedded in the prompt

**17. Fastest way to sanitise a large encrypted AI storage array for reuse?**

A\) Delete the folders\
B\) Quick format\
C\) Degauss the SSDs\
D\) Cryptographic erasure

**18. Where should production pipelines pull models from?**

A\) Approved model registry\
B\) A developer laptop\
C\) Latest public upload\
D\) A shared chat link

**19. Why is loading an untrusted pickle model file dangerous?**

A\) It is too large\
B\) It loses accuracy\
C\) It can execute arbitrary code\
D\) It cannot be encrypted

**20. Accuracy falls slowly as customer behaviour changes. This is:**

A\) Poisoning\
B\) Drift\
C\) Evasion\
D\) Watermarking

**21. An account sends millions of systematic queries to copy a model. Best first control?**

A\) Disk encryption\
B\) Model cards\
C\) Data archiving\
D\) Rate limits, quotas and query monitoring

**22. Which proves a model file is unchanged and came from the approved publisher?**

A\) Digital signature\
B\) Plain checksum on the same page\
C\) File name\
D\) Model card

**23. A company wants to prove a rival's model was copied from theirs. Use:**

A\) Tokenisation\
B\) Masking\
C\) Watermarking or fingerprinting\
D\) Graceful degradation

**24. Under overload, the service switches to a smaller model and keeps core functions. This is:**

A\) Rollback\
B\) Graceful degradation\
C\) Sanitisation\
D\) Unlearning

**25. Best first step before adopting a public foundation model?**

A\) Fine-tune it immediately\
B\) Trust its download count\
C\) Encrypt the output\
D\) Verify provenance and run a risk assessment


# Solutions

1. **B) Data owner.** The owner holds accountability; others carry out the work.
2. **C) Data sovereignty.** Sovereignty is about legal jurisdiction; EU rules on transfers still follow the data.
3. **A) Data lineage.** Lineage traces movement and change.
4. **D) Chain of custody with hashes.** It gives a tamper-evident handling history.
5. **B) Purpose limitation.** A new use needs a compatible purpose or a new lawful basis.
6. **C) Differential privacy.** Differential privacy bounds any single record's influence.
7. **A) Tokenisation.** A vault maps tokens back to the originals.
8. **D) Retrain without the data.** Filters only hide output. Unlearning is an option but is harder to verify.
9. **B) CVV code.** CVV is sensitive authentication data.
10. **C) A backdoor attack.** A hidden trigger activates the behaviour.
11. **A) Restricted write access and dual review of labels.** It stops unauthorised label changes.
12. **B) Model collapse.** Diversity and quality degrade over generations.
13. **D) DSPM.** DSPM is discovery and posture; DLP enforces on data movement.
14. **A) Output DLP with semantic filtering.** The control must inspect content.
15. **C) Confidential computing.** Trusted execution environments protect data in use.
16. **B) Customer supplies the encryption key.** The customer gets more control over the key lifecycle.
17. **D) Cryptographic erasure.** Destroying all key copies leaves the data unreadable.
18. **A) Approved model registry.** The registry holds reviewed, versioned models.
19. **C) It can execute arbitrary code.** Deserialisation can run attacker code.
20. **B) Drift.** Real-world data has moved away from training data.
21. **D) Rate limits, quotas and query monitoring.** They slow and reveal extraction.
22. **A) Digital signature.** Signing gives integrity and authenticity.
23. **C) Watermarking or fingerprinting.** These support ownership claims.
24. **B) Graceful degradation.** Reduced service is better than none.
25. **D) Verify provenance and run a risk assessment.** Check origin, integrity, licence and behaviour before use.
