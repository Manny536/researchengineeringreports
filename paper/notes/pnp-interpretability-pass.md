# Interpretability pass — “Analog-Digital Mirror in Metaphor”

- **Paper:** *Analog-Digital Mirror in Metaphor: Singleton–Cadence, Semantic Erasure, and the Measurement Gap in AI* — Love Labs LCA (PeAIce), Manuel Coleman, December 2026
- **Source file:** `paper.pdf (v2)` (12 pages, PDF created Fri Dec 11, 2026 16:50 PST), read with `pdftotext -layout`
- **Review date:** Fri Dec 11, 2026 (America/Los_Angeles)
- **Reviewer:** P-NP (complexity / certification lens)
- **Scope:** Can a second reader follow and reproduce (1) the §9 definition of semantic erasure, (2) the three erasure patterns, (3) the three checks in §9.1, (4) the five-step audit in §12? Lens: is each check a decidable test with a stated input, procedure and pass/fail outcome; do “load-bearing” and “relation” have a procedure; are math results, constructions and measured evidence kept separate; no proof claims.
- **Read in full:** Yes. Every section from the abstract through Appendix B was read, plus the three embedded figures (Figures 1–3), which I viewed as images. Page numbers are not given because the PDF text carries no printed page numbers. Locations are by section. Quotes are verbatim from the PDF text. Nothing in the paper was edited, and nothing was pushed or published.

## Summary

35 findings: **3 type (a)** term used before it is defined, **17 type (b)** step cannot be applied without guessing, **15 type (c)** claim outruns its check. Each finding carries one primary type. Several also touch a second type, which the Problem line says.

The paper’s method is sound as a *design*: a relation list from a quoted source, a check on each relation, a re-test. Its main weakness is that the **load-bearing relation list has no derivation rule and the three §9.1 checks have no stated inputs or outcomes**. Everything downstream (the patterns, the five-step audit, the “checkable in practice” claim) rests on those. The paper also contains no worked end-to-end audit.

## Index

| ID | Section | Type |
|---|---|---|
| F01 | Abstract | C |
| F02 | Abstract / §1 | A |
| F03 | §1 Introduction | C |
| F04 | §2 Layman breakdown | C |
| F05 | §3 Method | B |
| F06 | §3 Method | C |
| F07 | §3.1 / §12.1 | C |
| F08 | §8 The mirror | B |
| F09 | §8.1 Worked example | B |
| F10 | §9 Semantic erasure | A |
| F11 | §9 Semantic erasure | B |
| F12 | §9 Semantic erasure | C |
| F13 | §9 Semantic erasure | C |
| F14 | §9 Semantic erasure | B |
| F15 | §9 Semantic erasure | B |
| F16 | §9 Semantic erasure | C |
| F17 | §9 Semantic erasure | C |
| F18 | §9 (Figure 2) | C |
| F19 | §9.1 Identity check | B |
| F20 | §9.1 Composition check | B |
| F21 | §9.1 Relation check | B |
| F22 | §9.1 Verdict wording | C |
| F23 | §9.1 Agent example | C |
| F24 | §10 Digital twins | B |
| F25 | §10 Three forms of gap | B |
| F26 | §11 EEv4 lens | A |
| F27 | §11 / Appendix A | B |
| F28 | §12.1 Step 2 | B |
| F29 | §12.1 Step 3 | B |
| F30 | §12.1 Step 4 | B |
| F31 | §12.1 Step 5 | B |
| F32 | §12.1 closing | C |
| F33 | §12.2 Report scale | C |
| F34 | §12.3 Scope | C |
| F35 | §12.3 Self-audit | B |

## Findings (ordered by section)

### F01 · Abstract · type C
- **Quote:** “necessarily discards information between samples”
- **Problem:** This conflicts with §3’s own Nyquist–Shannon condition: a band-limited signal sampled above twice its highest frequency can be reconstructed, so sampling alone is not necessarily lossy; the irreducible loss is quantization (and aliasing when the rate is too low). The abstract also does not say which part of terminological compression plays the role of sampling and which the role of quantization.
- **Proposed fix (our voice):** “In signal processing, sampling a band-limited signal above the Nyquist rate preserves it, while quantization rounds amplitudes irreversibly; loss appears when the sampling rate or the quantization is too coarse for the structure we need [15][16]. We treat terminological compression the same way: how much of the source we carry forward is a choice of rate and resolution, and the loss is a property of that choice, not a moral failure.”

