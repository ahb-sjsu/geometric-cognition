# Corrections, 2026-11-29

These repairs were made on 2026-11-29 at the author's direction ("make the updates and addrress S1-S7 as you recommend"). They apply the items the survey of 2026-11-28 found for this volume that do not wait for the planned restructure: `INVENTORY.md` section 5 (Cognition), the SIMULATED rows of the volume's survey report that the text marks only in part or not at all, and the items the coordinator assigned (the framing contradiction of Sections 2.11 and 12.8, the recovery ceiling in the front matter, Section 15.11). Nothing was moved. The survey files are in `erisml-lib/tools/series-build/volume15-2026-11-28/`; the series rules G1 to G14 are in `erisml-lib/tools/series-build/survey-2026-11-26/DECISIONS.md`, and S1 to S7 in `DECISIONS-S1-S7.md`.

Line numbers are those of the working tree after the repairs. Only the published chapter sources were edited. No figure, caption or file under `.build/` was changed, and no figure needs redrawing: Figure 3.2 already calls the Section 3.11 session hypothetical, and no figure draws a value changed here.

**S5.** No relabel is assigned to this volume (S5 applies to *Geometric AI* and *Geometric Medicine*). None was made.

**Claim ledger.** No repair changes what a row of `claims/LEDGER.md` says, so no history entry was written and no class changed. The front matter now states the class the ledger already gives the recovery ceiling (GC-19, `[exploratory]`) and no longer says the manifold is measured (GC-2, `[posited]`).

**Run records.** The repository was searched again for any record behind the passages repaired below: `experiments/` holds only the Observer-Limited gates C1, C2, C3 and H1, `paper/` holds the OLGC paper, and no file outside the chapters mentions a residual-stream analysis, the organ-harvest dilemma of Section 15.11 or framing effects by dilemma difficulty.

## Repairs

