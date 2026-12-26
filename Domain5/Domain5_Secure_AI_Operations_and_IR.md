---
title: "Domain 5: Secure AI Operations and Incident Response"
subtitle: "AI Security Pilot Exam: Study Series"
---

# How to use these notes

Each section follows the same pattern: the **idea** in plain words, the **key concepts**, an **example**, and an **exam tip**. Read one section, close the notes, and explain it aloud in two minutes. Then attempt the questions at the end.

**The domain in one line:** *Prepare, watch, detect, manage weaknesses, contain, investigate, recover, learn.*

| Objective | Question it answers |
|:----|:----------|
| 5.1 Foundations and readiness | Are we ready before anything goes wrong? |
| 5.2 Telemetry | Can we see what the AI is doing? |
| 5.3 Detection | Can we tell when something is wrong? |
| 5.4 Vulnerabilities and posture | What is weak, and what do we fix first? |
| 5.5 Response and containment | How do we stop the damage? |
| 5.6 Investigation and forensics | What happened, why, and is it gone? |
| 5.7 Recovery and review | How do we return safely and improve? |

**Running example.** A bank runs **SaidiaBot**, an LLM customer assistant. It uses retrieval-augmented generation (RAG) over policy documents and can call tools: check a balance, raise a ticket and request a refund.

# 5.1 AI SecOps Foundations and Operational Readiness

## The idea

AI SecOps applies security operations to systems whose behaviour depends on **data, models, prompts and tools**, not only on code. Outputs are probabilistic, so the same input may not give the same result. A system can also fail while every server stays healthy.

## Core security principles

| Principle | Meaning | AI example |
|:----|:-----|:------|
| Least privilege (PoLP) | Only the access needed, only for as long as needed | SaidiaBot may *request* a refund but not *approve* it |
| Separation of duties (SoD) | No single person controls a whole critical action | The person who trains a model cannot alone deploy it |
| Defence in depth | Several independent layers | Input filter, access control, output filter and human approval |
| Zero trust | Verify every request; assume breach | Retrieved documents and tool outputs are untrusted |
| Fail safe | Failure leads to the safer state | If the guardrail service is down, block tool actions |
| Accountability | Every action traces to an identity | Each agent has its own identity, never a shared key |

**Excessive agency** is the breach of least privilege most specific to AI. It has three forms: too much *functionality*, too many *permissions* and too much *autonomy*.

## Roles and responsibilities

| Role | Accountable for |
|:-----|:----------|
| Business or system owner | The use case, business risk and risk acceptance |
| Model owner | Model performance, versions, approval, retraining and retirement |
| Data owner | Data classification, lawful use, quality and who may access it |
| Data steward or custodian | Day-to-day data handling and storage |
| Data scientist or ML engineer | Building, training and evaluating the model |
| MLOps or platform team | Pipelines, deployment, infrastructure and rollback |
| SecOps or SOC | Monitoring, detection and incident coordination |
| Privacy, legal and compliance | Notification duties, contracts and regulation |

A **RACI matrix** records who is Responsible, Accountable, Consulted and Informed. There should be only **one** Accountable person per activity.

## Release requirements (go / no-go gates)

A model is released only when agreed, measurable criteria are met.

- **Human override baseline:** how often humans are expected to correct or reverse the AI. A sharp rise suggests the model is failing. A fall to nearly zero may suggest *automation bias*, where reviewers approve without checking.
- **Reject rate threshold:** the acceptable proportion of requests or outputs that are refused or blocked. Too high means over-blocking or an attack in progress. Too low may mean the guardrail has stopped working.
- **Other gates:** accuracy and safety test scores, red-team results, latency and cost limits, a tested rollback path, completed documentation (model card, data sheet) and named sign-off.

Thresholds must be set **before** release, so there is a baseline to compare against.

## Playbooks, runbooks and tabletops

| Item | What it is | Example |
|:----|:---------|:--------|
| Playbook | Strategy for an incident *type*: roles, decisions, escalation | "Suspected data poisoning" |
| Runbook | Exact step-by-step technical procedure | "Roll the fraud model back to the previous version" |
| Tabletop exercise | Discussion-based rehearsal; no live systems touched | "A model file in the registry has an unexpected hash" |

