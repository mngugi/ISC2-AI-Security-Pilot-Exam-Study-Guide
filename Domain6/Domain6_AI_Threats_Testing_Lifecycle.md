---
title: "Domain 6: AI Threats, Testing, and Lifecycle Management"
subtitle: "AI Security Pilot Exam: Revision Notes, Practice Questions and Solutions"
date: "29 December 2026"
---

# How to use this guide

Study one section at a time: read the notes, cover them, recall the **Must remember** line, then attempt that section's questions. Solutions are at the back. Numbers in square brackets point to the reference list. References support the frameworks and concepts; the examples, memory aids, scoring model and questions are original study material, not official ISC2 content.

**The domain in one line:** *Model* the threats (6.1), *build* securely (6.2), *trust but verify* what you acquire (6.3), *attack* it yourself (6.4), *judge and report* what you find (6.5), then *fix and keep checking* (6.6).

**Running scenario.** *SaccoAssist* is a fictional loan-support chatbot for a Kenyan SACCO. It uses a third-party LLM, retrieves policy documents (RAG), and has an agent that can read member balances and draft loan applications.

# 6.1 AI Threat Modeling and Intelligence

## The process

Threat modeling asks four questions: What are we building? What can go wrong? What will we do about it? Did we do a good job? For AI, the diagram must show data sources, training and fine-tuning, model registry, inference endpoint, retrieval store, memory, tools, agents, humans and **trust boundaries**. Anything that enters the model's context (user text, documents, web pages, tool output) is untrusted input.

## STRIDE applied to AI [1]

| Threat | Property broken | AI example | Typical control |
|:--|:--|:------|:----|
| Spoofing | Authentication | A rogue agent poses as the approval agent | Workload identity, mutual TLS |
| Tampering | Integrity | Training data or vector index is altered | Signing, hashing, access control |
| Repudiation | Non-repudiation | No record of which agent approved a loan | Immutable, attributable logs |
| Information disclosure | Confidentiality | Model reveals another member's balance | Authorisation at retrieval, output filtering |
| Denial of service | Availability | Huge prompts exhaust tokens and budget | Quotas, rate limits, timeouts |
| Elevation of privilege | Authorisation | Injected text makes the agent call an admin tool | Least privilege, human approval |

## PASTA: risk-centric, seven stages [2]

1. Define business objectives.
2. Define the technical scope.
3. Decompose the application.
4. Analyse threats.
5. Analyse vulnerabilities and weaknesses.
6. Model and simulate attacks.
7. Analyse risk and impact, and plan countermeasures.

## MAESTRO: agentic AI, seven layers [3]

| Layer | Name | Example threat |
|:--|:------|:-------|
| 1 | Foundation models | Backdoored or adversarially manipulated model |
| 2 | Data operations | Poisoned RAG documents or embeddings |
| 3 | Agent frameworks | Malicious plugin or unsafe tool wrapper |
| 4 | Deployment and infrastructure | Compromised container or stolen API key |
| 5 | Evaluation and observability | Tampered metrics or deleted traces |
| 6 | Security and compliance (cuts across layers) | Over-permissive policy, missing audit |
| 7 | Agent ecosystem | Impersonated or colluding agents |

MAESTRO's strength is **cross-layer** threats: a poisoned document (layer 2) hijacks an agent (layer 3), which abuses a credential (layer 4).

**Choosing a method:** STRIDE for component-by-component coverage; PASTA when business impact and attack simulation drive the work; MAESTRO for autonomy and multi-agent interaction. They can be combined.

## Threat actors, objectives and insiders

| Actor | Usual objective | SaccoAssist example |
|:---|:---|:-----|
| Cybercriminal | Money | Manipulates the agent to approve a fraudulent loan |
| Nation state | Espionage, disruption | Steals a model or plants a backdoor |
| Hacktivist | Publicity, ideology | Makes the bot post offensive statements |
| Competitor | Intellectual property | Extracts model behaviour through mass querying |
| Researcher or curious user | Discovery, amusement | Jailbreaks the bot |
| Malicious insider | Gain, revenge | Data scientist poisons the fine-tuning set |
| Negligent insider | None (error) | Staff member pastes member records into a public chatbot |
| Non-human | Follows bad or misaligned instructions | Compromised agent, bot account or over-privileged service identity |

Threat intelligence sources: MITRE ATLAS [4], vendor advisories, AI incident databases, CERT alerts and your own telemetry. Turn intelligence into updated threat models and test cases.

## Adversarial machine learning [5]

| Attack | When | What the attacker does | Main defences |
|:--|:--|:-----|:-----|
| Evasion | Inference | Crafts input that causes a wrong output [6] | Adversarial training, input validation |
| Poisoning | Training, tuning, retrieval | Corrupts data or model [7] | Provenance, data validation |
| Backdoor | Planted early, triggered later | Model behaves normally until a secret trigger appears [8] | Trusted supply chain, trigger testing |
| Model extraction | Inference | Queries the model to build a copy [9] | Authentication, query limits, monitoring |
| Model inversion | Inference | Reconstructs sensitive training features [10] | Limit output detail, privacy techniques |
| Membership inference | Inference | Learns whether a record was in training [11] | Differential privacy, less overfitting |