### F02 · Abstract / §1 · type A
- **Quote:** “We call that process semantic erasure.”
- **Problem:** “Semantic erasure” is introduced here as relations becoming “implicit, then invisible,” with no condition that the label survives. §9 then says our term “is narrower than semantic change” and requires that a mapping drop a load-bearing relation “while keeping the label.” A reader meets two definitions; only the §9 one has a checkable condition.
- **Proposed fix (our voice):** In the abstract: “We call the narrower case — a mapping that drops a load-bearing relation while keeping the label that implied it — semantic erasure (defined in Section 9).” Add the same forward pointer at first use in §1.

### F03 · §1 Introduction · type C
- **Quote:** “relations (who depends on whom, what counts as closure, what would falsify the claim) are dropped before labels are dropped”
- **Problem:** This is an ordering claim about how erasure happens, and the next thesis step infers a cause (“the cause is more likely the compression mechanism than the quirks of one field”) from two analogies we built ourselves. §3.1 says we do not count cases, so neither claim has evidence in the paper.
- **Proposed fix (our voice):** “We hypothesize that, in the cases we examine, relations are dropped before labels are; this is OPEN until the audit is run on a sample (Section 12.3). If the same pattern appears in both the singleton and the cadence case, that is weak evidence for a shared mechanism; one pair of cases cannot separate mechanism from field.”

### F04 · §2 Layman breakdown · type C
- **Quote:** “That is erasure: the vivid picture survived, the careful distinction did not.”
- **Problem:** This case is described as a contest between two labels (“hallucination” won over “confabulation”). §9 defines erasure as a mapping that drops a load-bearing relation while keeping a label. The text never names the relation that was dropped, so the case is called erasure without running the test.
- **Proposed fix (our voice):** “That is the pattern this paper studies. In the source, ‘hallucination’ carries the relation ‘perceives without an external stimulus’; the model use keeps the label, but there is no perceiver, so that relation maps to nothing (the relation check in Section 9.1).”

### F05 · §3 Method · type B
- **Quote:** “it sends objects to objects and arrows (relations) to arrows, and it must preserve composition and identity”
- **Problem:** The functor discipline is the basis of the Identity and Composition checks in §9.1, but the paper never says what the objects, arrows, identity or composition are for a term. Without that, a second reader cannot run those two checks except by guessing.
- **Proposed fix (our voice):** “For a term, we take objects to be the source’s named parts (model, tool, step), arrows to be its stated relations (decides, calls, checks, stops), composition to be the order in which steps run, and identity to be the do-nothing step. We use the functor language as a checklist, not as a theorem.”

### F06 · §3 Method · type C
- **Quote:** “If you sample only the slogan, you will alias the mechanism.”
- **Problem:** Aliasing needs a band limit and a sampling rate. Neither is defined for text, so the sentence reads as a claim but works only as a metaphor.
- **Proposed fix (our voice):** “We use ‘aliasing’ loosely: if we carry forward only the slogan, distinct mechanisms can look the same. The relation check in Section 9.1 is how we test whether that happened.”

### F07 · §3.1 / §12.1 · type C
- **Quote:** “Our claim is that erasure is checkable in principle and that the audit in Section 12 makes it checkable in practice for any single case.”
- **Problem:** No term is run through all five steps anywhere in the paper. §8.1 uses a different five-question procedure, and §9.1 demonstrates only the relation check. §12.1 adds “Each step produces a sentence that can be checked by someone else” and “can be applied to any AI term in about thirty minutes,” but there is no second-reader trial and no timing.
- **Proposed fix (our voice):** Add one fully worked audit (we suggest “agent,” since §9.1 already has its relations) through Steps 1–5 with Appendix A filled in. Then: “We have not yet tested whether two independent readers produce the same relation list; the prevalence study will report their agreement. We have not timed the audit.” Change “any single case” to “the single cases we work through here.”