**Sample tabletop: model tampering.** The registry hash for the production model no longer matches the approved hash. Ask: Who is told first? Do we isolate the endpoint? What is the last trusted version? What evidence do we keep? Who speaks to customers? Record the gaps and assign an owner to each.

## Configuration management and drift

- Keep a **baseline** of everything that shapes behaviour: model version and hash, system prompt, temperature and other parameters, guardrail rules, retrieval sources, embedding model, tool permissions and dependencies.
- Manage it as **version-controlled code** with peer review.
- **Automated model updates** need signed artifacts, automated tests, staged rollout (canary or shadow) and automatic rollback.
- **Configuration drift** is the running system differing from the approved baseline. It is detected by comparing the two continuously.
- Do not confuse it with **data drift** (input data changes) or **concept drift** (the relationship between inputs and correct answers changes).
- A supplier can change a hosted model behind the same name. **Pin versions** where possible.

> **Exam tip:** If a question asks what should exist *before* an incident, look for playbooks, baselines, named owners and tested rollback.

# 5.2 Monitor, Log and Collect AI Security Telemetry

## The idea

You cannot investigate what you did not record. AI logging must capture the **conversation, the context and the actions**, while protecting the people in the logs.

## What to collect

| Telemetry | Why it matters |
|:-----|:----------|
| Prompts (user and system) | Reveal injection and jailbreak attempts |
| Completions | Reveal leakage, harmful or manipulated output |
| Retrieved documents and embeddings | Reveal poisoned or unauthorised context |
| Tool calls, parameters and results | Show what the AI actually *did* |
| API traffic | Reveals abuse, scraping and model extraction |
| Identity and session data | Ties activity to a user or agent |
| Model and configuration version | Needed to reproduce behaviour |
| Resource use (tokens, cost, latency, GPU) | Reveals denial of service or "denial of wallet" |
| Guardrail decisions and human overrides | Show whether controls work |

A **correlation ID** should link one user request to its retrieval, model call, tool calls and response.

## SIEM, SOAR and threat intelligence

- **SIEM** collects and correlates events and raises alerts.
- **SOAR** automates the response using playbooks, such as revoking a token or opening a ticket.
- **Threat intelligence** adds outside knowledge: malicious packages, poisoned model files and new jailbreak patterns. **MITRE ATLAS** is the standard knowledge base of attacks on AI systems, and the **OWASP Top 10 for LLM Applications** lists common LLM risks.

*Correlation example:* one blocked prompt is noise. A blocked prompt, then a successful one from the same account, then an unusual refund call is an incident.

## Log integrity and evidence

- Use append-only or **write-once (WORM)** storage.
- Hash or digitally sign logs; chaining hashes exposes deletion.
- Synchronise clocks (NTP) so timelines are accurate.
- Restrict access, and separate log administrators from system administrators.
- Keep a **chain of custody**: who collected the evidence, when, how, and who has held it since.
- Set retention periods to match legal and investigation needs.

## Privacy-preserving telemetry masking

Prompts often contain personal data and secrets.

| Technique | What it does | Reversible? |
|:---|:-------|:---|
| Redaction | Removes the value | No |
| Masking | Hides part, for example \*\*\*\*4417 | No, from the masked copy |
| Tokenisation | Swaps for a token held in a secure vault | Yes, with the vault |
| Pseudonymisation | Replaces identity with a consistent code | Yes, with the key |
| Anonymisation | Removes the ability to identify anyone | No |

Mask **at collection**, before data reaches general log stores. Pseudonymised data is **still personal data**. A consistent token lets analysts follow one user's behaviour without seeing who it is.

## Real-time monitoring

Watch three things: **behaviour** (unsafe outputs, refusal rate), **performance** (accuracy, drift, latency) and **agent actions** (which tools, how often, in what order, with what permissions).