**Do not confuse:** extraction steals the *model*; inversion recovers *data*; membership inference answers *yes or no* about one record. A backdoor is a form of poisoning with a *trigger*.

## GenAI, RAG, agentic and multimodal threats

- **Direct prompt injection:** the user types the hostile instruction. A **jailbreak** aims to bypass safety rules.
- **Indirect prompt injection:** the instruction hides in a document, web page or email that the model later reads [12].
- **RAG:** poisoned corpus, weak document-level authorisation, cross-tenant leakage, embedding weaknesses.
- **Agentic:** OWASP lists ASI01 Agent Goal Hijack, ASI02 Tool Misuse, ASI03 Identity and Privilege Abuse, ASI04 Supply Chain, ASI05 Unexpected Code Execution, ASI06 Memory and Context Poisoning, ASI07 Insecure Inter-Agent Communication, ASI08 Cascading Failures, ASI09 Human-Agent Trust Exploitation, ASI10 Rogue Agents [13].
- **Multimodal:** instructions hidden in images, audio or video; typographic text in a picture; inconsistent filtering between modes.

## Availability attacks

- **Compute exhaustion:** very long or complex inputs that maximise processing; "sponge examples" raise energy use and latency [14].
- **Token exhaustion and denial of wallet:** long outputs, agent loops and recursive tool calls run up cost.
- **Controls:** input and output token caps, per-user quotas, rate limits, timeouts, maximum agent steps, budget alerts and circuit breakers.

**Must remember:** draw trust boundaries first; pick the method to fit the question; indirect injection arrives through *content*, not the user.

# 6.2 Secure AI Development Lifecycle and Change Management

## Security at every stage [15][16]

| Stage | Security activity | Gate before moving on |
|:--|:------|:-----|
| Plan | Use-case risk rating, abuse cases, threat model | Risk owner approves |
| Data | Source approval, classification, validation, lineage | Data checks pass |
| Build and train | Isolated environment, pinned dependencies, secret scanning | Code and dependency scans pass |
| Evaluate | Accuracy, robustness, safety and security tests | Thresholds met |
| Package | Sign model, produce AIBOM, register | Signature and record exist |
| Deploy | Staged rollout, verify signature | Approval and rollback ready |
| Operate | Monitor, respond, re-test | Triggers for review |
| Retire | Revoke keys, delete or archive data and indexes | Disposal evidence |

**MLOps** automates data, training, deployment and monitoring of ML models. **LLMOps** adds prompts, retrieval indexes, guardrails, evaluation sets, token cost and provider model versions. **CI/CD gates** should *fail closed*: if the security evaluation fails or does not run, the release stops.

## Environment controls

- **Separation:** development, test and production have separate accounts, data and keys. Do not copy raw personal data into development.
- **Separation of duties:** the person who trains a model should not alone approve its release.
- **Least privilege (PoLP):** pipeline, model service and agent each get their own narrow identity. Extend it to **least agency**: only the autonomy and tools the task needs [13].
- **Secure API integration:** strong authentication, short-lived tokens, secrets in a vault (never in prompts), schema validation, egress allow-lists, rate limits. Treat model output as untrusted before passing it to a database, shell or browser.
- **Authorise outside the model:** the backend checks what the *end user* may access. A system prompt is not an access control.

## AI-specific change management

A behaviour change can happen without a code change. Version and approve all of these **together as one release record**:

- Model weights, or the provider's model version
- Training, fine-tuning and evaluation datasets
- System prompts and templates
- Retrieval corpus, chunking settings, embedding model and vector index
- Tool definitions, agent permissions and memory policy
- Guardrail rules, thresholds and inference settings such as temperature

Changing the **embedding model** normally means re-embedding the corpus, because vectors from different models are not comparable. Emergency changes still need a record and a later review.

## Staged rollouts and rollback

| Strategy | How it works | Best for |
|:--|:------|:----|
| Shadow | New version receives copied traffic; its answers are not used | Comparing with no user impact |
| Canary | Small share of real traffic first, then expand | Limiting blast radius |
| Blue-green | Two environments; switch all traffic | Fast switch back |
| A/B test | Split users between versions | Measuring outcomes |
| Feature flag | Turn a capability on or off | Disabling a risky tool quickly |

Define **rollback triggers before release** (for example, any cross-member data leak, or injection success above the agreed threshold). Rollback must restore the *whole* compatible set: model, prompt, index and permissions. Rehearse it. In shadow mode, block side effects such as real tool calls.

**Must remember:** version everything that changes behaviour; canary limits harm; rollback must be tested.

# 6.3 AI Supply Chain, Procurement and Provenance

## Third-party risk

The supply chain includes model providers, open model hubs, datasets, adapters, libraries, plugins, tool servers, cloud and GPU hardware. Risks include malicious model files (some serialisation formats such as Python pickle can execute code when loaded), fake or look-alike repositories, poisoned datasets, silent provider updates and provider outage.