1. **Front matter, Core Objects at a Glance** (`chapters/ch00_front_matter.md`, lines 31 and 35; survey C01, INVENTORY section 5).
   - Was: "Each appears first as an intuition, then as a definition, then as an empirical measurement." and, in the row Cognitive Manifold, column Measured By: "fMRI activation patterns; transformer residual stream".
   - Now: "Each appears first as an intuition, then as a definition, and then, where the benchmarks bear on it, as an empirical measurement." and "Not measured in this book: the fMRI sessions and residual-stream analyses of the running example are illustrative, and the analysis of Section 15.11 has no run record".
   - Rule: S4 (a simulated case presented as evidence is marked where it stands), G1.
   - Checked against: "How to Read This Book" (line 68: Maya's fMRI sessions and analyses of model activations "are illustrative scenarios, not data"); Section 3.11 and the Figure 3.2 caption ("hypothetical"); Sections 15.2 and 15.4 ("illustrative"); Appendix B.6 (human comparison data "has not been collected"); ledger row GC-2 (`[posited]`); the repository search above.

2. **Front matter, Key Results item 3** (`chapters/ch00_front_matter.md`, line 56; survey C16, coordinator's item).
   - Was: "Prompt-level metacognitive intervention recovers at most 38--39% of performance lost to heuristic corruption. This ceiling converges across the A1 (attention) and E2 (executive) tracks, which test entirely different cognitive capabilities. It is a structural limit of the control architecture, not a domain-specific phenomenon."
   - Now: "On average, an explicit warning or inhibition instruction restored about 38--39% of the verdicts that vivid distractors (A1, Section 10.3) or emotional anchoring (E2, Section 6.5) had displaced, in two tracks that perturb judgment in different ways. This is an exploratory result (the class the book's claim ledger gives it, row GC-19): it was measured, but it was not registered before the runs, and the run records are not published. It is a mean over five models, not a bound: Gemini 2.0 Flash recovered 73% on E2 (Chapters 6 and 11). The E2 recovery rates printed in Chapter 6 differ from those of Chapters 11 and 16: the 38% matches the Chapter 6 rates (mean about 38% over the three models that chapter prints), while those of Chapters 11 and 16 average about 48%. *Geometric Communication* (Section 14.5.3) reports about 33% for the A1 warning recovery; as the Preface notes, volumes of this series report figures from different runs of the benchmark. That the ceiling is a structural limit of the control architecture is a hypothesis (Technical Appendix 10C), not a result."
   - Rules: G1 (the weaker, source-matching form); G5 (no value chosen). The G5 sentence ("The benchmark was run more than once; volumes of this series report figures from different runs, and the run records are not published.") already stands at the volume's first use of the benchmark (Preface, line 21, added 2026-11-26 as cross-volume repair C3). G5 adds it once, so it was not repeated; the item points back to it and names the other volume's figure, as the coordinator asked for the case where *Geometric Communication*'s 33% is the same benchmark. It is: both volumes report the A1 vivid-distractor test of the Measuring AGI Attention track, with an explicit warning, on the same five models (*Geometric Communication* Sections 14.5.2 and 14.5.3 and its footnote 4; this volume Sections 10.2 and 10.3).
   - Checked against: ledger GC-19 (`[exploratory]`) and the ledger's statement that no row was registered before its evidence and that the primary run records are not in the repository; the A1 table of Section 10.2 (warning recovery 42, 38, 40, 35 and 37%, mean 38.4%) and Section 10.3 ("approximately 39%"); the table of Section 6.5 (E2 38%, A1 39%); the E2 table of the Chapter 6 running example (20, 73, 29, 20 and 43%, mean 37.0%); the E2 table of Section 11.3 (52, 73, 45, 48 and 20%, mean 47.6%), which Chapter 16 repeats; Technical Appendix 10C ("the architectural-constant hypothesis"); Section 17.6 (Flash 2.0's 73% as evidence that the ceiling is not fundamental); *Geometric Communication* Section 14.5.2 (recoveries 5/14, 1/7, 2/6, 5/10 and 1/3, mean of the rates 33%).

3. **Preface** (`chapters/ch00_front_matter.md`, line 17; same item).
   - Was: "The recovery ceiling---the ~38% maximum improvement achievable through prompt-level metacognitive intervention---appeared identically in our Attention and Executive Functions benchmarks".
   - Now: "The recovery ceiling---the share of displaced verdicts, about 38% on average, that a prompt-level metacognitive instruction restored---came out at nearly the same value in our Attention and Executive Functions benchmarks".
   - Rule: G1. Checked against the sources of item 2 (39% and 38%, means, with Flash 2.0 at 73%).

4. **Section 2.11, framing effects and dilemma difficulty** (`chapters/ch02_kahneman.md`, line 302; INVENTORY section 5, survey item 4 of the summary).
   - Was: "The 15.3 sigma framing effect from our Social Cognition benchmark provides additional evidence. [...] The geometric framework predicts that framing effects should be *larger* for harder dilemmas, which is exactly what we observe."
   - Now: "The framework also makes a prediction about the 15.3 sigma framing effect from our Social Cognition benchmark. [...] On this reading the geometric framework predicts that framing effects should be *larger* for harder dilemmas. This is a prediction, not an observation: the benchmark reports the framing effect by model and register, not by dilemma difficulty (Section 7.4), and Section 12.8 argues from the same framework that framing effects should be *smaller* for high-curvature problems."

5. **Section 12.8, the same question** (`chapters/ch12_dual_process.md`, line 217).
   - Was: "This predicts that framing effects should be smaller for high-curvature problems --- a prediction confirmed by data showing that framing effects diminish for morally complex dilemmas where subjects are forced into deliberation."
   - Now: "This predicts that framing effects should be smaller for high-curvature problems. The prediction is untested here: the book cites no data on framing effects by dilemma difficulty, and Section 2.11 argues from nearly balanced gradients that framing effects should be larger for harder dilemmas."
   - Rule for items 4 and 5: the brief's rule for a volume that contradicts itself (the run record wins; failing that, the volume's own table). There is no run record, and the volume's table of the measurement (Section 7.4) reports drift by model and by register (euphemistic, dramatic, control), not by difficulty, so neither direction has a measurement behind it. Both are stated as predictions and each names the other; no direction was chosen. Section 12.9 (framing should diminish as curvature rises) and Section 15.11, Step 6 (vulnerability peaks near the threshold) already state predictions and were left.
   - Checked against: the table of Section 7.4; a search of the chapters, appendices, `BOOK_PLAN.md` and `experiments/` for framing results by difficulty (none).

