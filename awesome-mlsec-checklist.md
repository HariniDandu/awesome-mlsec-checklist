# Awesome MLSec Checklist — Custom Model Pipeline

> **Audience:** Security engineers, ML platform teams, red teamers
> **Scope:** Building, training, fine-tuning, and deploying **custom** ML/LLM models
---

## Table of Contents

- [Frameworks Referenced](#frameworks-referenced-read-these-once)
- [Pipeline at a Glance](#pipeline-at-a-glance)
- [1. Data Sourcing & Ingestion](#1-data-sourcing--ingestion)
- [2. Data Preparation & Labeling](#2-data-preparation--labeling)
- [3. Data Storage & Versioning](#3-data-storage--versioning)
- [4. Model Architecture & Pretrained Component Selection](#4-model-architecture--pretrained-component-selection)
- [5. Training & Fine-tuning](#5-training--fine-tuning)
- [6. Evaluation & Red-teaming](#6-evaluation--red-teaming)
- [7. Model Serialization & Packaging](#7-model-serialization--packaging)
- [8. Deployment & Serving Infrastructure](#8-deployment--serving-infrastructure)
- [9. Inference & Runtime](#9-inference--runtime)
- [10. Monitoring, Logging & Incident Response](#10-monitoring-logging--incident-response)
- [11. Retraining & Model Updates](#11-retraining--model-updates)
- [12. Decommissioning](#12-decommissioning)
- [Cross-cutting Controls](#cross-cutting-controls)
- [Further Reading](#further-reading)

---

## Frameworks Referenced (read these once)

| Framework | Purpose | Link |
|---|---|---|
| OWASP ML Top 10 (2023) | Classic ML attack classes | https://owasp.org/www-project-machine-learning-security-top-10/ |
| OWASP LLM Top 10 (2025) | Generative-AI-specific risks | https://genai.owasp.org/llm-top-10/ |
| MITRE ATLAS | Adversarial TTPs for AI systems | https://atlas.mitre.org/ |
| NIST AI RMF 1.0 + GenAI Profile | Governance + risk taxonomy | https://www.nist.gov/itl/ai-risk-management-framework |
| Google SAIF | Practitioner-grade controls | https://saif.google/ |
| ENISA Securing ML Algorithms | EU control catalog | https://www.enisa.europa.eu/publications/securing-machine-learning-algorithms |
| CSA AI Controls Matrix | Cloud + AI control mapping | https://cloudsecurityalliance.org/research/working-groups/ai-controls |

---

## Pipeline at a Glance

```
[1] Data Sourcing → [2] Data Prep/Label → [3] Storage/Versioning →
[4] Architecture & Pretrained Components → [5] Training/Fine-tune →
[6] Evaluation & Red-team → [7] Serialization/Packaging →
[8] Deployment/Serving → [9] Inference/Runtime →
[10] Monitoring/IR → [11] Retraining → [12] Decommissioning
```

---

## 1. Data Sourcing & Ingestion

- [ ] Inventory every data source (origin, license, integrity hash, last-pulled timestamp).
- [ ] Verify provenance for third-party / scraped / open datasets (signed manifests, checksum allowlist).
- [ ] PII / sensitive-data scan **before** ingestion (e.g. `presidio`, `scrubadub`).
- [ ] Quarantine + sandbox new sources; never ingest directly into the training bucket.
- [ ] Rate-limit and authenticate ingestion APIs to prevent unauthorized contributions.
- [ ] Reject samples from untrusted contributors without dual review (esp. for human-feedback / RLHF data).

**Mapped vulnerabilities**
- OWASP ML02:2023 Data Poisoning Attack → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML02_2023-Data_Poisoning_Attack
- OWASP LLM04:2025 Data and Model Poisoning → https://genai.owasp.org/llmrisk/llm042025-data-and-model-poisoning/
- MITRE ATLAS T0020 Poison Training Data → https://atlas.mitre.org/techniques/AML.T0020
- NIST AI 100-2 E2023 (Adversarial ML taxonomy) → https://csrc.nist.gov/pubs/ai/100/2/e2023/final

**Tooling**
- `presidio` (PII): https://github.com/microsoft/presidio
- `garak` data leakage probes: https://github.com/NVIDIA/garak

---

## 2. Data Preparation & Labeling

- [ ] Sign and version every transformation script (DVC / lakeFS / git-lfs commit hash).
- [ ] Run preprocessing in an isolated, network-restricted job with no outbound egress.
- [ ] Validate schemas + statistical bounds (label distribution, outlier ratio) and alert on drift.
- [ ] Sanitize text inputs against indirect prompt injection vectors **before** they enter training corpora (HTML, hidden Unicode, zero-width chars).
- [ ] Multi-annotator agreement / canary samples to detect malicious labelers.
- [ ] Strip secrets and credentials from training text (regex + entropy + ML-based detectors).

**Mapped vulnerabilities**
- OWASP ML02:2023 Data Poisoning (label flipping subtype)
- OWASP LLM02:2025 Sensitive Information Disclosure → https://genai.owasp.org/llmrisk/llm022025-sensitive-information-disclosure/
- MITRE ATLAS T0019 Publish Poisoned Data → https://atlas.mitre.org/techniques/AML.T0019

**Tooling**
- `gitleaks`: https://github.com/gitleaks/gitleaks
- `cleanlab` (label noise / poisoning detection): https://github.com/cleanlab/cleanlab

---

## 3. Data Storage & Versioning

- [ ] Encrypt at rest (KMS-managed keys) and in transit (TLS ≥ 1.2).
- [ ] Bucket-level deny-by-default IAM; separate read/write/delete roles.
- [ ] Immutable / object-lock retention on canonical training snapshots.
- [ ] Audit log every read of sensitive splits; alert on bulk download.
- [ ] Dataset signing (sigstore / in-toto) so training jobs verify before consuming.

**Mapped vulnerabilities**
- OWASP ML07:2023 Transfer Learning Attack (compromised stored artifacts) → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML07_2023-Transfer_Learning_Attack
- MITRE ATLAS T0010 ML Supply Chain Compromise → https://atlas.mitre.org/techniques/AML.T0010

**Tooling**
- `in-toto` attestations: https://in-toto.io/
- `sigstore`: https://www.sigstore.dev/

---

## 4. Model Architecture & Pretrained Component Selection

- [ ] Vet every base model / checkpoint: source, license, signed hash, scan results.
- [ ] Scan downloaded weights for malicious code (pickle exec, embedded payloads).
- [ ] Prefer `safetensors` over `pickle`/`.bin`/`.pt` for distribution.
- [ ] Pin exact framework + CUDA + tokenizer versions; lock with hash manifest.
- [ ] Threat-model architectural choices (e.g. tool-calling, retrieval, agentic loops) before coding.

**Mapped vulnerabilities**
- OWASP ML06:2023 AI Supply Chain Attacks → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML06_2023-AI_Supply_Chain_Attacks
- OWASP LLM03:2025 Supply Chain → https://genai.owasp.org/llmrisk/llm032025-supply-chain/
- MITRE ATLAS T0010 / T0018 (Backdoor ML Model) → https://atlas.mitre.org/techniques/AML.T0018
- Hugging Face `pickle` RCE precedent → https://huntr.com/bounties/disclose/?target=https://github.com/huggingface/transformers

**Tooling**
- `modelscan`: https://github.com/protectai/modelscan
- `picklescan`: https://github.com/mmaitre314/picklescan
- `safetensors`: https://github.com/huggingface/safetensors

---

## 5. Training & Fine-tuning

- [ ] Run training in hardened, ephemeral compute (no SSH, no persistent volumes outside artifact store).
- [ ] Egress-restricted: training nodes can only reach the dataset bucket + artifact registry.
- [ ] Differential privacy / gradient clipping where membership-inference risk is high.
- [ ] Backdoor / trigger detection on intermediate checkpoints (activation clustering, spectral signatures).
- [ ] Reproducible training (seed, container digest, config hash) emitted as SLSA provenance.
- [ ] Separate human-feedback / preference datasets; review for reward-hacking before RLHF.

**Mapped vulnerabilities**
- OWASP ML10:2023 Model Poisoning → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML10_2023-Model_Poisoning
- OWASP ML04:2023 Membership Inference Attack → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML04_2023-Membership_Inference_Attack
- MITRE ATLAS T0018 Backdoor ML Model
- BadNets (Gu et al.) → https://arxiv.org/abs/1708.06733

**Tooling**
- Adversarial Robustness Toolbox (ART): https://github.com/Trusted-AI/adversarial-robustness-toolbox
- SLSA framework: https://slsa.dev/

---

## 6. Evaluation & Red-teaming

- [ ] Standard accuracy/perf metrics **plus** robustness metrics (clean vs. adversarial accuracy).
- [ ] Automated adversarial test suite (FGSM/PGD for vision, TextAttack/garak for NLP/LLM).
- [ ] Bias / fairness eval on protected attributes; block release on regression.
- [ ] LLM red-team: prompt injection, jailbreak, data exfiltration, tool misuse, CBRN refusal.
- [ ] Capability evals for dangerous uplift (cyber, bio) before any external release.
- [ ] Sign the eval report; attach to model card + provenance.

**Mapped vulnerabilities**
- OWASP ML01:2023 Input Manipulation Attack (Evasion) → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML01_2023-Input_Manipulation_Attack
- OWASP LLM01:2025 Prompt Injection → https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- OWASP LLM07:2025 System Prompt Leakage → https://genai.owasp.org/llmrisk/llm072025-system-prompt-leakage/
- MITRE ATLAS T0043 Craft Adversarial Data → https://atlas.mitre.org/techniques/AML.T0043

**Tooling**
- `garak` (LLM vuln scanner): https://github.com/NVIDIA/garak
- `TextAttack`: https://github.com/QData/TextAttack
- `PyRIT` (Microsoft): https://github.com/Azure/PyRIT
- `Counterfit`: https://github.com/Azure/counterfit
- HELM evals: https://crfm.stanford.edu/helm/

---

## 7. Model Serialization & Packaging

- [ ] **Default to `safetensors`.** No raw `pickle` / `joblib` artifacts cross trust boundaries.
- [ ] Sign artifacts (cosign / sigstore); registries reject unsigned uploads.
- [ ] Generate ML-BOM (CycloneDX ML-BOM) listing datasets, base models, libs, hashes.
- [ ] Store model + tokenizer + config as one signed bundle; mismatched versions = build fail.
- [ ] Container image scanned (Trivy/Grype) and minimized (distroless / chiseled).

**Mapped vulnerabilities**
- OWASP ML06:2023 AI Supply Chain Attacks
- OWASP LLM03:2025 Supply Chain
- CWE-502 Deserialization of Untrusted Data → https://cwe.mitre.org/data/definitions/502.html

**Tooling**
- `cosign`: https://github.com/sigstore/cosign
- CycloneDX ML-BOM: https://cyclonedx.org/capabilities/mlbom/
- `trivy`: https://github.com/aquasecurity/trivy

---

## 8. Deployment & Serving Infrastructure

- [ ] AuthN + AuthZ on every inference endpoint; per-tenant quotas.
- [ ] Strict input size + content-type limits; reject malformed/oversized payloads early.
- [ ] Network isolation: model server cannot reach the internet unless explicitly required.
- [ ] Secrets via short-lived workload identity, never baked into images or weights.
- [ ] Rate limiting + token-budget controls (LLM cost-DoS).
- [ ] Output filtering layer (PII redaction, toxicity, secret leakage) **before** response leaves trust boundary.
- [ ] For agents/tool-use: principle-of-least-privilege per tool, human-in-loop on destructive actions.

**Mapped vulnerabilities**
- OWASP ML05:2023 Model Theft → https://owasp.org/www-project-machine-learning-security-top-10/docs/ML05_2023-Model_Theft
- OWASP LLM05:2025 Improper Output Handling → https://genai.owasp.org/llmrisk/llm052025-improper-output-handling/
- OWASP LLM06:2025 Excessive Agency → https://genai.owasp.org/llmrisk/llm062025-excessive-agency/
- OWASP LLM10:2025 Unbounded Consumption → https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/

**Tooling**
- `llm-guard`: https://github.com/protectai/llm-guard
- `NeMo Guardrails`: https://github.com/NVIDIA/NeMo-Guardrails
- `Rebuff`: https://github.com/protectai/rebuff

---

## 9. Inference & Runtime

- [ ] Treat all model output as untrusted; sanitize before rendering, executing, or passing to other systems.
- [ ] Validate tool-call arguments against a strict schema before execution.
- [ ] Detect and block prompt injection in retrieved context (RAG documents are an injection vector).
- [ ] Per-request canary tokens to detect system-prompt exfiltration.
- [ ] Adversarial-input detection (perplexity, embedding distance) on high-risk endpoints.
- [ ] Cap recursion / agent step counts; circuit-break on tool-loop runaway.

**Mapped vulnerabilities**
- OWASP LLM01:2025 Prompt Injection (direct + indirect)
- OWASP LLM05:2025 Improper Output Handling
- OWASP LLM08:2025 Vector & Embedding Weaknesses → https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/
- MITRE ATLAS T0051 LLM Prompt Injection → https://atlas.mitre.org/techniques/AML.T0051
- MITRE ATLAS T0054 LLM Jailbreak → https://atlas.mitre.org/techniques/AML.T0054

---

## 10. Monitoring, Logging & Incident Response

- [ ] Log every prompt, response, tool call, and identity, with PII-aware redaction.
- [ ] Alert on: anomalous query rate (extraction), repeated refusals (jailbreak probing), output-distribution drift, embedding-space outliers.
- [ ] Watermarking / fingerprinting on outputs where stolen-output detection matters.
- [ ] Predefined IR runbook for: model exfiltration, training-data leak, prompt-injection breach, poisoned-update rollback.
- [ ] Bug bounty / vulnerability disclosure program covering AI-specific issues.

**Mapped vulnerabilities**
- OWASP ML05:2023 Model Theft (extraction queries)
- OWASP LLM09:2025 Misinformation → https://genai.owasp.org/llmrisk/llm092025-misinformation/
- MITRE ATLAS T0024 Exfiltration via ML Inference API → https://atlas.mitre.org/techniques/AML.T0024

**Tooling**
- `huntr.com` (AI/ML bug bounty): https://huntr.com/
- AI Incident Database: https://incidentdatabase.ai/

---

## 11. Retraining & Model Updates

- [ ] Treat production telemetry as **untrusted** input; re-run #1 and #2 controls before it touches a training set.
- [ ] Diff datasets between versions; flag unexpected additions/removals.
- [ ] A/B + shadow deploy with rollback gates on safety regressions, not just accuracy.
- [ ] Re-run full red-team suite on each release; block on new high-severity findings.
- [ ] Sign and version every release; immutable history of which dataset → which weights → which deployment.

**Mapped vulnerabilities**
- OWASP LLM04:2025 Data and Model Poisoning (feedback-loop subtype)
- MITRE ATLAS T0020 Poison Training Data

---

## 12. Decommissioning

- [ ] Cryptographically delete weights, datasets, and embeddings on retirement.
- [ ] Revoke signing keys, API keys, service accounts.
- [ ] Preserve provenance records for the legally required retention period.
- [ ] Notify downstream consumers; publish deprecation + migration guidance.

---

## Cross-cutting Controls

- **Threat model the system, not just the model.** STRIDE + MITRE ATLAS overlay.
- **Identity everywhere.** Workload identity for jobs, scoped tokens for endpoints.
- **Secure-by-default templates.** Platform team ships hardened pipeline templates; teams opt out, not in.
- **Continuous evaluation.** Security regression tests run on every PR to model code, dataset config, and prompt templates.

---

## Further Reading

- Anthropic Responsible Scaling Policy: https://www.anthropic.com/rsp
- Google SAIF Risk Map: https://saif.google/secure-ai-framework/risks
- Microsoft AI Security Risk Assessment: https://learn.microsoft.com/en-us/security/ai-red-team/
- BIML Architectural Risk Analysis of ML Systems: https://berryvilleiml.com/results/
- AVID AI Vulnerability Database: https://avidml.org/
- Awesome ML Security: https://github.com/jiep/offensive-ai-compilation
- Awesome LLM Security: https://github.com/corca-ai/awesome-llm-security

---