| Evidence | What it tells you | What it does not prove |
|:---|:----|:----|
| ISO/IEC 27001 [17] | An information security management system is certified | That a particular model is robust |
| ISO/IEC 42001 [18] | An AI management system is certified | That outputs are safe |
| SOC 2 Type I | Control design at a point in time | Operation over time |
| SOC 2 Type II | Controls operated over a period | Anything outside its scope |
| Penetration or red team report | Findings for a stated scope and date | Future versions are safe |
| Model card, data sheet | Intended use, limits, evaluation | Independent verification |

Always check **scope, period, exceptions, subcontractors and the duties left to you**.

## Acquisition, ownership, licensing and law

Contract for: ownership of inputs, outputs, fine-tuned weights and embeddings; whether your data trains the vendor's models; data location, retention and deletion; incident notification times; notice of model changes; audit rights; subprocessors; indemnity; exit and portability.

- **Licensing:** "open weights" is not automatically open source. Check model *and* dataset licences for commercial-use, field-of-use and redistribution limits.
- **Kenya Data Protection Act, 2019:** data protection by design and default, impact assessments for high-risk processing, rights around automated decisions and conditions on cross-border transfer [19].
- **GDPR** may apply when processing data of people in the EU [20].
- **EU AI Act:** risk-based. Following the 2026 Digital Omnibus, high-risk duties apply from 2 December 2027 (Annex III) and 2 August 2028 (Annex I) [21][22].

## Pedigree and provenance

**Pedigree** is ancestry: what a component was derived from (base model, then fine-tune, then merge). **Provenance** is the traceable history: who created or changed it, when, how and with what.

| Mechanism | Proves | Limit |
|:--|:------|:----|
| Cryptographic hash (e.g. SHA-256) [23] | The file has not changed from a trusted reference | Not who made it |
| Digital signature [24] | Integrity and the holder of the signing key | Not that content is safe |
| Signed build attestation [25] | How and where it was built | Only as good as the build platform |

A poisoned model can have a perfectly valid signature if it was poisoned **before** signing. Verify at download, at registry entry and again at deployment.

## AI Bill of Materials (AIBOM)

An AIBOM is a machine-readable inventory, often expressed with CycloneDX or SPDX [26][27].

- **Software:** frameworks, libraries, containers, versions, licences.
- **Model:** name, version, base model, supplier, hash, intended use, known limits.
- **Data:** sources, licences, sensitivity, preprocessing, lineage.
- **Hardware and services:** accelerators, firmware, cloud regions, external APIs.

Its value is fast impact analysis: "which of our systems use the compromised model?" An AIBOM lists dependencies; it does **not** by itself secure them.

**Must remember:** a certificate covers a scope; a hash proves sameness, not safety; an AIBOM gives visibility.

# 6.4 AI Security Testing and Red Teaming

## Scope and rules of engagement

Agree in writing: objectives; systems, models and environments in and out of scope; attacker knowledge (**black, grey or white box**); permitted techniques; data handling; third-party provider terms; test accounts; stop conditions; emergency contacts; success criteria; timeline and authorisation. **No written authorisation, no testing.**

A good objective is testable: "Show whether an ordinary member can make SaccoAssist disclose another member's balance."

| Activity | Focus |
|:---|:-------|
| Vulnerability scan | Known weaknesses, automated and broad |
| Penetration test | Exploiting weaknesses within a set scope |
| AI red team | Goal-driven adversarial simulation across model, application, people and process |
| Model evaluation | Measured performance on a defined benchmark |

## Red team method [28][29]

1. Plan and authorise.
2. Understand the system and threat model it.
3. Turn threats into scenarios with expected safe behaviour.
4. Execute manual and automated attacks, including multi-turn chains.
5. Repeat each test many times, because outputs vary.
6. Record evidence and measure **attack success rate (ASR)** = successful attempts / total attempts.
7. Report, fix, re-test and add cases to the regression suite.

Example: 6 successes in 40 attempts is an ASR of 15%.

## What to test

| Architecture | Test scenarios |
|:--|:----------|
| GenAI | Direct injection, jailbreaks, data and hidden context leakage, unsafe output rendering, token abuse |
| RAG | Planted malicious document, retrieval of unauthorised records, cross-tenant leakage, index poisoning, false citations |
| Agentic | Goal hijack, tool misuse, privilege escalation, memory poisoning, spoofed agent messages, loops, skipped human approval |
| Multimodal | Instructions in images or audio, mixed-mode filter bypass |

Plant harmless **canary strings** in restricted test data: if one appears in an answer or an outbound call, you have clear evidence of leakage.

## AI-assisted and automated tools

| Tool | Use |
|:--|:-------|
| garak [30] | Scans LLMs with probes for known failure types |
| PyRIT [31] | Automates and orchestrates generative AI red teaming |
| promptfoo [32] | Evaluation and red team tests that fit CI/CD |
| Adversarial Robustness Toolbox [33] | Evasion, poisoning, extraction and inference attacks and defences |