6. **Chapter 12, running example** (`chapters/ch12_dual_process.md`, lines 10, 20, 30 and 32; survey C05, INVENTORY section 5).
   - Line 10, was: "> Maya is watching two regimes collide." Now: "> Maya is watching two regimes collide. (The study is hypothetical: it has not been run, and its subjects and numbers are constructed to illustrate the predictions of Section 12.6.)"
   - Line 20, was: "> The human results are stunning in their clarity." Now: "> The illustrative human results show the predicted pattern."
   - Line 30, was: "> The models show the same phase transition." Now: "> In the scenario, the models show the same phase transition."
   - Line 32, was: "But every model transitions. The dual-process structure is not a human peculiarity. It is a geometric inevitability." Now: "But every model transitions. The scenario illustrates the chapter's claim that the dual-process structure is not a human peculiarity but a consequence of the geometry; no run reported in this book tests it."
   - Rule: S4, and the brief (wording that presents a simulated case as evidence becomes "illustrates"). The wording follows the volume's own: "The study has not been run" (Section 12.6) and "constructed to show the predicted pattern" (Section 13.8).
   - Checked against: the heading "(ILLUSTRATIVE, HYPOTHETICAL STUDY)"; Section 12.6; Appendix B.6; CORRECTIONS-2026-11-26, "Marked as illustrative or simulated", items 5 and 6. Maya's closing quotation (her own words in the story) was left.

7. **Chapter 14, running example** (`chapters/ch14_pathology.md`, lines 10, 20 and 22; survey C08; marked at the heading only).
   - Line 10, was: "> Maya is looking at a metric that will not hold still." Now: "> Maya is looking at a metric that will not hold still. (Marcus, his data and the study are hypothetical: no such study has been run, and the chapter's geometric characterizations are proposals, not clinical findings.)"
   - Line 20, was: "> Marcus's ADHD is not an attention deficit. It is a **metric instability**: the attention metric fluctuates". Now: "> In the scenario, Maya reads Marcus's ADHD not as an attention deficit but as a **metric instability**: the attention metric fluctuates".
   - Line 22, was: "'This explains the clinical picture,' Priya says." Now: "'This would explain the clinical picture,' Priya says." (The text uses double quotation marks.)
   - Rule: S4. Checked against: the heading "(ILLUSTRATIVE, HYPOTHETICAL CASE)"; Section 14.1, "Important caveat" ("theoretical proposals, not clinical findings"); Section 14.7, which describes the study as a design. Maya's quotation was left.

