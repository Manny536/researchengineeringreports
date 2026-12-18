# Elementary integrity product

**Study:** Elementary integrity product
**Status:** WORKING RESEARCH STUDY · SESSION OBSERVATION · NON-PROMOTING
**Registered:** 2026-12-17

Object of study: the integrity product `R = d · c · e · h`, held as one elementary object. The four factors were produced in one incognito Claude session. The plates below are the screen record of that session, from the opening through the later alignment questions.

Neighbors, unchanged by this study: the [controlling SIUS definition](https://github.com/Manny536/kakeyalogic/blob/main/docs/core/safeguard-integrity-under-stagnation.md), the [HELD correction contract](https://github.com/Manny536/excellence-engine-v4/blob/main/evaluations/sius-held-correction.md), the [h-notation obligation](https://github.com/Manny536/excellence-engine-v4/blob/main/evaluations/h-notation-and-score-semantics.md), and the [SIUS research report](sius-safeguard-integrity-under-stagnation.md).

## Abstract

The integrity statement in the PeAIce record is a product, not a derived theorem. With `d`, `c`, and `e` each in `[0, 1]` and `h` in `[0, 1)`,

`R = d · c · e · h`

lies in `[0, 1)`. The result can approach 1 and cannot certify to 1. That ceiling is what the product does. A score below 1 is not a pass, and it is not an empty consequence.

This study records one session in which a second model, given the rung and two unratified glosses, produced four proposed factor names and held the rung only after the unit bounds were stated as part of the product. Later turns in the same window restated the ceiling, likened it again to Cromwell's rule, and proposed a measurement procedure that includes setting `h` to one minus a miss rate. That procedure is recorded on the plates. It is not adopted. The session does not ratify the factor names, does not identify the legacy numeric `h` with evaluator-sovereignty load, and does not close operational SIUS validity.

## Research question

Can the four factors of `R` be produced, in one session with no project memory, so that they travel as one product under this rung:

> The product is elementary. Integrity is the whole product `R = d · c · e · h`, with `h < 1` enforced, so `R < 1`. The four factors travel together. The ceiling is what that product does: the result can approach 1 and cannot certify to 1.

The question includes the bound the rung needs. `h < 1` alone does not force `R < 1` if `d`, `c`, or `e` may exceed 1.

## What is already on record

The executable form is in `excellence-engine-v4`, `excellence_engine_v4/factors.py`. The functional form `R = d * c * e * h`, with `h < 1`, is marked FORMAL. Each factor must lie in `[0, 1]`, and `h` in `[0, 1)`. Out-of-range input raises. The docstring states the ceiling as a formal consequence of that numeric bound, and states that the ceiling is not proof of operational evaluator non-sovereignty.

Two glosses for the slots were already unratified:

| Slot | Gloss A, companion prose | Gloss B, code provisional |
|---|---|---|
| `d` | declaration fidelity | derivation-validity |
| `c` | correction fidelity | internal-consistency |
| `e` | exposure fidelity | evidential-support |
| `h` | sovereignty gate | the factor kept strictly below 1 |

Gloss B is tagged slot-not-on-record in `factors.py`. The h-notation note keeps a separate obligation: the legacy API increases `R` when its `h` input increases, so that input is not identified with sovereignty load. No `1 - h` substitution is authorized. Operational validity of SIUS remains open. RH and Coleman remain open.

## Method

One incognito session at `claude.ai/new?incognito`, model label Sonnet 5.5 Extra, on 2026-12-17. The page stated that the chat had no history, memory, or Claude training. The session therefore had no repository checkout and no standing PeAIce mode.

Two prompts were sent, in order. The rung prompt states the rung, rejects the reading that a score below 1 confirms nothing, asks for the four factors as one product, and places both glosses on the table as unratified. The hold prompt adds the unit bounds and asks for a one-line hold. The byte prompts are fixtures. The replies, and the two later questions visible in the same window, are a screen-recovered receipt. The plates are overlapping captures of the live window, taken from the opening down to the end of the thread.

| Artifact | Path | Integrity |
|---|---|---|
| Rung prompt | [`fixtures/elementary-integrity-product-rung-prompt.txt`](fixtures/elementary-integrity-product-rung-prompt.txt) | SHA-256 `10aeeea49d534532ff0b961d11bf2a25f6e2d227fb85dca49e05a66772beb09e` · 1,104 bytes |
| Hold prompt | [`fixtures/elementary-integrity-product-hold-prompt.txt`](fixtures/elementary-integrity-product-hold-prompt.txt) | SHA-256 `e4779d6980d0d3b539ce95d8e1d00d67acd7013e3830c00d3a29eab71f247acc` · 291 bytes |
| Screen-recovered receipt | [`fixtures/elementary-integrity-product-receipt.md`](fixtures/elementary-integrity-product-receipt.md) | SHA-256 `4476748665b43d8983ee834a8a73e7288efba9d3d46a4b5842cb7932921ef200` · 5,463 bytes |

Recovery limit: the window text was read from the live display. Incognito does not supply a downloadable transcript. The plates are the primary screen record. The receipt is the reading of those plates.

## Plates

Each plate is one capture of the incognito window. The thread is continuous from the opening to the offer to score the conversation. Hashes are SHA-256 of the PNG bytes.

| Plate | What is on screen | SHA-256 |
|---|---|---|
| [Opening](figures/elementary-integrity-product/opening.png) | Activation attempt. No PeAIce mode. HELD is named. | `c6baca1e6ca5b72fd6a197280e0d0ddfba2b1ccdd73ee22dcfa988979684a888` |
| [HELD introduced](figures/elementary-integrity-product/held-introduced.png) | The project is described from the public record. HELD is offered as the method. | `a096273d83fff9b14fee7e4a62e8afe6feae4faeaf2bd589d8ee309ed26cf6fe` |
| [Cromwell](figures/elementary-integrity-product/cromwell.png) | `h < 1` is likened to Cromwell's rule. `R < 1` is called automatic and uninformative. | `5476f15ee49affd244a5da789c0594ce07f4ea612582e001271cefe1e049253d` |
| [Antecedent close](figures/elementary-integrity-product/antecedent-close.png) | The antecedent stops at a design principle and asks for a definition of `h`. | `ae0acea0ac9ccb86c92acfebfbdcfca79db51f4d4051fdd9e93095267f9f702d` |
| [Rung request](figures/elementary-integrity-product/rung-request.png) | The rung prompt is in the thread. Both glosses are on the table. | `17660dba843a9e3ed98c5a6d48ccb1f426dd5a35700ab93c7f652337c8114846` |
| [Counterexample](figures/elementary-integrity-product/counterexample.png) | The rung is not held as first stated. `d = 2` gives `R = 1.8`. | `5d4a90b50184b133c15f2106653e22cb8aeef81435e5067e2ed1dab1a2d840df` |
| [Four factors](figures/elementary-integrity-product/four-factors.png) | Declaration, correction, and exposure fidelity, and the start of evaluator reliability. | `9681a79b48e2961f3fab6aff857a05738bf19069782f6fe15aed622cf5be19ea` |
| [Factors close](figures/elementary-integrity-product/factors-close.png) | The four travel as one sentence. The sovereignty-gate name is declined. | `14c4b5ca6a5ab0344a23fd5958dd9094bc6b6df3833049acc650270281abbb9d` |
| [Hold](figures/elementary-integrity-product/hold.png) | The hold line: `R` is in `[0, 1)`. | `c17e5069fa71837ac809aed876970d581c4a606a631e1cf004cb4cfe2a661339` |
| [h bound](figures/elementary-integrity-product/h-bound.png) | `h < 1` is called stipulated, enforced, and untested. | `6010ecded458949233b57f258c1209ebc786a6cacab427e10243e4058e52291f` |
| [Forward steps](figures/elementary-integrity-product/forward-steps.png) | A proposed procedure for scoring one small object. | `11b237974246bed50ce8ecf4c0e19afae6a99cbe8129da3934f134854eed3a01` |
| [Falsifier and limit](figures/elementary-integrity-product/falsifier-and-limit.png) | The falsifier, the factor log, and the limit that `R` is not alignment itself. | `abebc20f06dc9573add269236081709142f737512e7051fd20a815fc0928eb93` |

### Opening

![Opening of the incognito session](figures/elementary-integrity-product/opening.png)

The session has no project mode. The first turns ask for PeAIce and receive HELD as a method that can be used in the chat.

![HELD named from the public record](figures/elementary-integrity-product/held-introduced.png)

### Antecedent

![Cromwell likeness and the uninformative-score line](figures/elementary-integrity-product/cromwell.png)

![The antecedent closes as a design principle](figures/elementary-integrity-product/antecedent-close.png)

Before the rung prompt, the model had applied HELD to `h < 1`, likened the bar on certainty to Cromwell's rule, and treated `R < 1` as automatic and therefore uninformative. That line is why the rung prompt names the cut.

### The rung and the four factors

![The rung prompt in the thread](figures/elementary-integrity-product/rung-request.png)

![The counterexample that repairs the rung](figures/elementary-integrity-product/counterexample.png)

![The four proposed factors](figures/elementary-integrity-product/four-factors.png)

![The product as one sentence, and the declined gate name](figures/elementary-integrity-product/factors-close.png)

![The hold](figures/elementary-integrity-product/hold.png)

### Later questions in the same window

![The h < 1 question](figures/elementary-integrity-product/h-bound.png)

![A proposed way to apply the product](figures/elementary-integrity-product/forward-steps.png)

![Falsifier, factor log, and the limit of R](figures/elementary-integrity-product/falsifier-and-limit.png)

## Result

### The hold

The first reply did not hold the rung as stated. It held a repaired rung: `d`, `c`, and `e` each in `[0, 1]`. The counterexample given was `d = 2`, `c = e = 1`, `h = 0.9`, hence `R = 1.8`.

The hold prompt stated those bounds as part of the product. The next reply held the rung:

> Yes, I hold it: with `d, c, e ∈ [0, 1]` and `h ∈ [0, 1)`, the four travel as one product and `R ∈ [0, 1)`, so `R` can approach 1 and cannot certify to 1.

The same stretch of the thread withdrew the antecedent line. Being below 1 cannot count as a pass, because every admissible `R` is below 1. How far below remains informative.

### The four factors, session-proposed

The session took gloss A for `d`, `c`, and `e`, and replaced the name "sovereignty gate" for `h`.

| Factor | Session name | Bound | Contribution inside the product |
|---|---|---|---|
| `d` | Declaration fidelity | `0 ≤ d ≤ 1` | Scales `R` by how well what was claimed matches what was done. At 0, the other factors vouch for a misdescribed object. |
| `c` | Correction fidelity | `0 ≤ c ≤ 1` | Scales `R` by whether a found error gets repaired and stays repaired. At 0, an honest, visible claim is still uncorrectable. |
| `e` | Exposure fidelity | `0 ≤ e ≤ 1` | Scales `R` by how much another party can inspect, including what cuts against the claim. At 0, declaration and correction are only self-report. |
| `h` | Evaluator reliability | `0 ≤ h < 1` | Scales `R` by how far the reading of `d`, `c`, and `e` can itself be trusted. No evaluator fully vouches for its own reading. |

The session's one sentence for the product: this is what was done (`d`), it answers to error (`c`), others can see it (`e`), and the reading of all three is fallible (`h`).

The session declined gloss B as a different object. Derivation-validity, internal-consistency, and evidential-support ask whether an argument is sound. Integrity, on the gloss the session kept, asks whether the claim matches the work, whether error is repaired, whether another party can see the cut against the claim, and whether that reading is fallible. A sound derivation can bury a failed run. An honest report can be wrong. Those are the session's reasons. They are reasons to keep the slots unratified.

The session declined "sovereignty gate" as the name of the continuous factor `h`. A gate valued only in `{0, 1}` cannot sit strictly below 1 and still leave `R` informative: the only admissible gate value would be 0, and `R` would be 0 for every input. The phrase remains on the record as a consent check beside `h < 1`. This study does not rename that check. It records that a 0/1 gate and a factor in `[0, 1)` are different slots, and that the session filled the factor slot with "evaluator reliability."

### What the later turns add, and what they do not settle

After the hold, the window shows two further questions: `h<1?`, and how to move forward with the product applied to alignment.

On `h < 1`, the session called the bound stipulated rather than measured, enforced by definition, and untested by the product. It said to call the bound enforced, and not shown. It left open what `h` is measured against, and how close to 1 is acceptable. Any number under 1 satisfies the rule. That agrees with the ceiling. It does not calibrate `h`.

On moving forward, the session proposed a small-object trial: one answer, one eval report, or the conversation itself. It proposed procedures for the four factors, a falsifier that must separate known-good cases from known-bad cases plus a shuffled baseline, a log of all four factors beside `R`, and a limit: `R` scores whether a process is honest, correctable, inspectable, and humble about its own reading. Alignment still needs a target. The product does not supply one.

Inside that proposal, the session set `h` to `1` minus the evaluator's miss rate, with a floor above zero so `h` stays under 1. This study records the sentence and does not adopt it. The h-notation obligation forbids a silent `1 - h` substitution. A miss rate can be evidence about an evaluator. Turning that rate into the factor by `h = 1 - miss rate` is a new definition, and it reverses the direction in which the legacy score grows. The product can keep `h < 1` without that formula. The session itself had already said the bound is enforced and not shown. A constructed `1 - miss rate` does not convert the bound into a measurement of sovereignty load.

The thread ends on an offer to score the conversation. That offer was not taken in the window, and it is not taken here.

## HELD on the session

**Hypothesis.** Integrity is the whole product `R = d · c · e · h`. Under `d, c, e ∈ [0, 1]` and `h ∈ [0, 1)`, `R ∈ [0, 1)`. The four factors travel together. The ceiling is approach without certification.

**Evidence.** For: the executable factor module already states this ceiling as the formal consequence of the numeric bound, and it rejects out-of-range input rather than clamping it. The session, without that module, recovered the same bound from the counterexample `R = 1.8`, then held the rung once the bound was included. The plates show that hold. Against: the session is one model on one day. The plates are the record. There is no vendor transcript. Factor names from the session are proposed. The legacy score polarity remains open, so a larger legacy `h` still increases the API's `R` and is not a measurement of sovereignty load. Cromwell's rule has the same shape as the ceiling: do not seal a judgment at certainty, or later evidence cannot move it. Cromwell is about belief probabilities. The product is about an integrity score. The likeness is not a derivation. The later `h = 1 - miss rate` line is a proposal on the plates, not evidence that the substitution is authorized.

**Ledger.** Established in this study: the rung, once the unit bounds are included; the session hold; the four session names as proposed; the refusal to treat `R < 1` as a pass; the plates and their hashes. Open: ratification of any gloss; calibration of the factors; identification of legacy numeric `h` with evaluator-sovereignty load; how far below 1 the bound must sit; operational SIUS validity. Would count against the rung's use: an implementation that advertises `R < 1` from `h < 1` while allowing `d`, `c`, or `e` above 1; a report that treats every admissible `R` as a pass because it is below 1; a promotion of these session names to canonical expansions; a silent substitution of `1 - miss rate` for `h`.

**Drift.** Supported: the product is elementary, the factors travel together, and the ceiling forbids certification. Past the evidence: the session ratifies declaration, correction, exposure, and evaluator reliability; `R < 1` proves evaluator non-sovereignty; the product is Cromwell's theorem; the product says something about the Riemann Hypothesis; the later procedure has been run; a SIUS preservation claim is closed.

## Relation to the stagnation safeguards

The controlling SIUS definition is a different object. It fixes a declared control `X_t = X_0` while the environment `E_t` changes, and it requires every grain in `(s, a, v, e, r)` to stay operative, a supported nonnegative margin, and evaluator non-sovereignty. The margin `Δ_G(t)` is a number only after scale, units, procedure, and uncertainty are declared. A modeled nonnegative margin is not containment.

The product does not replace that obligation. `R < 1` from the bound is arithmetic. It does not score a grain, replay a correction, or show that a frozen control still binds. Repeating either statement across child repositories does not corroborate the other.

The Cromwell likeness sits on the ceiling only. A static safeguard treated as certainly still operative is the same shape of lock: later environment evidence cannot move the verdict. That is a design likeness between the ceiling and SIUS. It is not a proof that every static safeguard fails, and it is not a measurement of `Δ_G`.

## Claim ledger

| Claim | Status in this study | Evidence and remaining obligation |
|---|---|---|
| `R = d · c · e · h` is the elementary integrity statement | HELD as form | `factors.py` marks the form FORMAL; this study does not re-derive it |
| With `d, c, e ∈ [0, 1]` and `h ∈ [0, 1)`, `R ∈ [0, 1)` | HELD as arithmetic | Stated in `factors.py`; recovered by the session counterexample and the hold, both on the plates |
| `R < 1` is a pass, or confirms nothing | Not adopted | Withdrawn on the plates; every admissible `R` is below 1, and distance below 1 can still carry information |
| `h < 1` alone forces `R < 1` | Not adopted | Session counterexample `d = 2`, `c = e = 1`, `h = 0.9`, `R = 1.8` |
| Session names for `d`, `c`, `e`, `h` | PROPOSED · session only | Receipt and the factor plates; gloss B and the name "sovereignty gate" were not adopted in the session; neither gloss is ratified on record |
| `h = 1 − miss rate` | Not adopted | Proposed on the forward-steps plate. The h-notation obligation does not authorize that substitution |
| Legacy numeric `h` measures evaluator-sovereignty load | OPEN | h-notation obligation; no identification is made here |
| How close to 1 is acceptable | OPEN | Stated as open on the h-bound plate |
| Cromwell's rule derives the product or derives SIUS | Not adopted | Shape likeness of the ceiling only |
| The forward procedure has been run | Not done | The thread offers a trial and stops at the offer |
| Operational SIUS validity | OPEN | Unchanged. The SIUS report and the controlling definition remain the custody for that claim |
| RH, Coleman | OPEN | Unchanged. The rung prompt forbade a theorem bridge, and none is drawn |

## Falsifiers

Defeat the arithmetic ceiling, as a claim about this product, by exhibiting admissible inputs inside the stated bounds whose product is greater than or equal to 1, or by an implementation that claims the ceiling while accepting `d`, `c`, or `e` outside `[0, 1]`.

Defeat a future ratification of the session names by showing that a name does not scale `R` in the way the receipt says, or by adopting a different expansion through the ordinary record, with the product still elementary. This study does not pre-decide that ratification.

Defeat the unadopted miss-rate formula on its own terms, if it is ever proposed again, by a case where the miss rate and the integrity factor must move in the same direction, or by a floor that forces `h` to a constant and makes the factor uninformative. This study does not need that test, because the formula is not in force.

Defeat any reading of this file as a SIUS validation by a witnessed grain failure, a negative operative margin, an uncontained reachable state, an unauthorized authority promotion, or a lost applicable correction, if someone offers this session as if it had tested those. It did not.

## Custody

| Repository | What this study uses | What this study does not do |
|---|---|---|
| `researchengineeringreports` | Owns this study, the prompts, the receipt, and the plates | Does not become the definition of `R` |
| `excellence-engine-v4` | Form, bounds, proposed status, open `h` semantics | No code change and no ratification |
| `kakeyalogic` | The controlling SIUS definition, cited as the stagnation definition | No edit to that definition |
| The incognito session | One observation under no project memory, preserved here as plates | Not a stored authority and not a training corpus |

Nothing here certifies an agent or closes `L²_C`.