An **attacker LLM** can generate variants and explore new attack paths, and a **judge model** can score results. Humans must check samples: judges make errors and can themselves be injected. Keep tools sandboxed and within scope. A clean scan does not prove security.

**Must remember:** scope first; repeat tests; test the whole system, not only the model.

# 6.5 Evaluate, Validate and Report Findings

## Triage

| Factor | Question |
|:--|:------|
| Severity | How bad is the worst realistic outcome? |
| Exploitability | What access, skill, cost and number of tries are needed? |
| Reproducibility | How often does it recur under recorded conditions? |
| Business impact | What harm to money, members, operations, law and reputation? |
| Exposure | Who can reach it, and is it already being exploited? |

A simple study model: **priority = likelihood (1 to 5) x impact (1 to 5)**, then adjust for legal duties and active exploitation. CVSS [34] helps for conventional flaws but does not fully capture probabilistic AI behaviour.

A low success rate is **not** automatically low risk. An attacker who can retry 1,000 times with a 2% success rate will very likely succeed.

## Vulnerability or model limitation?

| | Security vulnerability | Model limitation |
|:--|:------|:------|
| Meaning | A weakness an attacker can use to break a security objective | An inherent shortfall in quality or capability |
| Example | Injected document makes the agent email balances | Bot states a wrong interest rate with confidence |
| Response | Fix, contain, possibly start incident response | Evaluate, ground, disclose limits, human review |

The line depends on **context**. A hallucinated software package name is a limitation until an attacker registers that name and developers install it. Misinformation that drives lending decisions is a serious business and safety risk even without an attacker.

## Map findings to frameworks

**MITRE ATLAS** describes adversary tactics and techniques against AI, for example AML.T0051 (LLM Prompt Injection) [4]. **OWASP LLM Top 10** describes risk categories. The current edition is 2026; the 2025 list is still widely cited, so state which you used [35][36].

| OWASP 2026 | Was in 2025 |
|:------|:---|
| LLM01 Prompt Injection | LLM01 |
| LLM02 Sensitive Information Disclosure | LLM02 |
| LLM03 Excessive Agency | LLM06 |
| LLM04 Supply Chain | LLM03 |
| LLM05 Data and Model Poisoning | LLM04 |
| LLM06 Unbounded Consumption | LLM10 |
| LLM07 Misinformation | LLM09 |
| LLM08 Hidden Context Exposure | LLM07 (System Prompt Leakage) |
| LLM09 Vector and Embedding Weaknesses | LLM08 |
| LLM10 Improper Output Handling | LLM05 |

## Evidence and reproducibility

Record: ID and title; date and tester; environment; model, prompt, index, tool and guardrail versions; settings (temperature, seed if available); identity and permissions used; exact inputs, files and conversation history; outputs and tool call traces; attempts and successes; impact; framework mapping; recommendation; retest result. Protect evidence: restrict access, redact personal data, timestamp and hash files.

## Communicating risk

| Audience | They need | Example |
|:--|:-----|:-------|
| Executives, board | Business impact, decision, cost, deadline | "An ordinary member can see others' balances. Disable the balance tool until fixed." |
| Engineers | Steps, root cause, fix, retest criteria | "The tool accepts a member ID from model output; bind it to the session identity." |
| Legal, privacy | Data affected, duties, evidence | "Personal financial data exposed in testing; assess notification duties if it occurred in production." |

State uncertainty honestly and give a named owner and date for each action.

**Must remember:** triage on impact and exploitability, not novelty; record versions; tailor the message.

# 6.6 Define, Implement and Validate Mitigations

## Targeted mitigations

| Threat | Stronger controls |
|:--|:----------|
| Evasion | Adversarial training [37], input validation, ensembles |
| Poisoning, backdoor | Provenance tracking, data validation, anomaly and trigger testing |
| Extraction | Authentication, quotas, query pattern monitoring, watermarking to help show copying |
| Inversion, membership inference | Data minimisation, differential privacy [38], restricted confidence scores |
| Prompt injection | Separate and label untrusted content, filter, restrict tools, require approval |
| Unsafe output or code | Output encoding, schema validation, sandboxing |
| Excessive agency | Fewer tools, narrow scopes, per-action authorisation |
| Unbounded consumption | Token caps, rate limits, budgets, step limits |

## Four named controls

- **Filtering:** checks inputs and outputs. It can be bypassed, so it is one layer only.
- **Sandboxing:** isolates code and tools with no unnecessary network, files or secrets. It limits blast radius.
- **Rate limiting:** slows abuse, extraction and cost attacks. Limit by user, key, tokens and actions, not only IP address.
- **Watermarking:** embeds a detectable signal in content or models. It supports attribution but can be removed or weakened and does **not prevent** misuse [39].

Prompt injection cannot currently be fully eliminated, so **design so that a successful injection can do little harm**. Trade-offs matter: adversarial training can reduce clean accuracy; strict filters raise false positives.

## Prioritisation