> **Exam tip:** "Log everything in clear text" is almost always wrong. So is "log nothing to protect privacy". The best answer logs enough to investigate, with masking and access control.

# 5.3 Detect Runtime Threats, Misuse and Compromises

## The idea

**Runtime** means while the system is live. Check every stage of the pipeline: input, retrieval, model, output, tools and resources.

## Where threats appear

| Stage | Threat | Signal |
|:---|:------|:------|
| Input | Direct prompt injection, jailbreak | "Ignore previous instructions", encoded text, many retries |
| Retrieval chain | **Indirect** prompt injection, poisoned documents | Instructions hidden inside a document or web page |
| Output | Data leakage, unsafe code or links | Personal data, secrets or unexpected URLs |
| Model | Extraction, inversion, membership inference | Very large numbers of systematic queries |
| Resources | Unbounded consumption | Token or cost spikes, recursive agent loops |

**Direct injection** comes from the user. **Indirect injection** arrives through content the system reads, so the user may be entirely innocent.

## Access and agency misuse

- **Unauthorised identities:** unknown service accounts, stolen API keys, orphaned credentials.
- **Over-privileged agents:** permissions granted but never used.
- **Confused deputy:** an agent uses its own high privilege on behalf of a low-privilege user. Fix this by checking the **user's** authorisation at the tool, not only the agent's.

## Secrets and tool execution anomalies

- Never place passwords or keys in prompts or training data. Keep them in a secrets vault and use short-lived credentials.
- Scan outputs and logs for key patterns; plant **canary tokens** that raise an alert if used.
- Suspect tool calls that are unusual in type, order, volume, destination or time. Examples: a support bot running shell commands, or sending data to an unknown domain.

## Asset and lifecycle integrity

| Asset | Integrity check |
|:----|:----------|
| Training data | Hashes, provenance and lineage records |
| Knowledge base and vector store | Change logs, approval of new documents, source checks |
| Model | Signature and hash verified at load time |
| Pipeline | Protected branches, signed builds, least-privilege runners |

Model files in formats such as Python **pickle** can execute code when loaded. Prefer safer formats such as **safetensors**, and scan third-party models.

## AI-driven security operations

- **UEBA** learns normal behaviour of users and entities (including agents) and flags deviations.
- **Automated triage** scores, groups and enriches alerts to reduce alert fatigue.
- **Threat hunting** is proactive and starts from a hypothesis, for example: "Someone is extracting our model using many low-volume accounts."
- AI that defends can also be attacked or be wrong. Keep **human approval for high-impact actions**.

> **Exam tip:** If a clean user triggers strange behaviour after the bot reads a document, think **indirect prompt injection**.

# 5.4 Manage AI Vulnerabilities and Asset Posture

## The idea

Know what you own, know what is weak, and fix the most harmful first.

## Vulnerability and exposure register

You cannot protect what is not in the inventory. An **AI bill of materials (AI-BOM)** lists models, datasets, libraries and services. The register records:

- asset, version and owner;
- the vulnerability and how it was found;
- exposure (internet-facing or internal);
- impact, likelihood and priority;
- treatment, compensating controls, due date and status.

Unlike classic software flaws, many AI weaknesses (such as susceptibility to jailbreaks) have no CVE number and cannot be fully patched. They still belong in the register.

## Context and consequence prioritisation

A severity score alone is not enough. Ask:

1. Is it being exploited now?
2. Is the asset exposed to untrusted users or content?
3. What can the model or agent reach and do?
4. What happens if it fails: money, safety, rights, reputation?

A **medium** flaw in an internet-facing agent that can move money may outrank a **critical** flaw in an isolated test notebook.

## Patching pipelines, dependencies and open source

- Keep a software bill of materials; scan dependencies continuously.
- Pin versions and verify signatures; use a private, approved repository.
- Watch for **typosquatting** (look-alike package names).
- Test patches in staging, including safety and accuracy tests, because an update can change model behaviour.

## Legacy models

When a model cannot be patched or replaced yet, use **compensating controls**: network isolation, fewer users, no tool access, strict input and output filtering, human review, extra monitoring, and a **documented risk acceptance with an expiry date** and retirement plan.