### F08 · §8 The mirror · type B
- **Quote:** “If the mapping drops the relation column, it is a slogan, not a mirror.”
- **Problem:** The relation column contains open questions (“Who can reach it, and who knows the rule for closure”), not tests with an input and a pass/fail result, so “drops the relation column” has no procedure. “Mirror” is also used in three senses: the §8 table, “faithful mirror” in §9.1 (passes three checks), and the §10 digital-twin sense (“kept in sync”).
- **Proposed fix (our voice):** “We call a mapping a mirror when every row of its relation column has a recorded answer — kept, weakened or dropped — taken from a quoted source. We use ‘mirror’ only in this sense; the digital-twin standard in Section 10 is a stricter ideal, which we call twin-grade.”

### F09 · §8.1 Worked example · type B
- **Quote:** “The mirror asks five questions.”
- **Problem:** The paper has four overlapping procedures with different inputs and outputs: five questions (§8.1), three checks (§9.1), four EEv4 questions (§11) and a five-step audit (§12.1). No crosswalk says which feeds which, so a reader does not know which one to run.
- **Proposed fix (our voice):** Add a crosswalk sentence or table: “Questions 1–2 of Section 8.1 are Steps 1–2 of the audit; Question 3 and the three checks of Section 9.1 are Step 3; Question 5 is Step 5; the EEv4 questions in Section 11 are an optional summary of Steps 3–4.”

### F10 · §9 Semantic erasure · type A
- **Quote:** “a mapping drops a relation that was load-bearing in the source”
- **Problem:** “Load-bearing” is the pivot of the definition, and of the Relation check and audit Step 3, but it is never defined. Two readers would list different relations for the same term. “Relation” is also only glossed by examples.
- **Proposed fix (our voice):** “We call a relation load-bearing in a source if the source’s own text states that a claim or guarantee depends on it; operationally, removing it makes a claim the source makes false or untestable. A relation counts only if we can quote the source sentence that states it (audit Step 1). By relation we mean a stated dependency between named parts: who decides, what is checked, what stops.”

### F11 · §9 Semantic erasure · type B
- **Quote:** “while keeping the label that implied the relation was still there”
- **Problem:** “Implied” depends on the reader. The paper gives no test for whether the label implied the relation, and the three checks in §9.1 do not test the label condition at all.
- **Proposed fix (our voice):** “The label is kept when the current use applies the same word to the target. The label implied the relation when the source quote (Step 1) or the claimant’s own text asserts or invites it (for example, ‘agent’ invites ‘the system chooses its own steps’). We record both quotes for any finding.”

### F12 · §9 Semantic erasure · type C
- **Quote:** “Three erasure patterns recur in AI terminology.”
- **Problem:** “Recur” is a prevalence claim, but §3.1 says we do not count occurrences. The patterns are not shown to be disjoint or exhaustive: scale erasure and leak erasure are also “a relation dropped, label kept,” and no rule assigns a case to a pattern.
- **Proposed fix (our voice):** “We propose three patterns, drawn from the cases in Sections 2–6. We do not claim they are exhaustive or disjoint; a case may show more than one, and the audit records each that applies.”

### F13 · §9 Semantic erasure · type C
- **Quote:** “dependency injection” becomes “singleton,”
- **Problem:** §6 describes the opposite relationship: dependency injection externalizes singleness. No cited usage turns “dependency injection” into “singleton”; the other two examples in the sentence point to sources ([19], [20]).
- **Proposed fix (our voice):** Replace with a sourced case from §6, for example: “‘single source of truth’ becomes ‘singleton’ [7],” or mark it: “(a constructed illustration, not a cited usage).”

### F14 · §9 Semantic erasure · type B
- **Quote:** “a single test becomes a general capability”
- **Problem:** This is a construct-validity inference (§10, [17]), not a change of Stevens scale, yet it sits in the scale-erasure pattern with the ordinal-to-ratio case. “A nominal category becomes an ordinal claim (‘more agentic’)” also conflicts with §4.3, where the agent test is per step. The pattern has no relation list a reader can check.
- **Proposed fix (our voice):** “Scale erasure: a number or category is used at a higher Stevens level than its mapping supports (nominal to ordinal, ordinal to ratio). Construct erasure: one test is treated as the construct it samples [17]. For scale erasure the relations to check are the ones in Section 3: order, and concatenation where the claim needs it.”