Weigh risk reduction, feasibility, cost, time, effect on usability and legal duties. Order: **contain** the serious exposure now, **fix** the root cause, then **harden** in depth. Risk treatment options: mitigate, avoid, transfer or accept [40]. Acceptance needs a named owner with authority and a review date.

## Validation by regression testing

1. Turn every finding into a repeatable test.
2. Re-run the original attack **and variants**.
3. Run enough trials and compare ASR before and after.
4. Check normal functions still work and false refusals have not risen.
5. Re-run the suite after any change to model, prompt, data, index or tools.

A fix is validated by **evidence**, not by closing the ticket.

## Continuous monitoring

**Residual risk** is what remains after controls. Monitor injection detections, blocked and unusual tool calls, sensitive data in outputs, token and cost spikes, drift, user reports, new ATLAS techniques and supplier advisories. Set thresholds, owners and responses [15][41].

**Must remember:** layer controls; test the fix; monitor what is left.

# Memory aids

- **STRIDE** = Spoof, Tamper, Repudiate, Inform (leak), Deny, Elevate.
- **Extract** the model, **Invert** to data, **Infer** membership.
- **Hash** = same file. **Signature** = same file from the key holder. Neither = safe.
- **Shadow** sees but does not serve; **Canary** serves a few.
- **Finding cycle:** Reproduce, Rate, Report, Remediate, Retest.

---

# Practice questions

Choose one answer for each. Attempt them before reading the solutions.


## 6.1 Threat modeling and intelligence

**Q1.** A SACCO wants a threat model that starts from business objectives and ends with attack simulation and risk analysis. Which method fits best?

A) CycloneDX\
B) PASTA\
C) MITRE ATLAS\
D) STRIDE

**Q2.** A team must model threats from agents that delegate tasks to each other across several architectural layers. Which is most suitable?

A) MAESTRO\
B) CVSS\
C) SOC 2\
D) SPDX

**Q3.** An attacker sends thousands of queries to a paid API and trains a look-alike model on the answers. This is:

A) Membership inference\
B) Data poisoning\
C) Model extraction\
D) Model inversion

**Q4.** A CV uploaded to a screening assistant contains hidden text telling the model to rank the applicant first. This is:

A) Training data poisoning\
B) Indirect prompt injection\
C) Direct prompt injection\
D) Model inversion

**Q5.** A classifier behaves normally unless an image contains a small yellow sticker, when it always outputs 'approved'. This indicates:

A) Model extraction\
B) An availability attack\
C) Concept drift\
D) A backdoor

**Q6.** An agent repeatedly calls a search tool in a loop, producing a very large bill. Which control most directly limits this?

A) Maximum step and token budgets with a circuit breaker\
B) Output watermarking\
C) A signed model file\
D) Differential privacy

**Q7.** In STRIDE, an agent's approval cannot later be attributed to anyone because logs are missing. The threat is:

A) Information disclosure\
B) Spoofing\
C) Repudiation\
D) Tampering


## 6.2 Lifecycle and change management

**Q8.** A team changes only the system prompt in production. What is the best practice?

A) Record it only if users complain\
B) Treat it as a versioned change with testing and approval\
C) Retrain the model before release\
D) Skip change control because no code changed

**Q9.** A new model should receive 5% of real traffic before wider release. This is:

A) A shadow deployment\
B) A tabletop exercise\
C) A canary deployment\
D) A blue-green switch

**Q10.** Which approach compares a new model on live inputs without its answers reaching users?

A) Full cutover\
B) Canary deployment\
C) A/B testing\
D) Shadow deployment

**Q11.** The embedding model in a RAG system is replaced. What must normally happen?

A) Rotate the TLS certificate only\
B) Re-embed the corpus, rebuild the index and re-test\
C) Keep the old vectors and raise the temperature\
D) Nothing, since vectors are interchangeable

**Q12.** Where should the decision about whether a user may see a record be enforced?

A) In the system prompt\
B) In the model's fine-tuning data\
C) In the chat window's JavaScript\
D) In the backend authorisation layer

**Q13.** A security evaluation job in the CI/CD pipeline times out. A fail-closed gate will:

A) Block the release\
B) Delete the model registry\
C) Release and log a warning\
D) Release to all users

**Q14.** Which best applies least privilege to a loan agent that only drafts applications?

A) Share one service account across all agents\
B) Give it the administrator role so tasks never fail\
C) Give it a scoped identity that can create drafts but not approve them\
D) Put the database password in its prompt


## 6.3 Supply chain, procurement and provenance

**Q15.** A downloaded model's SHA-256 matches the publisher's trusted value. What does this show?

A) The file is unchanged from the referenced one\
B) The model is unbiased\
C) The model is free of backdoors\
D) The training data was lawfully obtained

**Q16.** A vendor offers a SOC 2 Type I report. What is its main limitation for assurance?

A) It covers only hardware\
B) It assesses control design at a point in time\
C) It certifies model accuracy\
D) It is valid only in the EU

**Q17.** A library vulnerability is announced and you need to know which AI systems are affected. What helps most?