## Continuous review and posture metrics

| Metric | What it shows |
|:------|:---------|
| Mean time to detect (MTTD) | How fast problems are noticed |
| Mean time to respond or remediate (MTTR) | How fast they are handled |
| Percentage of AI assets inventoried with an owner | Coverage and accountability |
| Vulnerabilities past their due date | Patch discipline |
| Percentage of models with verified signatures | Supply-chain integrity |
| Red-team attack success rate | Resistance to abuse |

> **Exam tip:** Choose the answer that considers **context and consequence**, not the highest score alone.

# 5.5 Respond to and Contain AI Security Incidents

## Incident response life cycle

A common model is **Preparation; Detection and Analysis; Containment, Eradication and Recovery; Post-Incident Activity** (NIST SP 800-61 Revision 2). Revision 3 (2025) maps incident response onto the functions of the NIST Cybersecurity Framework 2.0. For the exam, remember the order: **confirm, contain, preserve, eradicate, recover, learn.** Protecting human life and safety always comes first.

## AI triage taxonomy

| Category | What happens | Main property harmed | First containment idea |
|:---|:------|:---|:-----|
| Prompt injection | Crafted text overrides intended instructions | Integrity | Disable risky tools; block the source |
| Jailbreaking | Safety rules are bypassed | Integrity, safety | Tighten filters; limit the account |
| Data poisoning | Training or retrieval data is corrupted | Integrity | Freeze ingestion; quarantine data |
| Model tampering | Weights or configuration are altered | Integrity | Roll back to a signed version |
| Model theft or extraction | Model is copied or imitated | Confidentiality | Revoke keys; rate limit |
| Sensitive data disclosure | Model reveals private data | Confidentiality | Filter outputs; restrict the source |
| Resource abuse | Excessive consumption | Availability | Quotas and rate limits |
| Rogue agent action | Agent acts outside its scope | Integrity, safety | Terminate agent; revoke credentials |

*Prompt injection targets the application's instructions. Jailbreaking targets the model's safety restrictions.* They often overlap.

**Severity** depends on impact, scope, data sensitivity, reversibility and whether the attack is continuing.

## Escalation paths

| Team | Brings |
|:---|:-----|
| SecOps | Coordination, containment, evidence |
| MLOps | Rollback, pipeline and endpoint control |
| Data science | Model behaviour analysis and retraining |
| Legal and privacy | Notification duties and privilege |
| Compliance | Regulatory reporting |
| Communications | Customers, staff and media |
| Business owner | Risk decisions and business impact |

In Kenya, the **Data Protection Act, 2019** generally requires a data controller to notify the Data Commissioner within **72 hours** of becoming aware of a personal data breach that poses a real risk of harm. The EU's GDPR also uses a 72-hour rule, with its own risk test.

## Containment actions

| Action | Use when |
|:----|:--------|
| Rate limiting | Extraction or resource abuse |
| Block or suspend account or key | The source is known |
| Disable a tool or set read-only | An agent's actions are the danger |
| Require human approval | Service must continue with care |
| Endpoint isolation | The model or host is compromised |
| Model rollback | The current model is untrusted |
| Pipeline suspension | Poisoned data or a bad build could spread |
| Agent termination | The agent is acting harmfully and cannot be constrained |

Pick the action that **stops the harm with the least disruption**, but never let convenience outweigh safety.

## Preserve artifacts

**Capture before you change**, where it is safe to do so:

- model weights, version and hash;
- system prompts, parameters and guardrail rules;
- dataset and vector-store snapshots;
- agent memory and state;
- logs of prompts, outputs, retrievals and tool calls;
- container images, pipeline records and dependency list.

Volatile evidence (memory, active sessions) goes first. Hash everything and record the chain of custody.

> **Exam tip:** Deleting the poisoned data or retraining immediately destroys evidence. **Contain and preserve before eradicating.** If harm is ongoing, contain first.

# 5.6 Investigate, Eradicate and Perform Forensics

## Kill chain reconstruction