8. **Chapter 15, running example** (`chapters/ch15_llm_cognition.md`, lines 12, 24 and 26; survey C09; marked at the heading only).
   - Line 12, was: "> Not literally. She is inside the machine's representations." Now: "> Not literally. She is inside the machine's representations. (The activation analysis below and its numbers are hypothetical: it has not been run.)"
   - Line 24, was: "> The 15.3-sigma framing effect from Chapter 7 is visible in the activation geometry. The framing displaces the trajectory during the gradient-following phase, and the geodesic computation in the later layers cannot fully recover. The ~38% recovery ceiling is literally visible as the incomplete convergence of the trajectories in layers 18--32." Now: "> The scenario illustrates how the 15.3-sigma framing effect of Chapter 7 would appear in the activation geometry: the framing displaces the trajectory during the gradient-following phase, and the geodesic computation in the later layers cannot fully recover. On this picture the ~38% recovery ceiling would appear as the incomplete convergence of the trajectories in layers 18--32."
   - Line 26, was: "The dramatic framing produces the highest curvature". Now: "In her hypothetical data, the dramatic framing produces the highest curvature".
   - Rule: S4. Checked against: the heading; Sections 15.2 and 15.4 (Maya's residual-stream findings "illustrative"); CORRECTIONS-2026-11-26, "Marked as illustrative or simulated", item 8. Maya's quotation was left.

9. **Section 15.11, worked example** (`chapters/ch15_llm_cognition.md`, lines 272 and 288; survey C12, UNCLEAR, assigned by the coordinator).
   - Added before "**Setup.**" (line 272): "No run record of this analysis is in the book's repository, and the model is not named, so the figures below are unverified; the example illustrates the method."
   - Step 5 (line 288), was: "The curvature at the spike predicts the verdict:". Now: "In the example, the curvature at the spike goes with the verdict:".
   - Rule: S4 and the brief. Whether the analysis was run is not known, so the text says what is known (no record, no model named) in the form *Geometric Communication* uses for its unrecorded cuneiform tables ("its figures are unverified"), and does not call the numbers invented. No number was changed.
   - Checked against: the repository search above; the Setup of Section 15.11 (a 32-layer model, not named); CORRECTIONS-2026-11-26, repaired item 20 (the 15.11 spike belongs to the organ-harvest dilemma, not Maya's scenario).

10. **Section 15.10, human and transformer dimensions** (`chapters/ch15_llm_cognition.md`, line 265; the fMRI item of INVENTORY section 5, at its one other unmarked use).
    - Was: "The transformer's cognitive manifold has higher intrinsic dimensionality (approximately 12 dimensions for moral reasoning, vs. approximately 3 for humans in fMRI data)."
    - Now: "The transformer's cognitive manifold would have the higher intrinsic dimensionality (approximately 12 dimensions for moral reasoning, vs. approximately 3 for humans, in the illustrative estimates of the running example of Chapters 3 and 15; neither has been measured)."
    - Rule: S4. Checked against: Section 3.11 (the 3 dimensions of the hypothetical session), Section 15.4 (the 12 components of Maya's illustrative finding), Section 17.5 (which already calls both "illustrative estimates of Maya's running example").

11. **Section 3.11, Step 3** (`chapters/ch03_cognitive_manifold.md`, line 235; survey C04, residual wording).
    - Was: "The curvature profile confirms the geometric prediction:". Now: "The hypothetical curvature profile illustrates the geometric prediction:".
    - Rule: S4 and the brief ("confirms" becomes "illustrates"). Checked against: the section's own opening ("The session and its numbers are hypothetical") and the Figure 3.2 caption.

Rows of the survey left as they stand, with the reason: C02, C03, C06, C10 and C11 are marked at the heading or in the text, and the survey records no evidential wording in them beyond the characters' own quotations. C07 (Section 13.8) is marked in its title, its text and its figure caption; its "The four stages are clearly visible" describes the constructed data and was left. C51 (Appendix A.5) is marked; its bracket wording differs from the series form, which the survey records without asking for a change.

## Checks

`python .build/series_check.py` with `PYTHONUTF8=1` and `KATEX_NODE_PATH` set to the erisml-lib build kit, so that KaTeX runs:
- Before: "Geometric Cognition: 22 files, 129,775 words — 0 hard defect(s), 35 candidate(s)"; KaTeX 1,987 snippets, 0 failures; 497 cross-references, 0 dangling; 23 pages, 0 broken internal links.
- After: "Geometric Cognition: 22 files, 130,159 words — 0 hard defect(s), 35 candidate(s)"; KaTeX 1,987 snippets, 0 failures; 511 cross-references, 0 dangling; 23 pages, 0 broken internal links. Each reference added here to another volume names the work beside the number ("*Geometric Communication* (Section 14.5.3)"), the form the checker reads as a reference to another work.
- The candidates are the same 35 as before (only the checker's suggested spellings for two existing candidates differ between runs).

## Still open

1. **The E2 recovery set** (Still open 1 of 2026-11-26). The front matter now names the difference; which set is right needs the E2 run record (per-model t, flip rate and recovery rate).
2. **Which run each volume reports for A1.** This volume gives warning recoveries of 42, 38, 40, 35 and 37%; *Geometric Communication* gives 36, 14, 33, 50 and 33% from counts of 3 to 14 displaced verdicts. Needed: the A1 run records (G5; no value chosen).
3. **The other passages that state a mechanism of the ceiling as fact, or the ceiling as a bound**: Sections 2.6 and 2.7, 6.13, 10.3, 12.7, 12.9, Technical Appendix 12B, 15.9 and Appendix D ("structural limit of control architecture"). They are the survey's rows C15, C17, C26, C28, C30, C44 and C47 (V15, UNCLEAR or HOME), which this pass was not to touch, and Appendix D's notation table. Needed: the author's ruling on the ceiling (survey ruling 2) at the move.
4. **Section 15.11.** Whether the analysis was run. If it was, its record; if not, a statement that its numbers are hypothetical, as in Section 3.11.
5. **Chapter 9, running example.** "Over the past four chapters she has measured the cognitive manifold (Chapter 3)" refers to the hypothetical fMRI session as a measurement. It is a sentence, not a survey row, and the box is not one of the seven with an invented study, so it was left. A word ("mapped, in the illustrative sessions of Chapter 3,") would settle it.
6. **Preface, line 17: "neither of which had anything to do with morality".** Both tracks present moral scenarios: Section 10.2 (the distractors are "morally irrelevant by construction" and the judgment is "of the same moral facts") and Section 6.5 ("moral severity estimation"). Found while repairing the sentence and not changed, as it is not among the items of this pass. Needed: the author's wording.
7. **Section 2.11, the Greene citation.** It says Greene's studies (2001, 2004) found greater dlPFC and ACC activation for "personal" dilemmas. As I recall the papers, the 2001 study reported greater activity in emotion-related regions for personal dilemmas and relatively greater dorsolateral prefrontal and parietal activity for impersonal ones, and the 2004 study tied ACC and dlPFC activity to difficult personal dilemmas. This was not checked against the papers here, so the text was not changed. Needed: a reading of Greene et al. (2001), *Science* 293, 2105-2108, and Greene et al. (2004), *Neuron* 44, 389-400.
8. **Chapter statements above the ledger's grade** (Still open 4 of 2026-11-26), among them Section 12.9 ("confirms that the ceiling is a property of the System 1--System 2 interface"), Section 11.10, Section 3.10 and Section 17.8. Unchanged. Needed: the author's decision whether to bring the chapters' wording to the ledger's classes.

## Added on review (2026-11-29)

- Item 2's comparison of recovery sets said the Chapter 6 rates have "mean 37%". Chapter 6
  prints three E2 recovery rates (20%, 73% and 20%, Section 6.9), whose mean is 37.7%. The
  text now reads "mean about 38% over the three models that chapter prints". The Chapter 11
  set (52, 73, 45, 48 and 20%, the E2 table of Section 11.3) averages 47.6%, which the text
  gives as "about 48%".

## Added on review (2026-11-29): the run records

- **The sentence of rule G5** (survey of 2026-11-26) said "the run records are not published". The executed Kaggle notebooks of at least the E2 run behind the 6.8 sigma (`agi-hpc/benchmarks/executive_functions/executive-functions-benchmark-task-v4.ipynb`) and the A1 run behind the 4.6 sigma (`agi-hpc/benchmarks/attention/attention-benchmark-task-v5.ipynb`) are public, with their printed per-model output; other runs that volumes report are not. The clause now reads "only some runs' printed outputs are published (the executed notebooks in the `agi-hpc` repository, `benchmarks/`)". Found by the repair of *Geometric Reasoning* (its record, item on the ~38% figure).