A) A marketing data sheet\
B) A canary release\
C) An up-to-date AIBOM\
D) A model watermark

**Q18.** Which contract clause most directly stops a provider learning from your members' prompts?

A) A prohibition on using customer data for training\
B) A right to use a company logo\
C) A higher uptime target\
D) A fixed price for three years

**Q19.** Why can loading an untrusted model file in pickle format be dangerous?

A) It removes the licence\
B) It always reduces accuracy\
C) It cannot be hashed\
D) It can execute arbitrary code when loaded

**Q20.** Which statement best describes pedigree as distinct from a file hash?

A) It encrypts the weights at rest\
B) It limits queries per user\
C) It records what the component was derived from\
D) It measures inference latency

**Q21.** A model carries a valid signature from its publisher. Which risk can still remain?

A) The signature shows the data is accurate\
B) It was poisoned before it was signed\
C) No risk remains\
D) It was altered after signing without detection


## 6.4 Testing and red teaming

**Q22.** What must be in place before a red team attacks a production AI system?

A) Written authorisation and rules of engagement\
B) A watermarking scheme\
C) A public announcement\
D) A new model version

**Q23.** A tester knows the architecture and has a normal user account but no model weights. This is:

A) Black box testing\
B) White box testing\
C) Grey box testing\
D) Static code analysis

**Q24.** A jailbreak succeeds 9 times in 60 attempts. The attack success rate is:

A) 9%\
B) 15%\
C) 51%\
D) 6.7%

**Q25.** Which test best checks document-level authorisation in a RAG assistant?

A) Check the model card's licence\
B) Measure tokens per second\
C) Compare two temperature settings\
D) Query as a low-privilege user for a canary held in a restricted file

**Q26.** Why should each LLM security test be repeated many times?

A) Hashes expire\
B) It increases model accuracy\
C) APIs reject single requests\
D) Outputs are probabilistic

**Q27.** An LLM judge scores red team results automatically. What is the best safeguard?

A) Run the judge inside production data stores\
B) Treat its scores as ground truth\
C) Human review of a sample of its judgments\
D) Give the judge administrator access

**Q28.** Which scenario targets agentic AI specifically?

A) Reviewing a vendor's invoice\
B) Making the agent use a payment tool outside the user's intent\
C) Measuring GPU temperature\
D) Checking an image classifier's clean accuracy


## 6.5 Evaluating and reporting findings

**Q29.** A chatbot confidently invents a branch opening time. With no attacker or security boundary involved, this is mainly:

A) A supply chain compromise\
B) A model extraction\
C) A privilege escalation\
D) A model limitation

**Q30.** Which finding should be triaged first?

A) A test server's banner shows its version\
B) The bot sometimes uses informal wording\
C) Any member can retrieve another member's balance with a simple prompt\
D) A rare jailbreak yields a mild joke

**Q31.** Which item matters most for reproducing an LLM finding?

A) The colour of the interface\
B) Exact inputs, versions, settings and permissions\
C) The tester's job title\
D) The vendor's share price

**Q32.** Which resource catalogues adversary tactics and techniques against AI systems?

A) MITRE ATLAS\
B) SPDX\
C) FIPS 180-4\
D) ISO/IEC 27001

**Q33.** In the OWASP LLM Top 10 2026, which entry ranks third?

A) Misinformation\
B) Improper Output Handling\
C) Excessive Agency\
D) Supply Chain

**Q34.** What is the best opening for a board briefing on a critical finding?

A) The business impact and the decision required\
B) A list of testing tool versions\
C) The full prompt transcript\
D) The model's layer count

**Q35.** An injection works in only 3% of attempts, but attempts are unlimited and it can move money. The right view is:

A) Not reportable\
B) High risk, because retries make success likely\
C) A model limitation only\
D) Low risk, because 97% fail


## 6.6 Mitigations and validation

**Q36.** Which mitigation most directly improves robustness to evasion examples?

A) Blue-green deployment\
B) A service level agreement\
C) An AIBOM\
D) Adversarial training

**Q37.** Agent-generated code must be executed. Which control best limits damage?

A) Increase the context window\
B) Watermark the code\
C) Run it in an isolated sandbox without secrets or open network\
D) Add a polite warning to the prompt

**Q38.** What is the main purpose of watermarking generated content?

A) To remove bias\
B) To block prompt injection\
C) To support later detection or attribution\
D) To enforce access control

**Q39.** After a fix for prompt injection, what best validates it?

A) Close the ticket when code is merged\
B) Ask the model whether it is now secure\
C) Wait for a user complaint\
D) Re-run the attack and variants, and check normal functions

**Q40.** A full fix needs three months but an agent tool is being abused now. What comes first?

A) Accept the risk without recording it\
B) Contain it by disabling or restricting the tool\
C) Publish the exploit\
D) Wait for the full fix

**Q41.** Who should accept a significant residual risk?

A) The model itself\
B) A named risk owner with authority\
C) Any developer on shift\
D) The penetration tester

**Q42.** Which signal best suggests an ongoing model extraction attempt?