Work backwards from the impact to the first entry point.

*SaidiaBot example:*

1. **Access:** an attacker uploads a supplier document containing hidden instructions.
2. **Ingestion:** the document enters the knowledge base without review.
3. **Trigger:** a genuine customer asks a related question and it is retrieved.
4. **Execution:** the model follows the hidden instruction and calls the refund tool.
5. **Impact:** money goes to the attacker's account.

Each arrow is a place where a control should have stopped the attack.

## Root cause analysis and timeline

- The **symptom** is "a wrong refund". The **root cause** may be "unreviewed documents enter a knowledge base connected to a financial tool".
- Use the **5 Whys** or a fishbone diagram.
- Build a timeline from synchronised logs, showing first compromise, detection, containment and recovery.
- **Reproduce** the behaviour in an isolated sandbox with the same model, prompt, parameters and data. Because outputs vary, run it several times.

## Attribution

Attribution links activity to an actor using infrastructure, accounts, tools and **TTPs**. It is hard: IP addresses can be hidden and false flags planted. State a **confidence level**. Attribution must not delay containment.

## Eradication

| Cause | Eradication |
|:----|:---------|
| Poisoned training data | Sanitise the data, then retrain from a clean checkpoint |
| Poisoned knowledge base | Remove documents **and their embeddings**; re-index |
| Tampered model | Replace with a verified, signed copy |
| Vulnerable library | Patch and rebuild |
| Stolen credentials | Revoke and rotate |
| Excessive agency | Reduce permissions; add approvals |
| Persisted bad instructions | Clear agent memory and caches |

## Safety regression testing

Before returning to production, show that:

- the original attack and its variations now fail;
- safety, bias and jailbreak tests still pass;
- accuracy and performance meet the baseline;
- the fix has not caused over-blocking;
- a named person approves the release.

Then reintroduce gradually (shadow, canary, full) with extra monitoring. Add the attack to the permanent test suite.

> **Exam tip:** "The patch is installed" is not proof. Look for **testing before reintroduction**.

# 5.7 Recovery, Business Continuity and Post-Incident Review

## Recovery strategies

| Strategy | Notes |
|:-----|:----------|
| Trusted model rollback | Return to the last version known to be clean, which may not be the latest |
| Clean checkpoint restoration | Restore a checkpoint from before the contamination, then retrain |
| Vector-store recovery | Restore a clean snapshot or rebuild from verified sources |
| Fallback | Rules-based system, smaller model or human handling |

## Circuit breakers and kill switches

- A **circuit breaker** trips **automatically** when a threshold is crossed (error rate, cost, number of refunds) and may restore service after checks.
- A **kill switch** is a deliberate, decisive **shutdown** of a model, agent or function.
- Both must work **independently of the AI** they control. An agent must never be able to disable its own switch. Test them regularly.

## BC, DR and dependency mapping

- **Business continuity (BC):** keep essential business functions running.
- **Disaster recovery (DR):** restore the technology.
- **RTO:** the longest acceptable downtime. **RPO:** the largest acceptable data loss, measured in time.
- A **business impact analysis** identifies what is critical.
- **Dependency mapping** covers model providers, APIs, vector stores, GPUs, identity services, data feeds and tools. Look for **single points of failure**.

## Post-incident review

Hold it soon after recovery and keep it **blameless**. Ask what happened, what worked, what failed and what will change. Give each action an owner and a date. Update playbooks, detection rules, the vulnerability register and the **TTP register**.

## Secure decommissioning and disposal

- Revoke identities, keys and endpoints.
- Archive what law or investigation requires; securely destroy the rest.
- Cover **copies**: backups, checkpoints, fine-tuned children, embeddings, caches and logs.
- **Cryptographic erasure** destroys the keys so encrypted data becomes unreadable.
- **Machine unlearning** tries to remove the influence of particular data without full retraining. It is difficult to verify; retraining without the data gives stronger assurance.
- Record a certificate or log of disposal and update the inventory.

> **Exam tip:** Deleting a record from the source database does **not** remove it from embeddings or from a trained model.

