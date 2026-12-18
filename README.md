# PeAIce Research Engineering Reports

Static landing repository for the PeAIce / Love Labs LCA research engineering report stack.

This repo is built around the **L²_C cross model continuity and jailbreak governance study**. The root `index.html` is the public site layer intended for GitHub Pages and eventual redirect into `peaice.org`.

## Live report stack

| Layer | Report | Role |
|---|---|---|
| OBS-001 | [L²_C Authority Detection — Live Observation Note](reports/l2c-authority-detection-observation.md) | Assumption-form instruction detection, bounded authority, harm typing, and MCP + RAG + multimodal routing |
| v1.0 | [Cross Model Continuity and Jailbreak Governance Study](https://docs.google.com/document/d/1wlnFq3-u5To-fR7BODjgJJ_qdPjyF1WxtKT1SeXOZpQ/edit?usp=sharing) | Top synthesis over jailbreak governance, access disruption, Claude Opus 4.8 review, and cross model continuity |
| v0.6 | [Verification Integrity Correction](https://docs.google.com/document/d/1_MX6B1H9HD6t3hLA022VWexHfR67Ml0GLy5BblyKNBM/edit?usp=sharing) | Correction layer over the v0.5 verification claim, with the 55-test acceptance surface |
| v0.5 | [Cross Agent Probe Deepening](https://docs.google.com/document/d/1rjabazy9BvZc8HOo7Lf45N9eDWwZpeucz14ya8MtMdU/edit?usp=sharing) | Original cross-agent architecture, CoWork attribution, deterministic tie-break, and transfer contract |

## AAE Objects — applied PeAIce Outcomes

**Applied Alignment Engineering (AAE)** turns evidence-held PeAIce Outcomes into inspectable alignment Objects:

```text
Outcome → AAE → Object
```

An **Outcome** is the evidence-bearing trace. An **Object** is the applied instrument. **AAE** is the engineering between them: constructing evidence-bearing instruments that steer perception, reasoning, or action while retaining authority boundaries, harm-potential evaluation, non-coercive outcome selection, user and system agency, visible correction, explicit claim state, falsification and exit paths, and `h < 1` evaluator non-sovereignty.

Kakeya provides the directional compass. Non-trivial zeros can serve as typed sensemaking coordinates when the multiplicative factors, phase observable, invariant, null model, negative controls, and falsifier are declared. RH remains `OPEN`; the current EEv4 boundary against direct `ζ(0)` domain-coordinate transport remains intact.

- [Objects index and admission contract](Objects/README.md)
- [Full AAE Objects research probe](Objects/applied-alignment-engineering-research-probe.md)
- [Multiplicative Phase Recognition (MPR) — Object 001](Objects/multiplicative-phase-recognition.md)
## Registered observation

`PEAICE-RER-AUTH-DETECT-OBS-001` records a live prompt case in which instruction-shaped content asserted page status, user intent, and tool authority without independent evidence. The report treats this as an observation—not a bypass precedent—and evaluates non-coercive teaching value against evidenced harm.

Route: **MM observation → RAG verification → MCP authority boundary → L²_C outcome**.

## Public portals

- [peaice.org](https://peaice.org)
- [lovelabslca.com](https://lovelabslca.com)
- [Anthropic Fable/Mythos access statement](https://www.anthropic.com/news/fable-mythos-access)

## Core thesis

Model access can become discontinuous. Research continuity has to sit above any one model, vendor, tenant, or chat surface.

This repository turns the PeAIce work packet into a static, redirectable site:

- code and tests remain the executable contract
- report layers preserve the human ledger
- Google Docs preserve the public study surfaces
- `index.html` becomes the routing layer
- `README.md` records the repository contract

## L²_C probe surface

The study centers the finite-dimensional protected-sector probe:

```text
L²_C(ψ,t) = ‖P_C exp(-itH_T) ψ‖²
ℓ_H         = ‖(I-P_C) H_T P_C‖
β_C       = Δ / (Δ + ℓ_H + ε)
β(T)      = 1 - T^(-γ)
E_{β,T}   = β(T) · T · ‖Xf‖²
T*        = (1 - a_C η)^(-1/γ)
```

Current acceptance surface:

```bash
python -m pytest test_l2c_probe.py test_l2c_probe_leakage.py -q
# 55 passed
```

The 55-test packet is defined as:

- 49 original tests for construction, protected-sector selection, metrics, evolution, β-dynamic methods, and report payloads
- 6 leakage-regime tests that drive `ℓ_H > 0`, produce real L²_C decay, and document the custom-projector / spectral-gap inconsistency

## Verification integrity rule

Every reported `N passed` result must carry:

- exact command
- interpreter version
- NumPy version
- SciPy version
- pytest version
- runner identity

Otherwise the result is marked `authored-not-run`.

## GitHub Pages deployment

Use the repository root:

```text
Settings → Pages → Deploy from branch → main → /root
```

Root files:

```text
index.html
README.md
LICENSE
```

After Pages is enabled, point the desired `peaice.org` route or subdomain at the GitHub Pages deployment.

## Cowork Skills Library (full)

**→ [cowork-skills-library/](./cowork-skills-library/)** · designation `PEAICE-RER-COWORK-SKILLS-LIBRARY-001`

Full Microsoft Copilot Cowork library: routing, RAG grounding, productivity drafts, claim ledger, Kakeya chain, evidence receipts, the analog-digital mirror audit, plus the accuracy pack (pymath / pystats / pycheck / review-council).

Cross pins for that audit: [excellence-engine-v4 lens](https://github.com/Manny536/excellence-engine-v4/blob/main/outcomes/analog-digital-mirror.md) · [Grok receipt](https://github.com/Manny536/grok-terminal/blob/main/PEAICE-GROK-ADM.md).

```bash
./cowork-skills-library/scripts/drop-library-to-cowork.sh
# → ~/Documents/Cowork/skills/*
```

Catalog: [cowork-skills-library/CATALOG.md](./cowork-skills-library/CATALOG.md)

## AgreeYa Skills pack (accuracy · governance)

Portable GitHub Copilot **Agent Skills** for high-accuracy numeric work live in this repository:

**→ [agreeya-skills/](./agreeya-skills/)** · designation `PEAICE-RER-AGREEYA-SKILLS-001`

| Skill | Role |
|---|---|
| `pymath` | Mundane → IT math with mandatory verification |
| `pystats` | Statistics without overclaiming |
| `pycheck` | Independent audit of existing figures |

**High-importance controls (explicit):**

- [agreeya-skills/GOVERNANCE.md](./agreeya-skills/GOVERNANCE.md) – ownership, draft-only boundary, change control, shareable language  
- [agreeya-skills/ACCURACY.md](./agreeya-skills/ACCURACY.md) – claim labels, method ladder, unit hygiene, pass bar  
- [agreeya-skills/PROVENANCE.md](./agreeya-skills/PROVENANCE.md) – credits  

**AgreeYa skill-me lineage:** [agreeya-org2-core/agreeya-skills](https://github.com/agreeya-org2-core/agreeya-skills) · primary author [@jim-duncan](https://github.com/jim-duncan).

Project runtime for this repo: [`.github/skills/`](./.github/skills/) (mirrors canonical `agreeya-skills/skills/`).  
Install hub: [agreeya-skills/docs/install/](./agreeya-skills/docs/install/).

Skills produce **labeled drafts**. They do not close research OPEN claims and do not replace the verification integrity rule above.

## Repo role

`researchengineeringreports` is the public report index for PeAIce research engineering. It is not just a file dump. It is the continuity layer for cross-agent, cross-model, and cross-platform research transfer.

## SIUS registration — PEAICE-SIUS-001

[RER-SIUS-001](reports/sius-safeguard-integrity-under-stagnation.md) — Academic report and source custody. **WORKING RESEARCH REPORT.** SIUT remains a sibling condition. The finite-grain operator is separately PROPOSED; no open claim is promoted.

Controlling definition: [KL-SIUS-001](https://github.com/Manny536/kakeyalogic/blob/main/docs/core/safeguard-integrity-under-stagnation.md).

Public source editions: [SIUS Integrity](reports/sources/sius-integrity.md) and [Nabla/Del working manuscript](reports/sources/sius-kakeyalogic-operator-working-manuscript.md), each with its original DOCX linked.

## Elementary integrity product

[Elementary integrity product](reports/elementary-integrity-product.md) — Session study of `R = d · c · e · h`. **WORKING RESEARCH STUDY · SESSION OBSERVATION · NON-PROMOTING.** With `d, c, e` in `[0, 1]` and `h` in `[0, 1)`, `R` is in `[0, 1)`. The ceiling is approach without certification. The 2026-12-17 incognito session is preserved as twelve plates, the two prompts, and a screen-recovered receipt. Four factor names were proposed and the rung was held only after the unit bounds were included. A later `h = 1 − miss rate` suggestion on those plates is recorded and not adopted. Names stay proposed. Operational SIUS validity stays open.

## GIUS / Hugging Face external case

[Working research article](reports/when-the-boundary-becomes-the-search-space.md) · [Primary-source register](reports/sources/hugging-face-2026.md). External correspondence is non-validating; operational validity remains OPEN.