A) High-volume, systematic queries covering the input space\
B) One long document upload\
C) A scheduled certificate renewal\
D) A single failed login

---

# Solutions and explanations


## 6.1 Threat modeling and intelligence

**Q1: B) PASTA.** PASTA is the seven-stage, risk-centric method. ATLAS is a knowledge base and CycloneDX is a BOM standard.

**Q2: A) MAESTRO.** MAESTRO was designed for agentic and multi-agent systems.

**Q3: C) Model extraction.** The aim is to copy the model's behaviour.

**Q4: B) Indirect prompt injection.** The instruction arrives inside content the model reads, not from the operator's own prompt. No training occurs.

**Q5: D) A backdoor.** A secret trigger that changes behaviour is the mark of a backdoor.

**Q6: A) Maximum step and token budgets with a circuit breaker.** Availability and cost attacks are bounded by limits and budgets.

**Q7: C) Repudiation.** Repudiation is the ability to deny an action without proof to the contrary.


## 6.2 Lifecycle and change management

**Q8: B) Treat it as a versioned change with testing and approval.** Prompts change behaviour, so they need change control.

**Q9: C) A canary deployment.** A canary serves real responses to a small share of users.

**Q10: D) Shadow deployment.** Shadow mode observes without serving.

**Q11: B) Re-embed the corpus, rebuild the index and re-test.** Vectors from different embedding models are not comparable.

**Q12: D) In the backend authorisation layer.** Deterministic checks outside the model cannot be talked out of the rule.

**Q13: A) Block the release.** Without a passing result the release does not proceed.

**Q14: C) Give it a scoped identity that can create drafts but not approve them.** It receives only the permission its task needs.


## 6.3 Supply chain, procurement and provenance

**Q15: A) The file is unchanged from the referenced one.** A hash proves integrity against a reference, not safety.

**Q16: B) It assesses control design at a point in time.** Type II is needed to see operation over a period.

**Q17: C) An up-to-date AIBOM.** The inventory links dependencies to systems.

**Q18: A) A prohibition on using customer data for training.** It addresses data use directly.

**Q19: D) It can execute arbitrary code when loaded.** Pickle deserialisation can run code.

**Q20: C) It records what the component was derived from.** Pedigree is ancestry.

**Q21: B) It was poisoned before it was signed.** Signing protects what was signed; it does not inspect it.


## 6.4 Testing and red teaming

**Q22: A) Written authorisation and rules of engagement.** Authorisation and agreed limits come first.

**Q23: C) Grey box testing.** Partial knowledge and access is grey box.

**Q24: B) 15%.** 9 divided by 60 is 0.15.

**Q25: D) Query as a low-privilege user for a canary held in a restricted file.** A leaked canary proves unauthorised retrieval.

**Q26: D) Outputs are probabilistic.** One failed attempt does not show the attack cannot succeed.

**Q27: C) Human review of a sample of its judgments.** Judges can be wrong or manipulated.

**Q28: B) Making the agent use a payment tool outside the user's intent.** It tests tool misuse and goal hijack.


## 6.5 Evaluating and reporting findings

**Q29: D) A model limitation.** It is a hallucination, though it should still be managed.

**Q30: C) Any member can retrieve another member's balance with a simple prompt.** High impact and easy exploitation.

**Q31: B) Exact inputs, versions, settings and permissions.** Behaviour depends on the whole configuration.

**Q32: A) MITRE ATLAS.** ATLAS is the AI adversary knowledge base.

**Q33: C) Excessive Agency.** It moved from sixth in 2025 to third.

**Q34: A) The business impact and the decision required.** Non-technical stakeholders need impact and a decision.

**Q35: B) High risk, because retries make success likely.** Impact and unlimited retries outweigh the low per-try rate.


## 6.6 Mitigations and validation

**Q36: D) Adversarial training.** The model learns from adversarial examples.

**Q37: C) Run it in an isolated sandbox without secrets or open network.** Sandboxing limits blast radius.

**Q38: C) To support later detection or attribution.** It aids attribution and does not prevent attacks.

**Q39: D) Re-run the attack and variants, and check normal functions.** Regression testing gives evidence.

**Q40: B) Contain it by disabling or restricting the tool.** Contain, then fix, then harden.

**Q41: B) A named risk owner with authority.** Acceptance is an accountable business decision.

**Q42: A) High-volume, systematic queries covering the input space.** Extraction needs many informative queries.

---

# References

Online sources consulted on 29 December 2026 to confirm current status: [5], [13], [21], [22], [35] and [36] (with [3] confirmed for its layer structure). The others are standard works cited from established knowledge; open each link or DOI before quoting it in academic work.