### F15 · §9 Semantic erasure · type B
- **Quote:** “the abstraction’s known failure mode — the place where it leaks — is omitted from the definition”
- **Problem:** A failure mode is not obviously “a relation that was load-bearing,” so leak erasure does not fit the §9 definition as written. “Known” has no test.
- **Proposed fix (our voice):** “We treat a documented failure mode as a relation of the form ‘when X fails, Y results.’ Leak erasure is the case where the source states that relation and the current use omits it. ‘Known’ means stated in the source we quote at Step 1.”

### F16 · §9 Semantic erasure · type C
- **Quote:** “Spolsky’s law predicts the leak; erasure hides it [1].”
- **Problem:** Per §5, the law says non-trivial abstractions leak to some degree; it does not predict which leak. “Predicts” suggests a specific prediction we do not have.
- **Proposed fix (our voice):** “Spolsky’s law tells us that a leak exists [1]; the audit’s job is to find the specific one by naming the failure mode the source documents. Erasure hides it.”

### F17 · §9 Semantic erasure · type C
- **Quote:** “It is proof that loss-through-structuring is measurable”
- **Problem:** This is a single preprint [12] on legal ontologies and it is an existence example. “Proof” is also the wrong word for a result like this. It sits in a paper that elsewhere disclaims proof.
- **Proposed fix (our voice):** “It is one worked example, from one preprint on legal ontologies, that loss through structuring can be measured by comparing the source and the transformed version on the same task [12].”

### F18 · §9 (Figure 2) · type C
- **Quote:** “The percentages are illustrative values, not measurements.”
- **Problem:** The figure shows ratio-scale numbers (“22% retained”) for “retained structure” with no unit or procedure, which is the scale error §10 warns about. A reader can mistake it for a finding.
- **Proposed fix (our voice):** Use a quantity the audit can produce: “retained structure = relations from the Step 1 list that pass the relation check ÷ relations listed.” The §9.1 agent example then gives 1 of 4. Or draw the stages as an ordered list with no numbers.

### F19 · §9.1 Identity check · type B
- **Quote:** “does the mapping send the source’s “do-nothing” case to a “do-nothing” case in the target, or does it turn “no decision” into “a decision”?”
- **Problem:** There is no stated input, procedure or outcome. A “do-nothing case” is undefined for terms that are not processes (RAG, singleton, a benchmark score, “frontier”). The §9.1 example never applies this check.
- **Proposed fix (our voice):** “Input: the source’s own statement of what happens when the part is absent (for example, no tool call, no retrieval). Procedure: ask what the target term asserts in that same case. Pass: the target also asserts nothing. Fail: it asserts an action or a result. If the source states no null case, we record N/A and do not guess.”

### F20 · §9.1 Composition check · type B
- **Quote:** “does the mapping preserve the way steps compose — if A then B in the source, does the target preserve that order and its failure modes?”
- **Problem:** The input (an ordered step list from the source) is not stated. “Its failure modes” is ambiguous (the source’s? the target’s?) and overlaps with leak erasure. It applies only to terms that have steps, and there is no N/A. The §9.1 example never applies it.
- **Proposed fix (our voice):** “Input: the source’s ordered steps with the failure each step documents. Procedure: check whether the target keeps the order and states those failures. Pass: both kept. Fail: order lost or a documented failure omitted. N/A: the source has no ordered steps.”

### F21 · §9.1 Relation check · type B
- **Quote:** “If the answer is “nowhere,” the mapping erased it.”
- **Problem:** The list of source relations has no derivation rule (it is only “load-bearing”). The outcome is binary, so a relation that survives in weakened form (for example, “human approval” becomes “optional human review”) is not covered.
- **Proposed fix (our voice):** “We fix the relation list from the Step 1 quote before reading the target. For each relation we record kept (the target states it and who checks it), weakened (same kind of relation, without the gate or check) or dropped (nothing). Only dropped counts as erasure; weakened is reported separately.”