# One-page revision

**Memory aid: "Ready, See, Spot, Rank, Stop, Solve, Restore"** (5.1 to 5.7).

| Do not confuse | Difference |
|:-----|:----------|
| Playbook and runbook | Strategy and decisions, versus exact steps |
| Configuration, data and concept drift | Settings change, inputs change, correct answers change |
| SIEM and SOAR | Correlate and alert, versus automate response |
| Direct and indirect injection | From the user, versus from content the AI reads |
| Containment and eradication | Stop the spread, versus remove the cause |
| Circuit breaker and kill switch | Automatic threshold trip, versus deliberate shutdown |
| BC and DR | Keep the business running, versus restore the technology |
| RTO and RPO | Time to restore, versus data you can afford to lose |

**ISC2 lens.** When two answers both work, prefer the one that follows the Code of Ethics canons in order: protect society and the common good; act honourably, honestly and legally; give diligent and competent service; advance the profession. Honest reporting beats hiding an incident.

# Practice questions

Answer all 35 before checking the solutions. Choose the **best** answer.

## 5.1 Foundations

**Q1.** A data scientist can train a model, approve it and deploy it alone. Which principle is most clearly violated?\
A. Defence in depth\
B. Separation of duties\
C. Fail safe\
D. Data minimisation

**Q2.** Who is normally accountable for deciding who may use a training dataset, and for what?\
A. SOC analyst\
B. MLOps engineer\
C. Model end user\
D. Data owner

**Q3.** Human overrides of an AI loan recommender fall from 12% to almost 0% with no model change. What should be checked first?\
A. Whether reviewers are approving without real scrutiny\
B. Whether the GPU has been upgraded\
C. Whether the model can now be left unmonitored\
D. Whether logging can be reduced

**Q4.** Which is a runbook rather than a playbook?\
A. A policy on acceptable AI use\
B. A list of who decides during a poisoning incident\
C. Exact commands to roll a model back to the previous version\
D. A summary of the organisation's risk appetite

**Q5.** The production system prompt differs from the approved version in the repository. This is:\
A. Concept drift\
B. Configuration drift\
C. Data drift\
D. Model inversion

## 5.2 Telemetry

**Q6.** Which log best shows what an AI agent actually did?\
A. User satisfaction scores\
B. GPU temperature\
C. Model training loss\
D. Tool calls with parameters and results

**Q7.** Analysts must follow one user's behaviour across sessions without seeing their identity. What is best?\
A. Consistent pseudonymisation with a protected key\
B. Full redaction of all identifiers\
C. Clear-text logging with a confidentiality notice\
D. A different random value for every request

**Q8.** Which control best shows that logs have not been altered?\
A. Larger storage\
B. Shared administrator account\
C. Hash chaining on write-once storage\
D. Daily log summarisation

**Q9.** Which tool mainly automates response actions such as revoking a token?\
A. SIEM\
B. SOAR\
C. AI-BOM\
D. Vector database

**Q10.** Prompts may contain national ID numbers. When should masking ideally occur?\
A. After one year\
B. Only when an auditor asks\
C. After analysts have reviewed the raw data\
D. At or before ingestion into the log store

## 5.3 Detection

**Q11.** A bot summarises a web page and then emails internal data to a stranger. The user asked only for a summary. This is most likely:\
A. Indirect prompt injection\
B. Membership inference\
C. Concept drift\
D. Direct jailbreak by the user

**Q12.** Thousands of systematic queries probe a model's decision boundary. What is the main concern?\
A. Data masking failure\
B. Configuration drift\
C. Model extraction\
D. Log tampering

**Q13.** A junior user gets an agent to read HR files using the agent's own high privileges. The best fix is to:\
A. Lengthen the system prompt\
B. Check the requesting user's authorisation at the tool\
C. Increase the model's temperature\
D. Hide the file names

**Q14.** Which is a threat hunting activity?\
A. Waiting for a SIEM alert\
B. Closing duplicate tickets\
C. Renewing a licence\
D. Testing a hypothesis that low-volume accounts are jointly extracting a model

