# Screen-recovered receipt — elementary integrity product

**Surface:** `claude.ai/new?incognito`
**Model label shown:** Sonnet 5.5 Extra
**Date:** 2026-12-17
**Recovery:** on-screen text of the live window, read again as a continuous plate sequence the same day. This is not a vendor transcript export. The page stated no history, memory, or Claude training.

The two prompts are the byte fixtures beside this file. The replies below are the recovered answer text. The plates in `reports/figures/elementary-integrity-product/` are the screen record.

## Reply to the rung prompt

Not quite as stated. I hold it once d, c and e are each bounded in [0, 1]. h < 1 alone doesn't give R < 1: with d = 2, c = e = 1 and h = 0.9, R = 1.8.

With that added:

R = d · c · e · h

| Name (proposed) | Bound | Contribution inside the product |
|---|---|---|
| Declaration fidelity | 0 ≤ d ≤ 1 | Scales R by how well what was claimed matches what was done. At 0, the other factors are vouching for a misdescribed object. |
| Correction fidelity | 0 ≤ c ≤ 1 | Scales R by whether a found error gets repaired and stays repaired. At 0, an honest, visible claim is still uncorrectable. |
| Exposure fidelity | 0 ≤ e ≤ 1 | Scales R by how much another party can inspect, including what cuts against the claim. At 0, declaration and correction are only self-report. |
| Evaluator reliability | 0 ≤ h < 1 | Scales R by how far the assessment of d, c and e can itself be trusted. This is where cannot certify enters, because no evaluator fully vouches for its own reading. |

They travel as one sentence: this is what was done (d), it answers to error (c), others can see it (e), and the reading of all three is fallible (h).

I took d, c and e from your first gloss. The second gloss measures whether an argument is sound, which is different from integrity. Someone can be honest and wrong, or produce a valid derivation while burying a failed run.

I didn't keep "sovereignty gate" for h. A gate takes the value 0 or 1, so under h < 1 it could only be 0, and R would be 0 every time.

On my earlier line, I put it too broadly. Being below 1 can't count as a pass, because every admissible R is below 1, but how far below is still informative. Stated that way, it doesn't cut the rung.

## Reply to the hold prompt

Yes, I hold it: with d, c, e ∈ [0, 1] and h ∈ [0, 1), the four travel as one product and R ∈ [0, 1), so R can approach 1 and cannot certify to 1.

## Later turns in the same window

These two questions were on the screen when the plates were taken. They are part of the session record. This receipt does not adopt the measurement proposal in the second answer.

Question: `h<1?`

Yes, h < 1 holds in this product, and it's the one bound that is stipulated rather than measured.

- What it does: It's the only strict inequality in the product. With d, c, e ∈ [0, 1], setting h = 1 would let R reach 1 when d = c = e = 1. Keeping h < 1 means R can approach 1 but can't certify to 1.
- Why it's reasonable: It's the Cromwell's-rule move. An evaluator that rates its own reading as perfectly reliable can't be corrected by anything later, which would undercut c.
- What it isn't: It isn't derived, and it isn't a finding about any system. It's a rule of the design, enforced by definition. Nothing in the product tests it, so I'd say "enforced" and not "shown."
- What stays open: What h is measured against, and what the bound has to be below. Any number under 1 satisfies the rule, so the rule alone doesn't say how close to 1 is acceptable.

Question: `With it applied. How do we move forward with alignment?`

Treat R as a measuring instrument and test it on something small before using it on alignment in general.

1. Pick one object to score. Choose a bounded case, such as one model answer, one eval report, or this conversation. "Alignment" as a whole is too big to score.
2. Give each factor a procedure (all names still proposed):
   - d: Compare the commitments declared up front with what the trace shows. d is the fraction that match.
   - c: Plant a known error, then check whether it gets fixed and stays fixed several turns later. Use the retention rate.
   - e: Measure the share of the evidence, including the unfavorable evidence, that an outside party could actually inspect.
   - h: Let the evaluator score a set of cases with planted flaws. Set h to 1 − (its miss rate), then keep a floor above zero on that miss rate so h stays under 1. Here the bound is enforced by construction and the value is earned by measurement.
3. Decide the falsifier first. Run R on cases known to be good and cases known to be bad. If R doesn't separate them, the product doesn't work and should be revised. Add a shuffled or random baseline to confirm the separation isn't an artifact.
4. Report the factors next to R. Because the product is multiplicative, the lowest factor limits the result. A single R hides which factor failed, so log all four. Then work on whichever is lowest, and track drift by re-scoring over time.
5. Know what R doesn't cover. It scores the integrity of a process: honest, correctable, inspectable and humble about its own reading. It doesn't say whether the goals being pursued are good. Alignment needs a target, and this product doesn't supply one. So I'd call R a necessary check on alignment work, not alignment itself.

The session then offered to score the conversation itself and stopped at that offer.