### F22 · §9.1 Verdict wording · type C
- **Quote:** “we define a terminological mapping as erasing when it fails any of three checks”
- **Problem:** Two sentences later: “A mapping that fails one is a candidate for erasure.” The paper cannot both define the mapping as erasing and call it a candidate. Failing identity or composition does not imply that a load-bearing relation was dropped with the label kept (§9). “A mapping that passes all three is a faithful mirror” is also too strong, because passing only covers the relations we listed.
- **Proposed fix (our voice):** “A mapping that fails any check is a candidate for erasure. It is an erasure in the sense of Section 9 when the dropped relation is load-bearing and the label is kept. Passing all three checks means we found no listed relation dropped; it does not show the mapping is faithful in general.”

### F23 · §9.1 Agent example · type C
- **Quote:** “it kept the tool-call label and dropped the decision, checking, and stopping relations”
- **Problem:** The tool call is relation (b), which is kept. The label that is kept is “agent.” The example judges the whole system, but §4.3 grades “agentic in that step.” It concludes “It is not an agent in the source sense” from a hypothetical target, and demonstrates only one of the three checks.
- **Proposed fix (our voice):** “It kept the label ‘agent’ and relation (b), tool calls, and dropped (a) deciding the next step, (c) checking results and (d) stopping: one of four relations kept. We run the check per step, as in Section 4.3, and for this target we also record the identity and composition outcomes.”

### F24 · §10 Digital twins · type B
- **Quote:** “a term mirrors its source only if it is kept in sync with the source’s relations, with its uncertainty, and across the contexts where it is used”
- **Problem:** Terms have no “uncertainty” or “sync” in the twin sense. The paper gives no procedure to check this criterion, and it is separate from the §9.1 checks.
- **Proposed fix (our voice):** “We borrow one requirement from the digital-twin definition: the current use must be re-checked against the source relations whenever its context changes (audit Step 2, repeated per context). We do not claim a term has uncertainty in the twin sense.”

### F25 · §10 Three forms of gap · type B
- **Quote:** “The gap appears in three familiar forms.”
- **Problem:** Saturation, contamination and construct-validity failure are never mapped to the three erasure patterns or the §9.1 checks. A reader cannot tell which of them count as erasure. Saturation does not drop a relation.
- **Proposed fix (our voice):** “Construct-validity failure is construct erasure (Section 9). Saturation and contamination are measurement-gap failures that are not erasure in the Section 9 sense; audit Step 4 records them separately.”

### F26 · §11 EEv4 lens · type A
- **Quote:** “a golden-ratio-like optimum”
- **Problem:** “E = L²·R,” its “layered coherence, reach,” and a “golden-ratio-like optimum” are mentioned as living in “our prior notes,” but none is cited or defined. The paper says nothing depends on them, so this is an undefined term that a reader can neither resolve nor safely ignore.
- **Proposed fix (our voice):** Delete the sentence, or cite the note and say: “We mention this shorthand only so a reader who meets it elsewhere knows this audit does not use it; it is not defined in this paper.”

### F27 · §11 / Appendix A · type B
- **Quote:** “plagal (an extension that softens the ending)”
- **Problem:** §7 gives AI-side readings for half and deceptive cadences, and “authentic” is glossed in §11 as “finished and checkable.” The AI-side criterion for plagal is never given. Appendix A asks for a “Cadence label (authentic / half / plagal / deceptive)” that a second reader cannot assign without guessing.
- **Proposed fix (our voice):** Add a decision rule: “authentic = every listed check run, with evidence; half = some checks run, the rest named as pending; deceptive = the output looks like a passed check but the check was not run or does not apply; plagal = (state a rule, or drop plagal from the audit and keep it as a music-side example).”

### F28 · §12.1 Step 2 · type B
- **Quote:** “What mapping carries it to the current use?”
- **Problem:** “Current use” has no input specification: whose use, which text, what date. The mapping is the output of the work, so the step asks the reader to state its own result as its input.
- **Proposed fix (our voice):** “Input: one dated, quoted instance of the current use (a URL, press release or document), and a description of the target system if there is one. Output: the relation list from Step 1 with each relation marked kept, weakened or dropped in that instance.”

