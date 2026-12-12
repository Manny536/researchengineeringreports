# Paper v2: change list

Source: `paper-v1.pdf` (original, unchanged) -> `paper-v2.pdf`. Generated 2026-12-10.

**Changed items: 50** (5 front matter / running header and footer, 45 in the body, counted as sentence-level before -> after blocks; a few blocks span two or three adjacent sentences that were edited together).

Not edited: figures (images are the original files), tables (text identical; only the layout was rebuilt), the 30 references and their notes (including URLs), Appendix A, and all quotations. Mentions of cited papers ("the original RAG paper", "original paper's evidential weight", "In the original paper, RAG was...") are left as they were.

Verification: word-level diff of the extracted text of v1 and v2 shows only the edits listed here. A v1 rebuilt through the same pipeline (no edits) matched the original page for page (same 12 page breaks) and word for word, apart from two PDF text-extraction artefacts (bullet glyphs; one line-end hyphen). So the rebuild itself drops nothing.

## Front matter, header and footer

1. **Running header, every page**
   - Before: Analog-Digital Mirror in Metaphor  •  Scholarly Analysis  •  Not for Promotion
   - After: Analog-Digital Mirror in Metaphor  •  Love Labs LCA (PeAIce)

2. **Running footer, every page**
   - Before: Lovelabslca (PeAIce) — Manuel Coleman — Excellence Engine v4 (EEv4)  •  December 2026
   - After: Love Labs LCA (PeAIce) — Manuel Coleman — Excellence Engine v4 (EEv4)  •  December 2026

3. **Title block, byline**
   - Before: Lovelabslca (PeAIce)  •  Manuel Coleman
   - After: Love Labs LCA (PeAIce)  •  Manuel Coleman

4. **Title block, framework line**
   - Before: Excellence Engine v4 (EEv4) — analytic framework used in this paper
   - After: Excellence Engine v4 (EEv4) — the analytic framework we use

5. **Front-matter disclaimer paragraph**
   - Before: This is a scholarly analysis, not a promotional document. It makes no product claim and does not ask the reader to adopt a product, service, or brand. EEv4 is the author’s proposed audit framework in this paper; it is not affiliated with or endorsed by Meta Platforms, Inc.
   - After: (removed)


## Body (in reading order; page = page in v1)

6. p.1
   - Before: This paper asks a narrow question: what is lost in that stretch, and can the loss be shown rather than merely asserted?
   - After: We ask a narrow question: what is lost in that stretch, and can the loss be shown rather than merely asserted?

7. p.1
   - Before: The paper treats terminological compression the same way: metaphor maps a source domain onto a target domain, shorthand maps the metaphor onto a slogan, and a benchmark maps the slogan onto a number.
   - After: We treat terminological compression the same way: metaphor maps a source domain onto a target domain, shorthand maps the metaphor onto a slogan, and a benchmark maps the slogan onto a number.

8. p.1
   - Before: The paper calls that process semantic erasure.
   - After: We call that process semantic erasure.

9. p.1
   - Before: To make erasure concrete, the paper pairs two systems that are rarely read together: the singleton pattern in software design and cadence in music theory.
   - After: To make erasure concrete, we pair two systems that are rarely read together: the singleton pattern in software design and cadence in music theory.

10. p.1
   - Before: The paper then formalizes the mirror with a functor-like requirement — a mapping should preserve relations, not just labels — and with measurement theory: a number is only meaningful if the mapping from the empirical structure to the numerical structure preserves the relations it claims to measure [16][17].
   - After: We then formalize the mirror with a functor-like requirement — a mapping should preserve relations, not just labels — and with measurement theory: a number is only meaningful if the mapping from the empirical structure to the numerical structure preserves the relations it claims to measure [16][17].

11. p.1
   - Before: The paper closes with limits: the mirror is a diagnostic, not a proof; EEv4 is presented as a proposed lens, not an established science; and no terminological repair can substitute for empirical testing.
   - After: We use the mirror as a diagnostic and EEv4 as the lens in use for this audit; each finding is meant to be carried into empirical re-testing, because no terminological repair can substitute for empirical testing.

12. p.2
   - Before: That is the measurement gap this paper addresses.
   - After: That is the measurement gap we address.

13. p.2
   - Before: The paper’s thesis is threefold.
   - After: Our thesis is threefold.

