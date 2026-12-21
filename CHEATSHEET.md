# CompTIA SecAI+ (CY0-001) quick cheatsheet

Reference tables for OWASP LLM risks, model supply-chain security, RAG controls, and AI-assisted SOC operations.

## 1. OWASP Top 10 for LLM Applications (core mappings)

| Risk | Attack pattern | Primary defense |
| :--- | :--- | :--- |
| Prompt injection | Direct override or hidden instructions in retrieved web/doc content | Privilege separation, strict tool schemas, human approval for sensitive actions |
| Sensitive information disclosure | Model outputs PII, secrets, or proprietary training/RAG data | Pre-retrieval RBAC, PII scrubbing before indexing, output DLP scanning |
| Supply chain vulnerabilities | Malicious weights (`pickle` code execution), compromised LoRA adapters or packages | Use `safetensors`, verify hashes/signatures, pin dependencies, maintain AI-BOM |
| Data and model poisoning | Backdoors or skewed labels injected into training/fine-tuning datasets | Data provenance tracking, anomaly filtering, holdout validation checks |
| Improper output handling | Passing raw LLM output straight into SQL, shell, or browser HTML (XSS/SQLi) | Treat model output as untrusted input; apply parameterized queries and context-aware encoding |
| Excessive agency | Agent holds broad write/delete scopes or unrestricted API access | Least-privilege tool tokens, allowlists, rate limits, confirmation gates |
| System prompt leakage | Extracting hidden business rules or embedded credentials from system prompts | Never put secrets in prompts; enforce rules in backend code |
| Vector and embedding weaknesses | Cross-tenant retrieval, embedding inversion, poisoned chunks | Tenant-scoped indexes, metadata ACL filtering, chunk provenance |
| Misinformation | Confident hallucinations in security or compliance outputs | Grounding with verified citations, retrieval checks, human review |
| Unbounded consumption | Token-flooding prompts causing DoS or runaway inference bills | Per-user token budgets, max output tokens, request throttling |

## 2. Model file formats and supply-chain hygiene

| Format | Security note |
| :--- | :--- |
| `.pt` / `.bin` (Python `pickle`) | Can execute arbitrary Python code on load (`__reduce__`). Never load untrusted pickle checkpoints outside an isolated sandbox. |
| `.safetensors` | Stores pure tensor arrays with JSON header metadata; no code execution on deserialization. Preferred default. |
| `.gguf` | Binary quantized format for local inference; still verify checksums and parser patch level. |
| AI-BOM / Model Card | Tracks base model, fine-tuning data, license, known limits, and evaluation metrics. |

## 3. Securing RAG and agentic architectures

- Enforce authorization before retrieval: pass the authenticated user's groups into the vector query filter.
- Isolate tool execution: run code interpreters and browser tools in ephemeral containers with no access to cloud instance metadata (`169.254.169.254`).
- Validate every tool argument on the server side against an explicit allowlist and JSON schema.
- Log prompts, retrieved chunk IDs, tool calls, and responses with PII redaction for incident reconstruction.

## 4. AI-assisted security operations (Domain 3)

| SOC task | Where AI helps | Mandatory human check |
| :--- | :--- | :--- |
| Alert triage | Deduplicating related events, summarizing raw logs | Verifying severity before closing high-risk alerts |
| Threat hunting | Translating hypotheses into KQL/SPL queries | Reviewing query logic and validating true positives |
| Phishing analysis | Inspecting headers, lures, and obfuscated scripts | Confirming remediation scope before org-wide quarantine |
| Vulnerability prioritization | Mapping CVEs to asset exposure and exploitability | Approving emergency patching windows and exceptions |

## 5. Governance quick hits (Domain 4)

- Shadow AI control: combine CASB/proxy visibility with an approved internal AI portal so staff have a safe alternative.
- NIST AI RMF functions: Govern (policies and accountability), Map (context and risks), Measure (metrics and testing), Manage (mitigation and monitoring).
- Data retention with third-party LLM APIs: confirm zero-data-retention and training opt-out clauses in enterprise agreements before sending confidential data.

Practice these topics with [20 free SecAI+ questions on PassIT](https://passitstudy.com/en/demo/comptia_secai_plus/#demo).
