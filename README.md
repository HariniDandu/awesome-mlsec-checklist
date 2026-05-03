# Awesome MLSec Checklist

> A practitioner-focused security checklist for teams building, fine-tuning, and deploying custom ML/LLM models.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Frameworks](https://img.shields.io/badge/Frameworks-OWASP%20%7C%20MITRE%20ATLAS%20%7C%20NIST%20AI%20RMF%20%7C%20Google%20SAIF-orange)
![Stage](https://img.shields.io/badge/Pipeline%20Stages-12-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

---

## What is this?

A stage-by-stage security checklist covering the full ML model pipeline — from raw data ingestion through decommissioning — with actionable controls at each step, cross-referenced to authoritative frameworks and linked to open-source tooling you can use directly.

**Who it's for:** Security engineers, ML platform teams, and red teamers working on custom model pipelines, not just API consumers.

---

## Pipeline Coverage

```
[1] Data Sourcing → [2] Data Prep/Label → [3] Storage/Versioning →
[4] Architecture & Pretrained Components → [5] Training/Fine-tune →
[6] Evaluation & Red-team → [7] Serialization/Packaging →
[8] Deployment/Serving → [9] Inference/Runtime →
[10] Monitoring/IR → [11] Retraining → [12] Decommissioning
```

---

## Frameworks Referenced

| Framework | Purpose |
|---|---|
| [OWASP ML Top 10 (2023)](https://owasp.org/www-project-machine-learning-security-top-10/) | Classic ML attack classes |
| [OWASP LLM Top 10 (2025)](https://genai.owasp.org/llm-top-10/) | Generative-AI-specific risks |
| [MITRE ATLAS](https://atlas.mitre.org/) | Adversarial TTPs for AI systems |
| [NIST AI RMF 1.0 + GenAI Profile](https://www.nist.gov/itl/ai-risk-management-framework) | Governance + risk taxonomy |
| [Google SAIF](https://saif.google/) | Practitioner-grade controls |
| [ENISA Securing ML Algorithms](https://www.enisa.europa.eu/publications/securing-machine-learning-algorithms) | EU control catalog |
| [CSA AI Controls Matrix](https://cloudsecurityalliance.org/research/working-groups/ai-controls) | Cloud + AI control mapping |

---

## How to Use

1. Open [awesome-mlsec-checklist.md](awesome-mlsec-checklist.md)
2. Work through each pipeline stage in the order you build
3. Check off controls as you implement or verify them
4. Use the *Mapped vulnerabilities* block in each section to prioritize by your threat model

You don't have to go linearly — jump to the stage most relevant to your current work.

---

## Contributing

Corrections, new controls, tooling suggestions, and framework mappings are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to contribute.

---

## License

[MIT](LICENSE) — free to use, adapt, and share with attribution.