### F29 · §12.1 Step 3 · type B
- **Quote:** “What load-bearing relation was dropped?”
- **Problem:** The step does not call for the three §9.1 checks and does not ask for a pattern. The output sentence “The erasure is …; the leak is …” has no pass/fail record.
- **Proposed fix (our voice):** “Run the identity, composition and relation checks on the Step 1 list. Record pass, fail or N/A per relation, name the pattern(s) that apply, and write: ‘The erasure is …; the leak is … (or: no erasure found).’”

### F30 · §12.1 Step 4 · type B
- **Quote:** “What scale is the number? What would falsify the claim?”
- **Problem:** “The claim” is unspecified (the vendor’s claim or our finding?). Many terms (“agent,” “RAG”) report no number, and neither this step nor Appendix A has a “no number” option, so a reader has to invent one.
- **Proposed fix (our voice):** “If the current use reports no number, we write ‘no number’ and state the claim the use implies. The falsifier is a stated observation that would show that claim false (for example, a run in which the ‘agent’ follows a fixed path on an unseen input).”

### F31 · §12.1 Step 5 · type B
- **Quote:** “On the same task, does the source meaning outperform the current use?”
- **Problem:** A meaning does not score. The two arms are undefined, and the examples given (“does the system correctly label a half-cadence case as half?”) are tasks for a system, not for a definition. No threshold defines “outperform.” The auditor also picks the task, which gives a risk of fitting it to the conclusion.
- **Proposed fix (our voice):** “We compare two classifiers on the same labelled cases: one applies the Step 1 relation list, the other applies the claimant’s label. We report their agreement with a pass criterion stated before the run, and we fix the task and cases before looking at results.”

### F32 · §12.1 closing · type C
- **Quote:** “If the current use fails the task that the source meaning would pass, the erasure is not merely stylistic. It is functional.”
- **Problem:** The result depends on one auditor-chosen task, so “It is functional” generalizes from it. A different task could give the opposite answer.
- **Proposed fix (our voice):** “If the current use fails the task that the source meaning passes, we call the erasure functional for that task; another task could differ.”

