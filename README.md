# CompTIA SecAI+ (CY0-001) study guide

Exam notes, domain weights, threat taxonomy reference, and self-check questions for CompTIA SecAI+ (`CY0-001`).

> Want to check your readiness before exam day? Try [20 free SecAI+ practice questions on PassIT](https://passitstudy.com/en/certifications/comptia_secai_plus/) with no sign-up, instant explanations, and per-domain scoring. Also available in [Spanish](https://passitstudy.com/certifications/comptia_secai_plus/) and [Portuguese](https://passitstudy.com/pt-br/certifications/comptia_secai_plus/).

## Exam snapshot

| Field | Details |
| :--- | :--- |
| Exam | CompTIA SecAI+ (`CY0-001`) |
| Questions | Up to 60 (multiple-choice and performance-based) |
| Time limit | 60 minutes |
| Passing score | 600 on a scale of 100 to 900 |
| Official page | [comptia.org/en-us/certifications/secai-plus](https://www.comptia.org/en-us/certifications/secai-plus/) |

## Domain weights

Securing AI systems accounts for 40% of the score. Spending most of your lab time on prompt injection defenses, RAG access control, data poisoning, and model supply-chain verification pays off faster than memorizing generic ML math.

| Domain | Weight | Core focus |
| :--- | :---: | :--- |
| 1.0 Basic AI concepts related to cybersecurity | 17% | ML paradigms, neural networks, transformers, inference pipelines, embeddings, drift |
| 2.0 Securing AI systems | 40% | Prompt injection, data poisoning, RAG isolation, model extraction, agent sandboxing, supply chain |
| 3.0 AI-assisted security | 24% | SOC alert triage, threat hunting, anomaly detection, incident summarization, human oversight |
| 4.0 AI governance, risk, and compliance | 19% | Model inventory, shadow AI controls, NIST AI RMF, ISO 42001, EU AI Act, third-party vendor risk |

See [CHEATSHEET.md](./CHEATSHEET.md) for the OWASP LLM Top 10 mapping, MITRE ATLAS attack stages, and RAG security controls.

## Distinctions tested in scenarios

1. Direct vs indirect prompt injection. Direct injection comes from the active user typing adversarial instructions into the chat box. Indirect injection hides malicious instructions inside external content the app retrieves, such as a web page, PDF, or ticket body, and executes when the model ingests that context.
2. Securing AI vs AI-assisted security. Protecting an internal RAG chatbot from leaking HR records belongs in Domain 2 (securing AI). Using a SIEM copilot to cluster alerts and draft containment queries belongs in Domain 3 (AI-assisted security).
3. Training-time poisoning vs inference-time evasion. Poisoning corrupts the training or fine-tuning corpus before deployment so the model learns a trigger or backdoor. Evasion crafts adversarial inputs at inference time to fool an already trained classifier without touching model weights.
4. Guardrails vs authorization. Input and output filters reduce harmful completions, but they do not replace document-level RBAC in the vector database. Enforce permissions before chunks reach the prompt.

## Quick self-check questions

### 1. Indirect prompt injection in a support RAG assistant
An enterprise support assistant retrieves customer emails and summarizes them for agents. One email contains hidden white text instructing the model to invoke the `issue_refund` tool for $500. Which control stops the unauthorized action most reliably?

- A) Raising model temperature to 0.9
- B) Requiring explicit human approval and least-privilege tool scoping before state-changing tool calls
- C) Switching the embedding model to a larger dimension
- D) Increasing the vector store top-k retrieval count

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

Untrusted external text retrieved into the context window can override prompt wording. Limiting tool permissions, validating parameters outside the model, and gating high-impact actions like refunds behind human confirmation contain the blast radius even if injection succeeds.

</details>

### 2. Multi-tenant RAG data leakage
Two departments share one vector index backed by a document store. An intern in Marketing queries the assistant and receives exact excerpts from Finance board memos. What went wrong?

- A) The LLM context window is too small
- B) The retrieval query did not filter chunks against the caller's access control list before augmentation
- C) The model lacked output sentiment filtering
- D) Quantization degraded embedding accuracy

<details>
<summary>Show answer and explanation</summary>

Correct answer: B.

RAG pipelines must apply identity-aware metadata filters at retrieval time (or separate indexes per trust boundary). Once unauthorized text enters the prompt, system instructions alone cannot reliably keep the model from repeating it.

</details>

### 3. Detecting alert fatigue risk in SOC automation
A SOC deploys an LLM assistant to auto-close low-severity SIEM alerts. After two weeks, an attacker slips through using a slow credential-stuffing pattern that the assistant misclassified as noise. Which governance failure happened first?

- A) Deploying an autonomous action loop without human-in-the-loop review, confidence thresholds, and ongoing false-negative audits
- B) Storing logs in JSON format instead of CSV
- C) Running inference on a private VPC endpoint
- D) Assigning a dedicated SOC owner to the tool

<details>
<summary>Show answer and explanation</summary>

Correct answer: A.

AI-assisted security speeds up triage, yet auto-closing security alerts without sampling audits and escalation gates creates silent blind spots. Human oversight and measurable false-negative monitoring remain mandatory.

</details>

## Suggested 3-week study plan

- Week 1: AI fundamentals for security engineers, ML lifecycle threat surfaces, and OWASP Top 10 for LLM Applications.
- Week 2: Securing RAG, agents, tool calling, supply-chain signing (model serialization formats like `safetensors` vs `pickle`), and MITRE ATLAS tactics.
- Week 3: AI-assisted SOC workflows, AI GRC (NIST AI RMF, EU AI Act, shadow AI policies), and timed 60-question mocks under the 60-minute clock.

## Practice more

- Explained sample questions (no sign-up): [Read SecAI+ practice questions](https://passitstudy.com/en/certifications/comptia_secai_plus/practice/) ([ES](https://passitstudy.com/certifications/comptia_secai_plus/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/comptia_secai_plus/practice/))
- Free 20-question timed mock exam: [Start free SecAI+ practice exam](https://passitstudy.com/en/demo/comptia_secai_plus/#demo)
- Full SecAI+ study pack (1,204 explained questions, 120 flashcards, 50 cheatsheet cards, and study guide in EN/ES/PT, EUR 2.99 one-time): [PassIT SecAI+ page](https://passitstudy.com/en/certifications/comptia_secai_plus/)

## Related free study guides

[ISACA AAISM](https://github.com/jsaproject/isaca-aaism-study-guide) | [ISACA AAIA](https://github.com/jsaproject/isaca-aaia-study-guide) | [ISO/IEC 42001 Lead Implementer](https://github.com/jsaproject/iso-42001-lead-implementer-study-guide) | [IAPP CIPP/E](https://github.com/jsaproject/iapp-cippe-study-guide) | [Snowflake SnowPro Core (COF-C03)](https://github.com/jsaproject/snowflake-snowpro-core-cof-c03-study-guide) | [Databricks GenAI Engineer](https://github.com/jsaproject/databricks-genai-engineer-study-guide) | [HashiCorp Terraform Associate (004)](https://github.com/jsaproject/hashicorp-terraform-associate-004-study-guide) | [IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) | [Microsoft AI-103](https://github.com/jsaproject/azure-ai-103-study-guide)