14. p.2
   - Before: This paper does not argue that metaphor is bad, that new terms should be banned, or that older meanings are pure.
   - After: We do not argue that metaphor is bad, that new terms should be banned, or that older meanings are pure.

15. p.2
   - Before: The paper keeps those two uses apart throughout.
   - After: We keep those two uses apart throughout.

16. p.2
   - Before: Now the two mirrors in this paper.
   - After: Now the two mirrors we use.

17. p.2
   - Before: Put them together and you get the paper’s mirror: singleness is not authority, and closure is not truth.
   - After: Put them together and you get our mirror: singleness is not authority, and closure is not truth.

18. p.2
   - Before: The paper’s audit is a way to ask, politely but firmly: show me the original, show me what you dropped, and show me how you would know if you were wrong.
   - After: Our audit is a way to ask, politely but firmly: show me the original, show me what you dropped, and show me how you would know if you were wrong.

19. p.3
   - Before: The method has four commitments. First, it treats analogy as a mapping to be checked, not as a decoration.
   - After: Our method has four commitments. First, we treat analogy as a mapping to be checked, not as a decoration.

20. p.3
   - Before: The paper borrows that discipline without claiming to do formal category theory: a good metaphor should preserve relations, not just relabel things.
   - After: We borrow that discipline as a working test: a good metaphor should preserve relations, not just relabel things.

21. p.3
   - Before: Second, it treats conversion as lossy by design.
   - After: Second, we treat conversion as lossy by design.

22. p.3
   - Before: Third, it treats measurement as representation.
   - After: Third, we treat measurement as representation.

23. p.3
   - Before: Fourth, it treats the author’s EEv4 framework as a lens to be disclosed, not as evidence. EEv4 is presented in Section 11 as a proposed set of audit questions (coherence, constraint, cost, and closure). It is not presented as validated science, and no conclusion in this paper depends on accepting EEv4 as true. The conclusions depend on the sources cited and on the reader’s ability to re-run the audit.
   - After: Fourth, we use our EEv4 framework as a lens, disclosed as a lens and never offered as evidence. We present EEv4 in Section 11 as a set of audit questions (coherence, constraint, cost, and closure). No conclusion here depends on accepting EEv4 as true; the conclusions rest on the sources cited and on the reader’s ability to re-run the audit.

24. p.3
   - Before: A limit is important: this is a conceptual and diagnostic paper, not an empirical study of how often each term is misused in the wild. It does not count occurrences of “agent” in press releases or measure how many RAG systems lack citation checks. Its claim is that erasure is checkable in principle and that the audit in Section 12 makes it checkable in practice for any single case. Counting the prevalence of erasure is left as future work.
   - After: Our scope is the single case: this is conceptual and diagnostic work, aimed at making erasure checkable rather than at counting it in the wild. We do not count occurrences of “agent” in press releases or measure how many RAG systems lack citation checks. Our claim is that erasure is checkable in principle and that the audit in Section 12 makes it checkable in practice for any single case. Counting the prevalence of erasure is the next study.

25. p.3
   - Before: The paper does not take sides in that framing dispute. It notes that when the same behavior has three names, the name alone cannot be the measurement.
   - After: We do not take sides in that framing dispute. We note that when the same behavior has three names, the name alone cannot be the measurement.

26. p.4
   - Before: The paper does not claim the broader use is illegitimate. It claims the broader use cannot carry the original paper’s evidential weight.
   - After: We do not claim the broader use is illegitimate. We claim the broader use cannot carry the original paper’s evidential weight.

27. p.4
   - Before: The test the paper adopts is simple: if the system decides its own next step, it is agentic in that step; if you decided the steps, it is a workflow, however many LLM calls it contains [20].
   - After: The test we adopt is simple: if the system decides its own next step, it is agentic in that step; if you decided the steps, it is a workflow, however many LLM calls it contains [20].

28. p.4
   - Before: The paper’s move is to treat the leak not as an embarrassment to be hidden, but as the place to look.
   - After: Our move is to treat the leak not as an embarrassment to be hidden, but as the place to look.

29. p.4
   - Before: That is the scale error the paper warns against in Section 10.
   - After: That is the scale error we warn against in Section 10.