### F33 · §12.2 Report scale · type C
- **Quote:** “Score 92” becomes “Score 92 on benchmark B (ordinal rank 3 of 20 on that distribution”
- **Problem:** A score and a rank are different numbers. The rank (3 of 20) is the ordinal one; the paper does not say what scale 92 has. The example attaches “ordinal” to a figure that is a score.
- **Proposed fix (our voice):** “‘Score 92’ becomes ‘Score 92% on benchmark B (rank 3 of 20 among the systems we tested; we claim the ordering, not the size of the gaps); contamination check: …; construct: …’.”

### F34 · §12.3 Scope · type C
- **Quote:** “it proves that the term does not carry the source’s evidential weight”
- **Problem:** This is proof language, and it depends on the relation list the auditor chose and on “non-functorial,” which has no terminology-level definition (see §3 and §9.1 above). The paper elsewhere says it makes no proof claims.
- **Proposed fix (our voice):** “Relative to the relations we quoted from the source, it shows that the term does not carry the source’s evidential weight.”

### F35 · §12.3 Self-audit · type B
- **Quote:** “they would be falsified if a reader applies the audit to a case and finds that it adds no checkable distinction beyond the label”
- **Problem:** The falsifier is not decidable. It uses one reader and one case, and “checkable distinction” is undefined. The test for “kept” uses the “relation column in Section 8,” which exists only for the singleton–cadence mirror.
- **Proposed fix (our voice):** “They would be falsified if, on a set of N terms fixed in advance, independent auditors’ relation lists agree below a stated threshold, or if Step 5 shows no difference between classifying by the source meaning and by the current use. We will fix N and the threshold in the prevalence study.”

## Does “erasure” stay operational?

**Verdict: operational in the core and loose in the framing.** In §9 (definition and patterns), §9.1 (the agent example), §12.1 and Appendix A, “erasure” means a mapping that drops a load-bearing relation while keeping the label, and one can in principle check it. That holds once “load-bearing,” the relation list and the pass/fail outcomes are fixed (F10–F11, F19–F21, F28–F31). Outside that core the word drifts into several other meanings, so the same word is used for a label contest, a logical fallacy, a conflation, and a metaphor. Each of these places is quoted below:

- **Abstract:** “We call that process semantic erasure.”
- **§2:** “That is erasure: the vivid picture survived, the careful distinction did not.”
- **§6:** “the relation that mattered — authority versus instance count — is erased”
- **§6.1:** “The inference is invalid.”
- **§8:** “A system that says “trust me, I am an agent” is a hand-rolled singleton.”
- **§9:** “Erasure is what happens when the transferred inferences are kept and the disanalogies are dropped.”
- **§10:** “it is a portrait that ages while the original moves”
- **§12.1:** “If the current use fails the task that the source meaning would pass, the erasure is not merely stylistic. It is functional.”
- **Conclusion:** “A field that labels its cadences honestly will be slower to claim closure and faster to earn it.”
- **§11:** “the answers are often: not coherent”

How it drifts: the abstract uses a looser, label-free definition. §2 uses it for a contest between two labels. §6 and §6.1 use it for conflation and invalid inference, with no source-to-use mapping to check. §8 and §10 use it metaphorically (“hand-rolled singleton,” “portrait that ages”). §9 gives a second definition (transferred inferences kept and disanalogies dropped). §12.1 and the Conclusion state results more strongly than one task or one set of cases supports. Suggested single rule: “erasure” only where a source quote, a target quote and a relation-level check outcome are recorded; elsewhere write “loss,” “conflation” or “compression.”

## Evidence types (lens check)

- **Mathematics:** none claimed. Functor, Nyquist–Shannon and Stevens scales are borrowed and cited ([14], [15], [16], [22]), and the paper uses them as checklists. The only “proof” wording is in F17 and F34, which should be softened.
- **Constructions:** the singleton–cadence table (§8), the three patterns (§9), the three checks (§9.1) and the five-step audit (§12.1). These are proposals. None has been run on a case end to end (F07).
- **Measured evidence:** only what is cited from others ([12], [17], [25]). Figure 2’s percentages are illustrative and not measurements (F18). The paper does not measure prevalence, and says so in §3.1 and §12.3, but §1, §2 and §9 occasionally use prevalence wording (“recur,” “now means anything,” “the answers are often”).
- **Proof claims:** none intended. Three places read as proof and should be softened: “It is proof that…” (§9), “it proves that…” (§12.3), and “defined … as erasing” against “candidate” (§9.1).

## What is reproducible as-is

- **Quoting a source definition (Step 1)** for terms the paper cites: “agent” vs “workflow” [20], “RAG” [19], “hallucination” [3], “singleton” [6][7].
- **§4.3 per-step agent test:** for each step, who decided it, what the budget was, what the write-gate was, what stopped the loop. These are factual questions a second reader can answer with evidence.
- **§8.1 five questions** on a vendor sentence such as “Our system has one agent that handles refunds.” They are answerable yes/no with evidence, though they are not tied to the five-step audit (F09).
- **§9.1 relation check on the agent example,** where the paper lists relations (a)–(d) with a source; a reader can mark each as kept or dropped for a given target.
- **§10 scale discipline:** state the Stevens level of a reported number and which operations it permits (mean on ordinal ranks, “twice as”); report contamination checks.
- **§12.2 rewrites** (“We use RAG” to a statement of the retrieval and its citation check), subject to the score/rank fix in F33.
- **Appendix A worksheet** for the fields Term, Source quoted, Mapping kept/dropped and Erasure, once Steps 2–3 are specified as in F28–F29. Scale, Re-test and Cadence label are not usable as written (F30–F31, F27).

## Editorial notes (not counted in the findings)

- §12.2 repeats a sentence: “Externalize the gate. Externalize the gate.”
- Figure 3 (the §8 mirror graphic) shows an empty-box glyph (“▯”) where an arrow should be between each pair of items, so the figure renders with missing symbols.
- Figures appear out of order: Figure 3 (§8) comes before Figure 2 (§9).
- “References — 30 sources”: references [5], [13] and [26]–[30] are listed but never cited in the body text ([30] is marked “Via [6][7]”).