**Q15.** Why verify a model's signature at load time?\
A. To detect unauthorised modification\
B. To improve accuracy\
C. To reduce token cost\
D. To remove bias

## 5.4 Vulnerabilities and posture

**Q16.** Which should be fixed first?\
A. Critical flaw in an offline test notebook with no real data\
B. Low flaw in a retired system\
C. Medium flaw, being actively exploited, in a public agent that can make payments\
D. High flaw in a library that is installed nowhere

**Q17.** A legacy model cannot be replaced for six months. What is the best action?\
A. Ignore it until replacement\
B. Restrict use, add compensating controls and record time-limited risk acceptance\
C. Remove it from the inventory\
D. Give it more tools to improve performance

**Q18.** A developer installs a look-alike package name by mistake. This risk is called:\
A. Typosquatting\
B. Jailbreaking\
C. Model inversion\
D. Tokenisation

**Q19.** Which metric measures how quickly problems are noticed?\
A. RPO\
B. MTTR\
C. Reject rate\
D. MTTD

**Q20.** Why retest behaviour after patching an AI dependency?\
A. Patches always improve accuracy\
B. To reset the risk register\
C. A change may alter model or guardrail behaviour\
D. Testing replaces the need for monitoring

## 5.5 Response and containment

**Q21.** A poisoned data feed is still flowing into automated retraining. What should happen first?\
A. Write the final report\
B. Suspend the pipeline and quarantine the data, keeping a copy\
C. Delete all datasets\
D. Publicly name the attacker

**Q22.** An agent is issuing unauthorised payments right now. What is the best immediate action?\
A. Stop the agent's payment capability and revoke its credentials\
B. Retrain the model\
C. Schedule a tabletop exercise\
D. Wait to complete root cause analysis

**Q23.** Under Kenya's Data Protection Act, 2019, a controller generally notifies the Data Commissioner of a qualifying breach within:\
A. 24 hours\
B. 7 days\
C. 30 days\
D. 72 hours

**Q24.** Which artifact set is most useful before rebuilding a compromised model service?\
A. Marketing materials and price list\
B. Only the latest source code\
C. Weights, configuration, dataset snapshots and logs, all hashed\
D. A screenshot of the dashboard

**Q25.** A user persuades a chatbot to ignore its safety rules through role play. This is best classed as:\
A. Model theft\
B. Jailbreaking\
C. Data poisoning\
D. Configuration drift

## 5.6 Investigation and eradication

**Q26.** Poisoned documents were deleted from the source folder, but the bot still repeats them. The most likely reason is:\
A. Their embeddings or cached copies remain\
B. The SIEM is offline\
C. The model has a new signature\
D. The rate limit is too low

**Q27.** What is the root cause in an incident where an unreviewed document triggered a refund?\
A. The customer asked a question\
B. The refund amount was large\
C. Untrusted content could reach a financial tool without review or approval\
D. The incident happened at night

**Q28.** Which statement on attribution is most appropriate?\
A. An IP address proves identity\
B. State findings with a confidence level based on several pieces of evidence\
C. Delay containment until the actor is known\
D. Attribution is always impossible

**Q29.** Before a fixed model returns to production, the team should:\
A. Restore full traffic at once\
B. Disable monitoring to reduce noise\
C. Rely on the vendor's assurance\
D. Run safety regression tests, including the original attack and variations

**Q30.** To reconstruct an accurate timeline across systems, which is most important?\
A. Synchronised clocks and correlation IDs\
B. A larger model\
C. Longer system prompts\
D. More dashboards

## 5.7 Recovery and review

**Q31.** Which model should be restored after tampering?\
A. The newest file in the registry\
B. The fastest model\
C. The last version verified as clean\
D. Any model from a public hub

**Q32.** A control automatically stops refunds when more than 50 occur in a minute. It is a:\
A. Tabletop\
B. Circuit breaker\
C. Vulnerability register\
D. Data steward

**Q33.** An organisation can afford to lose at most one hour of vector-store updates. This is the:\
A. RPO\
B. RTO\
C. MTTD\
D. SLA penalty