30. p.5
   - Before: The confusion is a miniature of the paper’s whole argument: two phrases share the word “single,” so they are treated as the same thing, and the relation that mattered — authority versus instance count — is erased.
   - After: The confusion is a miniature of our whole argument: two phrases share the word “single,” so they are treated as the same thing, and the relation that mattered — authority versus instance count — is erased.

31. p.6
   - Before: The paper does not claim that musical cadence and biological rhythm are the same. It claims that in both, timing is not a label but a coupling: what matters is how parts stay in phase, what happens when they drift, and what re-synchronizes them.
   - After: We do not claim that musical cadence and biological rhythm are the same. We claim that in both, timing is not a label but a coupling: what matters is how parts stay in phase, what happens when they drift, and what re-synchronizes them.

32. p.7
   - Before: The paper’s term, semantic erasure, is narrower than semantic change.
   - After: Our term, semantic erasure, is narrower than semantic change.

33. p.7 (figure caption)
   - Before: Percentages are illustrative, not measured.
   - After: The percentages are illustrative values, not measurements.

34. p.7
   - Before: The parallel is not proof that AI terminology suffers the same loss in the same amount.
   - After: The parallel does not transfer the amount of loss to AI terminology.

35. p.7
   - Before: The paper takes a middle position: metaphor is powerful because it transfers inference patterns, and it is dangerous for the same reason.
   - After: We take a middle position: metaphor is powerful because it transfers inference patterns, and it is dangerous for the same reason.

36. p.8
   - Before: Borrowing the functor discipline without claiming formal category-theoretic proof, the paper defines a terminological mapping as erasing when it fails any of three checks.
   - After: Borrowing the functor discipline as a working test, we define a terminological mapping as erasing when it fails any of three checks.

37. p.8
   - Before: Measurement theory gives the paper its sharpest tool.
   - After: Measurement theory gives us our sharpest tool.

38. p.8
   - Before: The paper adopts that demanding sense of “mirror” for terminology: a term mirrors its source only if it is kept in sync with the source’s relations, with its uncertainty, and across the contexts where it is used.
   - After: We adopt that demanding sense of “mirror” for terminology: a term mirrors its source only if it is kept in sync with the source’s relations, with its uncertainty, and across the contexts where it is used.

39. p.8 (heading)
   - Before: A proposed audit, not a discovery
   - After: The audit we apply

40. p.8
   - Before: Excellence Engine v4 (EEv4), the author’s framework, is used in this paper as an audit lens — a set of questions to ask of any terminological claim — not as an empirical theory that the paper seeks to prove. The lens is stated here in plain form so the reader can accept or reject it without accepting the rest of the paper, and so the paper’s conclusions do not depend on it.
   - After: Excellence Engine v4 (EEv4), our framework, is the audit lens we use here — a set of questions to ask of any terminological claim. The lens is stated in plain form so the reader can accept or reject it independently of the rest of our argument, and so our conclusions do not depend on it.

41. p.9
   - Before: The framework’s shorthand in the author’s prior notes — E = L²·R, with terms for layered coherence, reach, and a golden-ratio-like optimum — is not used as a formula in this paper. No calculation in this paper depends on that shorthand, and the paper makes no claim that the shorthand is validated. It is mentioned here only for transparency, so a reader who encounters it elsewhere is not misled into thinking this paper proves it.
   - After: The framework’s shorthand in our prior notes — E = L²·R, with terms for layered coherence, reach, and a golden-ratio-like optimum — is not used as a formula here. No calculation in this work depends on that shorthand, and nothing in the audit rests on it. We mention it for transparency, so a reader who encounters it elsewhere can see that this audit runs without it.

42. p.9
   - Before: The paper’s usable contribution is a five-step audit that can be applied to any AI term in about thirty minutes.
   - After: Our usable contribution is a five-step audit that can be applied to any AI term in about thirty minutes.

43. p.9
   - Before: First, the mirror is a diagnostic, not a proof.
   - After: First, we use the mirror as a diagnostic.

44. p.10
   - Before: Second, the paper does not measure prevalence. It does not claim that most uses of “agent” or “RAG” are erasures, only that erasure is possible, repeatable, and checkable. A prevalence study — sampling press releases, docs, and papers and applying the audit — is the natural next step, and the audit is designed to make that study replicable.
   - After: Second, prevalence is the next measurement. We claim that erasure is possible, repeatable, and checkable; whether most uses of “agent” or “RAG” are erasures is what a prevalence study — sampling press releases, docs, and papers and applying the audit — will show, and the audit is designed to make that study replicable.