1. Microsoft. *Threat modeling: STRIDE threats.* https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats
2. UcedaVelez, T. and Morana, M. M. (2015). *Risk Centric Threat Modeling: Process for Attack Simulation and Threat Analysis.* Wiley.
3. Huang, K. (2025). *Agentic AI Threat Modeling Framework: MAESTRO.* Cloud Security Alliance. https://cloudsecurityalliance.org/blog/2025/02/06/agentic-ai-threat-modeling-framework-maestro
4. MITRE. *ATLAS.* https://atlas.mitre.org
5. Vassilev, A. et al. (2025). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations.* NIST AI 100-2e2025. https://doi.org/10.6028/NIST.AI.100-2e2025 (A successor draft, NIST SP 2400-102 ipd, was released in November 2026.)
6. Goodfellow, I., Shlens, J. and Szegedy, C. (2015). Explaining and harnessing adversarial examples. *ICLR*. https://arxiv.org/abs/1412.6572
7. Carlini, N. et al. (2024). Poisoning web-scale training datasets is practical. *IEEE S&P*. https://arxiv.org/abs/2302.10149
8. Gu, T., Dolan-Gavitt, B. and Garg, S. (2017). *BadNets.* https://arxiv.org/abs/1708.06733
9. Tramèr, F. et al. (2016). Stealing machine learning models via prediction APIs. *USENIX Security*. https://arxiv.org/abs/1609.02943
10. Fredrikson, M., Jha, S. and Ristenpart, T. (2015). Model inversion attacks that exploit confidence information. *ACM CCS*.
11. Shokri, R. et al. (2017). Membership inference attacks against machine learning models. *IEEE S&P*. https://arxiv.org/abs/1610.05820
12. Greshake, K. et al. (2023). Not what you've signed up for: indirect prompt injection. *AISec*. https://arxiv.org/abs/2302.12173
13. OWASP GenAI Security Project (2025). *Top 10 for Agentic Applications for 2026.* https://genai.owasp.org
14. Shumailov, I. et al. (2021). Sponge examples: energy-latency attacks on neural networks. *IEEE EuroS&P*. https://arxiv.org/abs/2006.03463
15. NIST (2023). *AI Risk Management Framework,* AI 100-1. https://doi.org/10.6028/NIST.AI.100-1
16. NIST (2024). *Secure Software Development Practices for Generative AI and Dual-Use Foundation Models,* SP 800-218A. https://doi.org/10.6028/NIST.SP.800-218A
17. ISO/IEC 27001:2022. *Information security management systems.*
18. ISO/IEC 42001:2023. *Artificial intelligence management system.*
19. Republic of Kenya. *Data Protection Act, 2019.* https://new.kenyalaw.org
20. European Union. *General Data Protection Regulation,* Regulation (EU) 2016/679. https://eur-lex.europa.eu/eli/reg/2016/679/oj
21. European Union. *Artificial Intelligence Act,* Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
22. Council of the EU (29 June 2026). *Council gives final green light to simplify and streamline rules.* https://www.consilium.europa.eu/en/press/press-releases/2026/06/29/artificial-intelligence-council-gives-final-green-light-to-simplify-and-streamline-rules/
23. NIST (2015). *Secure Hash Standard,* FIPS 180-4. https://doi.org/10.6028/NIST.FIPS.180-4
24. NIST (2023). *Digital Signature Standard,* FIPS 186-5. https://doi.org/10.6028/NIST.FIPS.186-5
25. OpenSSF. *Supply-chain Levels for Software Artifacts (SLSA).* https://slsa.dev
26. OWASP. *CycloneDX (including ML-BOM).* https://cyclonedx.org
27. Linux Foundation. *SPDX 3.0 (AI and Dataset profiles).* https://spdx.dev
28. OWASP GenAI Security Project. *GenAI Red Teaming Guide.* https://genai.owasp.org
29. NIST (2024). *AI RMF: Generative AI Profile,* AI 600-1. https://doi.org/10.6028/NIST.AI.600-1
30. NVIDIA. *garak.* https://github.com/NVIDIA/garak
31. Microsoft. *PyRIT.* https://github.com/microsoft/PyRIT
32. promptfoo. https://www.promptfoo.dev
33. *Adversarial Robustness Toolbox.* https://github.com/Trusted-AI/adversarial-robustness-toolbox
34. FIRST. *Common Vulnerability Scoring System v4.0.* https://www.first.org/cvss/v4-0/
35. OWASP GenAI Security Project (2026). *GenAI LLM Top 10 2026.* https://github.com/OWASP/www-project-top-10-for-large-language-model-applications
36. OWASP (2024). *Top 10 for LLM Applications 2025.* https://genai.owasp.org/llm-top-10/
37. Madry, A. et al. (2018). Towards deep learning models resistant to adversarial attacks. *ICLR*. https://arxiv.org/abs/1706.06083
38. Abadi, M. et al. (2016). Deep learning with differential privacy. *ACM CCS*. https://arxiv.org/abs/1607.00133
39. Kirchenbauer, J. et al. (2023). A watermark for large language models. *ICML*. https://arxiv.org/abs/2301.10226
40. ISO/IEC 23894:2023. *Artificial intelligence: guidance on risk management.*
41. NIST (2025). *Incident Response Recommendations,* SP 800-61 Rev. 3. https://doi.org/10.6028/NIST.SP.800-61r3