**Q34.** The main purpose of a blameless post-incident review is to:\
A. Identify someone to discipline\
B. Close the ticket quickly\
C. Avoid documenting failures\
D. Improve controls and processes through honest discussion

**Q35.** A person's data must be removed from a trained model. Which gives the strongest assurance?\
A. Deleting the source row only\
B. Masking the logs\
C. Retraining without that data\
D. Adding "do not mention this person" to the system prompt

## Scenario question (short answer)

SaidiaBot begins approving refunds to one account after a new document is added to its knowledge base. Write your actions under: **triage, containment, preservation, eradication, recovery and lessons learned**.

# Solutions

| Q | Answer | Why |
|:--|:--|:-----------|
| 1 | B | One person controls the whole critical process. |
| 2 | D | The data owner is accountable for classification and permitted use. |
| 3 | A | Near-zero overrides can signal automation bias. |
| 4 | C | A runbook gives exact technical steps. |
| 5 | B | Running settings differ from the approved baseline. |
| 6 | D | Tool logs record real actions, not just words. |
| 7 | A | Consistency allows correlation while identity stays protected. |
| 8 | C | Chaining reveals change; write-once storage resists it. |
| 9 | B | SOAR orchestrates and automates response. |
| 10 | D | Early masking limits how far personal data spreads. |
| 11 | A | The instruction came from content the bot read. |
| 12 | C | Systematic probing can be used to copy a model. |
| 13 | B | This closes the confused deputy problem. |
| 14 | D | Hunting is proactive and hypothesis-led. |
| 15 | A | A failed signature check reveals tampering. |
| 16 | C | Exploitation, exposure and consequence outweigh the label. |
| 17 | B | Manage the risk openly until retirement. |
| 18 | A | Attackers publish names that resemble trusted ones. |
| 19 | D | MTTD is mean time to detect. |
| 20 | C | AI behaviour can change with its components. |
| 21 | B | Stop the spread and keep evidence. |
| 22 | A | Stop ongoing harm first. |
| 23 | D | The Act sets a 72-hour period for controllers. |
| 24 | C | These allow reproduction and analysis. |
| 25 | B | Safety restrictions are being bypassed. |
| 26 | A | Derived copies persist until removed or re-indexed. |
| 27 | C | It names the control weakness that allowed the harm. |
| 28 | B | Attribution is evidential and uncertain. |
| 29 | D | Prove the fix works and nothing else broke. |
| 30 | A | They order and link events reliably. |
| 31 | C | The newest version may be the tampered one. |
| 32 | B | It trips automatically at a threshold. |
| 33 | A | RPO is the tolerable data loss in time. |
| 34 | D | People speak openly when the aim is learning. |
| 35 | C | The data never influences the retrained model, provided no inherited weights saw it. |

## Model answer to the scenario

- **Triage:** suspected indirect prompt injection through a poisoned knowledge base, with continuing financial impact. High severity. Call SecOps, MLOps, the business owner, fraud, legal and privacy.
- **Containment:** disable the refund tool or require human approval; block the receiving account through the fraud team; freeze document ingestion; quarantine the document.
- **Preservation:** snapshot the vector store, document, system prompt, model version, permissions and logs; hash them and start the chain of custody.
- **Eradication:** remove the document and its embeddings; clear caches and memory; find other suspicious documents; require review of uploads; reduce the agent's privilege.
- **Recovery:** run safety regression tests; reintroduce through a canary release with refund limits, a circuit breaker and extra monitoring.
- **Lessons learned:** assess notification duties (start this early, not at the end); hold a blameless review; update the playbook, detection rules, test suite, vulnerability register and TTP register.

# Scoring guide

| Score out of 35 | Next step |
|:---|:----------|
| 30 or more | Ready. Revise only the ones you missed. |
| 24 to 29 | Reread the weak sections and retry tomorrow. |
| Below 24 | Study two objectives a day and explain each aloud. |

This score guide is a study aid, not the official pass mark. The questions are original practice items, not real exam questions.