45. p.10
   - Before: Third, EEv4 is unvalidated. The paper uses it as a lens and discloses that use. Any claim that EEv4 predicts, optimizes, or guarantees excellence would require independent empirical work that this paper does not provide and does not claim.
   - After: Third, EEv4 is the lens in use for this audit, and we state that use openly. Whether EEv4 predicts, optimizes, or guarantees excellence is a question for independent empirical work.

46. p.10
   - Before: Fourth, the paper’s sources are limited to the texts cited. Where a source is a glossary, encyclopedia, or recent preprint, the paper uses it for the purpose it can bear — usage, definition, or a proposed framework — not as settled experimental fact.
   - After: Fourth, our sources are the texts cited. Where a source is a glossary, encyclopedia, or recent preprint, we use it for the purpose it can bear — usage, definition, or a proposed framework — and not as settled experimental fact.

47. p.10
   - Before: Finally, the paper’s own terminology is subject to its own audit.
   - After: Finally, our own terminology is subject to our own audit.

48. p.10
   - Before: The answer offered is: they are kept insofar as they preserve the relation column in Section 8 and the five-step audit in Section 12.1, and they would be falsified if a reader applies the audit to a case and finds that it adds no checkable distinction beyond the label. The paper invites that test.
   - After: The answer we offer is: they are kept insofar as they preserve the relation column in Section 8 and the five-step audit in Section 12.1, and they would be falsified if a reader applies the audit to a case and finds that it adds no checkable distinction beyond the label. We invite that test.

49. p.10
   - Before: That is the paper’s modest hope: not fewer words, but words with their relations restored.
   - After: That is our modest hope: not fewer words, but words with their relations restored.

50. p.12
   - Before: This paper is authored under Lovelabslca (PeAIce) by Manuel Coleman, using the Excellence Engine v4 (EEv4) audit lens. It is a scholarly analysis, not a promotional document, and it does not claim endorsement by any platform, lab, or vendor cited. All cited works are the work of their respective authors; this paper’s contribution is the singleton–cadence mirror, the erasure ontology, and the five-step audit. Readers are invited to re-run the audit on any term, including the paper’s own terms, and to report where the mirror fails.
   - After: We write as Love Labs LCA (PeAIce), with Manuel Coleman as author, using the Excellence Engine v4 (EEv4) audit lens. All cited works are the work of their respective authors; our contribution is the singleton–cadence mirror, the erasure ontology, and the five-step audit. We invite readers to re-run the audit on any term, including our own terms, and to report where the mirror fails.

## Wording kept on purpose (flagged for Manuel's call)
- Headings still read "3.1 Source selection and limits", "12 Implications, audit protocol, and limits" and "12.3 Limits and future work". They name the section's topic rather than disclaim, so they were not changed; the 12.3 text itself is reworked (items above).
- Tagline "A research paper on how AI terminology loses its source structure..." kept as the descriptor of the work.
- Section 3.1 still says "No source is treated as proving a claim about EEv4, and EEv4 is not used to validate any source." (method statement about sources, not a self-limit).
- Bullet 12.2 reads "Externalize the gate. Externalize the gate." and "Report scale and contamination. Report the scale." in both v1 and v2 (bold lead-in followed by a repeat); not edited.
- References intro still says "All URLs were taken from tool-returned results in this research session."
- Figure images (original files) still carry their own labels: Figure 2 "(illustrative, not measured)" and "N% retained (illustrative)"; Figure 3 "The mirror is structural, not literal."
- The "E = L²·R" shorthand in section 11 refers to layered coherence, reach and a golden-ratio-like optimum; it is not named Love-Squared Coherence in the paper and was left as is.

## Heading fix after Manuel's approval (December 11, 2026)

The word "limits" is replaced by "scope" in three headings. A word-level diff of the extracted text of paper-v2.pdf before and after shows only these three replacements; the page count stays at 12 and the page breaks are unchanged.

51. p.3 (heading)
   - Before: 3.1  Source selection and limits
   - After: 3.1  Source selection and scope
52. p.9 (heading)
   - Before: 12  Implications, audit protocol, and limits
   - After: 12  Implications, audit protocol, and scope
53. p.9 (heading)
   - Before: 12.3  Limits and future work
   - After: 12.3  Scope and future work
