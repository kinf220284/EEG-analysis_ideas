# **Tab 1**

# **Pose-Invariant Facial Action-Unit Coding via Multi-Camera Frontalized Reconstruction for Naturalistic Dyadic Interaction**

# 

Ruojun (Kay) Sun1,2, Adam E. Friedman3, Katherine Dokholyan3, Karmiella S. Ferster3, Gaurav H. Patel1,2, Cheryl M. Corcoran3, Muhammad A. Parvaz3, Jack Grinband1,2

1. Department of Psychiatry, Columbia University, New York, NY  
2. New York State Psychiatric Institute, New York, NY  
3. Department of Psychiatry, Mount Sinai, New York, NY

# 

# 

**Working framing for this draft**

> * The pipeline is the primary contribution; FaceScape and another 4D head (Femco i think) dataset simulation are validation.  
> * Present the full intended pipeline, annotated mature vs. in-flight.  
> * Lock the shape of the claims; magnitudes stay as marked placeholders pending the re-derivation.  
> * Im still looking for room for improvement when it comes to the pipeline aka the recon gain.

## **Target and venue**

> * **Preprint:** bioRxiv (optional arXiv cross-post).  
> * **Primary journal targets:**   
> *  (Psychonomic; methods for behavioral science)   
> * **Not IEEE TAC/TPAMI as primary:** the contribution is a validated system and not pitching it as a computer vision new algorithm. It is method innovation serving behavioral measurement purposes.

## **Objective**

Facial action units (AUs) are a standard moment-to-moment readout of facial behavior in social-neuroscience and computational-psychiatry paradigms, such as  hyperscanning and naturalistic dyadic interaction. Yet, these paradigms typically record freely-moving heads with a single frontal camera. When the subject turns away from the front camera, their features change and compress, providing less information for FACS encoding and leading to a falling accuracy of AU classifications. We developed and validated a multi-camera pipeline that reconstructs a 3D textured mesh per timestamp per subject’s face, making it possible to rasterize a pose-invariant frontal view of the face therefore from four synchronized cameras recording the subject. We quantify the AU-recovery advantage of that reconstruction over a single front camera as a function of head off-axis angle. 

//The central claim: reconstruction-based frontalization holds AU-intensity correspondence to a frontal reference roughly flat across head angle within a pose pocket *cuz everything collapse including our pipeline if the subject turns their head up and down beyond 45deg which leaves very small surface to see all in all*. while a single camera collapses off-axis, so its advantage grows monotonically with the fraction of time the head is off-front: a regime that dominates natural conversation, and the one where fixed-camera setups fail most for the very populations (autism, social anxiety, schizophrenia) that motivate the work.This work furthermore can characterize the clear gaze aversion behavior via eyeball movement or head pose movement.

**Central hypothesis (falsifiable form, from the P12 sim spec).** Fusion-render AU recovery exceeds the single-front-camera baseline by a margin that grows with head off-axis angle (recon-gain \> 0 and monotone-increasing in |angle|). Built-in negative control: recon-gain must be ≈ 0 near frontal — a large positive gain at 0° would signal a confound, not a win. It must beat three alternatives: a fusion artifact, an MP-detection-censoring artifact, and single-tool inflation.

## **Section outline**

> 1. Introduction  
> 2. Related work  
> 3. Methods (the full pipeline, maturity-annotated)  
> 4. Validation design (two arms plus the coverage bound)  
> 5. Results (shape locked; magnitudes as placeholders)  
> 6. Discussion and limitations  
> 7. Conclusion

Appendix A — SfN 2026 abstract (anchor, verbatim). Appendix B — claims register (settled vs. pending).

## 

## **1\. Introduction**

*Framing is settled and draftable now.*

> * **AUs as the behavioral readout.** AUs (FACS) index affect and are the currency of hyperscanning, naturalistic-interaction, and computational-psychiatry paradigms. Report AUs by FACS name and code, and L/R when supported — never bare codes.  
> * **The single-front-camera constraint.** Naturalistic paradigms record freely-moving heads with one frontal camera. Off-front head pose foreshortens features, so AU intensity is reduced or skewed and accuracy falls as the face turns. In conversation the head is in near-constant motion, adding noise and systematically biasing estimates.  
> * **The gap.** No existing setup recovers AU signal across the off-axis arc that natural conversation actually occupies. (This white-space — off-axis-only → frontalized recon → AU recovery vs. off-axis time — was confirmed unoccupied in the Goal-2 recon lit review.)  Learning based face reconstruction methods demonstrates failure patterns such as hallucinated face geometry and texture, FLAME template overfitting that changes face expressions, and randomized collapse.  
> * **Contribution.** (a) A four-camera off-axis capture-and-reconstruction pipeline that renders a pose-invariant frontal view for AU reading per subject. (b) A measurement: AU-recovery (recon-gain) vs. head off-axis angle, cross-validated on two independent detectors (OpenFace and subset with human FACS raters) on public multi-view data (FaceScape and another dataset i just got access to and am trying with), with recon viz results also demonstrated in paper with our live rig for proof. (c) A ground-truth-free per-vertex reliability gate (P6) that governs which views/vertices are trusted in the fusion — in-flight, validated on dataset with no temporal information.  
> * **Why it matters.** Lifts a longstanding constraint on facial-expression analysis in the wild; the clinical target is partner-aversion populations (autism, social anxiety, schizophrenia) where a fixed camera fails most; it opens micro-expression and interpersonal-synchrony analysis in dyads.

## **2\. Related work**

*To populate from the lit-review artifacts already on disk.*

> * **Pose-robustness of AU detection.** How OpenFace, LibreFace, and Py-Feat degrade with head pose; HOG vs. deep substrate, and why cross-tool validation matters.  
> * **Multi-view face capture and frontalization.** Calibrated multi-view backbones (TEMPEH/MOCHI), visibility-weighted fusion, anchor-frame drift control (Beeler); why learned single-view 3DMMs (DECA/MICA/EMOCA) and SfM-MVS (VGGT/COLMAP) fail on this rig’s wide baselines and textureless skin. Position ours as calibrated-multi-view plus selective photometric correspondence. Im wondering how extensive i should be going into the failure patterns encountered or just give 1 liner and viz examples on the above and perhaps some others  
> * **Surface correspondence, optical-flow drift, and re-anchoring.** DIC patch-size laws (SSSIG; bias ∝ curvature × window); anchor-frame drift cures (64–82% endpoint-error reduction across flow algorithms). \-- method specifics with some math inspirations drawn from proved working or failure patterns on the same goal.  
> * **Hyperscanning and dyadic-interaction paradigms** and the freely-moving-head problem.

## **3\. Methods**

*The core deliverable: the full intended pipeline. Maturity legend — **Mature** \= built and validated; **In-flight** \= candidate / partially validated; **Unbuilt** \= specified, not yet built.*

| \# | Stage | What it is | Maturity |
| :---- | :---- | :---- | :---- |
| 1 | Capture | 4 cameras/subject, hardware-triggered \<1 ms, 50 fps, BayerRG8, eye-level ±10–15° arc at ±50–65° | Mature |
| 2 | Calibration | Per-subject ChArUco intrinsics/extrinsics; ccm; per-take extrinsic bundle-adjust refit (cameras drift between calibration and take) | Mature (operational caveat) |
| 3 | Head pose / registration | B3-chained rigid registration to a common frontal pose (temporal, not per-frame) | Mature |
| 4a | Correspondence — base | MediaPipe-478 detection \= the default correspondence | Mature |
| 4b | Correspondence — photometric | Mesh-coupled ZNCC tracking on the MP mesh, gated fallback where reliability trips | In-flight |
| 4c | Routing (P7) | Per-vertex decision: MP-alone vs. photometric | Built and ablated but still adjusting and exploring |
| 5 | Reliability gate (P6) | Per-vertex R (cross-cam reprojection) \+ A (rigid-shape deviation) → vertex weights | Validated and ablated. Trying some other optimization/composite gate structures still |
| 6 | Triangulation \+ geometric BA | 4-view DLT → bundle adjustment, weighted by P6 confidence | Mature but with the changing step 7, geometric BA is an optional step or perhaps might move into 7\. |
| 7 | Photometric BA (k=3/5) and texturization | Bundle adjustment done or rather adam iteration to optimize the reward: reproj+err/(1+aniso) Again function still changing. Texturization then happens in a weighted way blending matched patches together. | In-flight with ablations and past perceptual verification step needing AU based eval |
| 7.5 | Frontal render | sota\_ba::frontalize\_ba (frozen lmblend\_slice \+ BA mesh) | Mature |
| 8 | AU readout \+ recon-gain | OpenFace \+ human encoder, per-tool/per-AU; recon-gain vs. off-axis angle | Protocol mature; numbers pending \*\*we need human encoder for a subset |
| 9 | Coverage envelope (P12/G2) | Resolution-aware ≥ 2-camera bound on where the claim is valid | In-flight |

### **3.1 Capture rig — Mature**

> * Eight FLIR Blackfly S BFS-U3-16S2C (global shutter, 1440 × 1080), arranged as two four-camera clusters — one per subject, dyadic.  
> * Per subject: four cameras on an eye-level arc, ±5–15° elevation, ≈ 110° span in yaw, 7–9 ft operating distance   
> * 50 fps; hardware-triggered (Teensy 4.1 / 4.0; Line0 falling-edge); \< 1 ms cross-camera drift; TriggerOverlap \= ReadOut; fixed exposure: 10ms. BayerRG8 saved raw; demosaic offline.  
> * Data-integrity gate (equal frame counts, no timestamp gap \> 30 ms): the “synced” rig can desync under USB bandwidth stress.also frame save log \+ faithful numbering mitigates the risk

### **3.2 Calibration — Mature, with an operational caveat**

> * Per-subject ChArUco intrinsics (calibrateCamera on matchImagePoints) plus pairwise extrinsics (stereoCalibrate, FIX\_INTRINSIC); dual-board mm auto-select.  
> * **\*\* a specific kinda trick of use case:** extrinsics drift between the calibration session and the take — cameras can move several cm. Fix: per-take extrinsic bundle-adjust to the face-take (gauge-fixed reference camera, K fixed, robust loss). Validated: held-out cross-cam LOO ≈ 10 → 3.4 px, holds wide across the take.  
> * Two independent per-subject coordinate frames (clusters face opposite subjects; no co-visible board), so per-subject frontalization only — no shared world frame (state as a scope limit in the Discussion).  
> * Color: the ColorChecker CCM is a record-only stub (chart pending); WB via board-whites where no CCM exists.

### **3.3 Head pose / rigid registration — Mature**

> * B3-chained rigid-body registration aligns each timestamp to a common frontal pose (temporal smoothing; never per-frame frontal-basis-from-MP, which jitters). The method does need to pick a base anchor frame which is a process i haven’t automated yet. And to be addressed

### **3.4 Correspondence — the enhanced stage (photometric tracking on top of MP points)**

This is the stage that replaces pure frontal\_geom. Three components:  
**3.4a — MP-468 detected correspondence (Mature, the default).** Per-camera MediaPipe 468/478 detection is the default correspondence; the frontal render is proven on it. An iris/refined 478-vs-468 adversarial check (P9) is still unbuilt — iris points ride the moving pupil, so they are suspect for photometric chaining and triangulation; the vertex-set choice is provisional pending it.  
**3.4b — Photometric mesh-coupled tracking (In-flight, gated fallback).**

> * Where reliability trips, a photometric matcher is layered on top of the MP points: per-camera LK regularized on the MP mesh graph, with structure-tensor weighting so confident/textured vertices hold their own match while ill-posed ones follow their neighbors.  
> * Validated on a segment (continuity ×1.87, cross-cam reprojection ≤ the independent baseline, AU-motion retention 1.0, operator confirmed “less distorted”).  
> * **Core unsolved problem:** chained LK has no re-acquire, so per-camera-inconsistent drift accumulates (a few px over tens of frames; rigid-region residual ≈ 8 mm photometric vs. ≈ 3 mm MP), cross-cam BA cannot reconcile it, and the fused mesh deforms into an invalid “alien” face. Trustworthy only for tens of frames after a fresh anchor.  
> * **Drift cure \= re-anchoring (Unbuilt):** literature-confirmed as the primary temporal-drift cure. Bounded-baseline recurrence anchors (P3) bound but do not reset accumulation (their anchors themselves drift); the drift-free reset is a pose-parametrized neutral-face template (P10). Fail-safe: with fewer than two confident camera-sources for a vertex, default it to the previous frame (never invent); freeze-on-loss and recover-on-return as the head yaws back.  
> * **Regional patch strategy (P11, candidate):** the robust, face-independent signal-loss term is foreshortening (disparity gradient), not curvature; the matcher itself is a non-issue (fixed ≈ 15 px LK; do not oversize). Match failure is texture-driven. Surface rectification as a temporal-drift cure is dead (resampling destroys sparse skin texture — the aperture problem); cross-view rectification (P4a) is untested on our rig.

**3.4c — Correspondence routing (P7, Unbuilt, necessary).** A gate decides, per vertex, “MP-triangulation \+ geometric BA suffices” vs. “the photometric route betters the recon.” Hypothesis: where ≥ 2 cameras see a vertex with foreshortening below threshold (inside the usability envelope), MP ties or beats photometric, so MP is the default and photometry is the exception.

### **3.5 Per-vertex reliability gate (P6) — validated on synthetic true-GT; synthetic-only**

> * Ground-truth-free, per-vertex, reported as two separate axes (do not collapse to one score): **R** \= cross-cam reprojection error (primary; catches inconsistent drift where cameras disagree); **A** \= rigid-shape deviation from a template/anchor on non-mouth rigid regions (secondary; catches coherent drift where all cameras agree on a wrong point, closing R’s blind spot).  
> * Preconditioned on coverage (≥ 2 reliable cameras). Validated on synthetic true-GT (freeze recon → move virtual cameras → real MP on renders → re-triangulate vs. the frozen mesh): R beats pose and a per-region MP-error oracle across tested regimes; A is a weaker, run-sensitive secondary. Scope: frontal-standard reference (not anatomical truth), synthetic-only, cannot exercise coverage-loss.  
> * **Wiring:** the per-vertex R/A feed as vertex weights into the renderer — this is the keep/drop and weight-by-reliability retention mechanism. The renderer already accepts these weights; with no weights it reproduces the frozen path exactly.

### **3.6 Triangulation \+ geometric bundle adjustment — Mature**

Four-view DLT triangulation of the corresponded vertices → geometric BA, weighted by the P6 per-vertex confidence.

### **3.7 Frontal render — Mature**

> * Driver: recon\_prep/sota\_ba.py::frontalize\_ba() (core diag\_nose.render\_internals; frozen lmblend\_slice \+ geometric-BA mesh; L-only align, sig-off, tri\_vis, area\_softmax).  
> * Per-vertex Gouraud shading preferred over UV-texture bake (cleaner under occlusion).  
> * Output: a 2D frontal-face image per timestamp for AU reading.

### **3.8 AU readout and the recon-gain metric — protocol Mature; numbers pending**

> * Detectors: OpenFace 2.2.0 (anchor) plus human encoder for a randomized subset (need to include some temporally sequential stuff. Report each detector separately over a validated AU panel; never a pooled cross-tool r, and never pool across AUs.  
> * Metric: recon-gain \= fusion-render AU − single-front-camera AU, vs. head off-front angle. Atomic unit \= (identity, expression, head-angle, distance, AU, tool).  
> * Ground truth is the frontal standard (nearest-front camera / true-frontal render), not FACS truth — the instrument is not truth.

### **3.9 Coverage envelope (P12/G2) — In-flight**

> * Resolution-aware bound: the head-pose × camera-placement region where ≥ 2 cameras usably see ≥ X% of the AU-region vertices. Coverage is a necessary precondition that bounds where the recon-gain claim is legitimate — never reported as recovery.  
> * Per-camera visibility field swept once; any four-camera rig’s ≥ 2-camera coverage \= sum-and-threshold (linear). Actual recon/AU quality is measured on selected rigs (nonlinear).

## **4\. Validation design**

Two arms; the FaceScape arm is being re-run under the P12 sim spec.

### **4.1 Synthetic / public multi-view arm — FaceScape AU-recovery-at-distance simulation**

*Governed by the 2026-07-09 P12 sim spec; numbers pending an unrun simulation.*

> * Substrate: full-fidelity (≈ 2M-vertex mesh \+ 4K texture). Restrict to subjects 1–359 (eye-mosaic constraint on 360–847). Verify metric scale on load.  
> * Render true-pixel-scale through a proper rasterizer into a real 1440 × 1080 virtual sensor at the actual operating distances {7, 7.5, 8, 8.5, 9 ft} (plus ≈ 1.5 m as a near reference), so the face occupies its true ≈ 130–160 px — no canvas normalization (the prior resolution-blind pass was retracted). Minimal (flat/albedo) shading unless the realism gate demands more.  
> * Sweep yaw 0–60° and pitch 0–40°; n \= 5–10 identities × seeds first (no n \= 1 cells). The first question is generalization — do identities agree, or is between-subject variance the story? Report the distribution, not a pooled mean.  
> * Three gates before any number is trusted: **G1** \= the recon-gain-vs-angle curve (deliverable); **G2** \= the resolution-aware coverage envelope (bound); **G3** \= realism validation (load-bearing) — does MP degrade on true-scale renders the way it degrades on FaceScape’s real multi-view images at matched face-pixel-size? G1/G2 are valid only inside the regime where G3 holds.  
> * Ceiling \= AU on the true-frontal render of the same head (the frontal standard, not an ideal 1.0). Error is measured against the FaceScape scanned mesh (anatomical truth); MP is the failure source, not the reference.  
> * *Prior pass, being superseded:* the SfN abstract cited FaceScape 18 subjects / 20 expressions / ±70°.

### **4.2 Live dyadic rig arm**

> * Three subjects, four sessions, ≈ 25 min of live dyadic conversation on the real rig.  
> * Real recon-gain vs. off-front angle, per tool. AU45 (Blink) is the strongest cross-tool AU (see the claims register).  
> * Confounds to state: off-axis-GT takes make “fusion minus best rig camera” a confounded secondary (clean only on front-GT takes); subjects with calibration issues are excluded.

## **5\. Results**

The shape is the claim; every magnitude below is a placeholder. Headline magnitudes are being re-derived under the P12 sim (unrun) and a pending ceiling re-definition. Provisional SfN-era values are shown so the prose can be drafted, but they are not final and must be replaced from the sim outputs and the live-rig re-run before submission.

> * **5.1 Single-camera collapse off-axis.** AU-intensity correlation with a frontal reference falls sharply as the head turns. *Provisional: to ≈ 10% of the near-frontal value by 45–60°.*  
> * **5.2 Reconstruction holds ≈ flat across angle.** Frontalized recon retains most of the near-frontal ceiling across the arc. *Provisional: ≈ 80% of ceiling; ≈ 8× single-camera at large angles.*  
> * **5.3 Recon-gain grows monotonically with off-axis angle** (built-in control: ≈ 0 at frontal). *Provisional recon-gain (render r − front r): ≈ −0.20 at 0–15°, \+0.45 by 30–45°, \+0.63 by 45–60° (OpenFace \+ LibreFace; Py-Feat \= noise floor).*  
> * **5.4 Cross-tool consistency.** The shape reproduces on OpenFace and LibreFace independently; AU45 (Blink) strongest. *Provisional: OF r \= 0.94 / partner r \= 0.92.*  
> * **5.5 Coverage envelope.** The pose × placement region where the claim is valid (G2), with the censoring / MP-dropout fraction reported per (angle, distance) — never compute the curve on MP-success cells only.  
> * **5.6 Between-subject variance** as a first-class result, not hidden in a pooled mean.

## **6\. Discussion and limitations**

> * Implications for naturalistic AU coding; the off-front-time integration argument (net advantage significantly positive in the mostly-off-front conversational regime).  
> * Clinical translation: partner-aversion populations (autism, social anxiety, schizophrenia) where fixed cameras fail most.  
> * **Limitations (state plainly):** (a) two independent per-subject frames, no shared world frame, so 3D dyad geometry (relative head pose, gaze-in-space) is not recoverable without a separate cross-cluster step; (b) static-expression scope in the sim — conversational expression dynamics untested; (c) simulation is not real capture, so claims are scoped to the G3 validity domain (render ≈ real); (d) correspondence drift, re-anchoring (P3/P10), and routing (P7) are ongoing — the photometric fallback is validated on-segment, not broadly; (e) the P6 gate is synthetic-validated only (cannot yet exercise coverage-loss; A is a weak secondary); (f) calibration drift requires per-take BA, and the color CCM is pending.  
> * **Future work:** a real 7–9 ft capture cross-check; a RenderMe-360 AU-label anchor; the drift-free template reset; broad-data confirmation of the gate on real takes.

## **7\. Conclusion**

A calibrated four-camera off-axis pipeline recovers AU signal across the head-pose arc that naturalistic interaction occupies, with an advantage over a single front camera that grows with off-axis time — enabling reliable AU measurement in freely-moving, partner-facing dyadic conversation.

## **Numbers status (single source of truth for what is pending)**

**Pending before submission:**

> * P12 AU-recovery-at-distance sim executed (S0–S6) → the §5.1–5.3 magnitudes and coverage.  
> * Ceiling definition finalized (operator) → the §5.2 “% of ceiling” language.  
> * Live-rig recon-gain re-run plus cross-tool table → §5.4.  
> * Censoring / MP-dropout map per (angle, distance) → §5.5.  
> * Final FaceScape N (identities) and angle range for §4.1 (5–10 first; ±70° was the prior pass).

**Locked (safe to write now):**

> * Objective and central hypothesis (including the ≈ 0-at-frontal built-in control).  
> * The pipeline architecture (§3) and its maturity annotations.  
> * The recon-gain metric definition (fusion − single-front, vs. off-axis; per-tool, per-AU).  
> * Cross-tool discipline (OpenFace \+ LibreFace separate; never pooled).  
> * The qualitative shape: single-camera collapses, recon holds ≈ flat, gain grows with angle.

## **Appendix A — SfN 2026 abstract (anchor document, verbatim)**

**Title:** A multi-camera reconstruction pipeline for pose-robust facial action-unit coding in naturalistic interaction.  
Facial action units (AUs) provide a moment-to-moment readout of facial behavior that indexes affect, used in social-neuroscience and computational-psychiatry paradigms such as hyperscanning and naturalistic interaction studies. These paradigms record freely-moving heads of subjects, traditionally with a single frontal camera. However, off-front head pose foreshortens features and reduces or skews the AU signal, so accuracy falls as the face turns away. In natural conversation the head is in near-constant motion, adding noise and systematically biasing AU estimates.  
To address this, we built a pipeline that reconstructs a frontal view of the face regardless of head pose. Four cameras record at 50 frames per second from an eye-level arc (±5–15° elevation) with hardware triggers to ensure under 1 ms drift. At each timestamp, we triangulate detected facial points across the 4 synchronized views into a textured 3D face. Rigid-body registration aligns each timestamp’s reconstruction to a common frontal pose. We project a 2D frontal-face image per timestamp for AU reading.  
We found that with a single camera, AU estimates grew increasingly biased as the head turned: their AU-intensity correlation with a frontal reference fell to about 10% of its near-frontal value by 45–60°. We then tested our pipeline on public multi-view data (FaceScape: 18 subjects, 20 expressions, rotation to ±70°) and on live dyadic conversation recorded with our rig (3 subjects, 4 sessions, ≈ 25 min). Our 3D reconstruction projected front face held this correlation stable across angles, retaining about 80% of its near-frontal ceiling. At large angles the reconstruction’s correlation is roughly eight times that of a single camera, consistent across two independent detectors (OpenFace, LibreFace) and a broad AU set.  
This pipeline lifts a longstanding constraint on facial-expression analysis in the wild, enabling reliable AU measurement in natural, freely-moving interaction. A particularly relevant target is populations characterized by partner aversion, such as autism, social anxiety, and schizophrenia, where a fixed camera fails most. It also quantifies head motion and facial geometry in natural dyadic interaction, opening a path toward micro-expression and interpersonal-synchrony analysis.

## **Appendix B — Claims register (settled vs. pending)**

**Settled / green-lit** (DS review):

> * Recon-gain grows with off-axis; survives conservative reanalysis (BCa, LOSO, per-subject sign test); no GT leakage.  
> * 2D multi-view fusion is the winning recon tier on this rig; 3D single-view and SfM-MVS (DECA/MICA/VGGT/COLMAP) collapse on wide baselines and textureless skin.  
> * AU45 (Blink) is the strongest cross-tool AU.

**Required hedges (do not overclaim):**

> * Drop AU45 from the FaceScape breadth claim (the partner detector is absent there).  
> * Report the shape and the dyadic-regime net \> 0; do not headline a precise off-front crossover fraction (it swings with the “front” threshold).  
> * Report BCa plus a conservative crossover; matched ceiling plus CCC.  
> * LibreFace at 30–45° is a soft link (per-subject sign test only 11/16).

**Separate arm — do not conflate as the spine baseline:** the synthetic MCF arm (multi\_view\_au\_fusion\_method.py::run\_v2\_0\_final) gives MAE 0.321 vs. 0.544 single-cam on subj1\_3cam. That is its own arm, not the sota\_ba render-spine number.

# **Draft Outline post discussions**

From GPT: 

For Nature Methods, I would build the paper around four pieces of evidence:

1. **Establish the measurement problem quantitatively.** Show AU-by-AU degradation as a function of yaw, pitch, perhaps distance/occlusion, and demonstrate that the problem occurs across OpenFace, LibreFace, and ideally another contemporary model. Crucially, distinguish attenuation/noise from systematic distortion.  
2. **Show that frontalization solves it.** Your FaceScape experiment is excellent for this because you have simultaneous views of the same underlying expression. Show performance across subjects, AUs, expressions and ±70° head pose, with held-out data wherever applicable.  
3. **Benchmark against alternatives.** This is probably essential for Nature Methods. Compare single-camera analysis not just with your full pipeline but with plausible alternatives: conventional 2D alignment, perhaps direct multi-view averaging/fusion, and modern pose-robust facial-analysis approaches. The question editors will ask is, "Why reconstruct the face in 3D rather than use a better neural network?"  
4. **Demonstrate that the measurement difference matters biologically/behaviorally.** This doesn't necessarily require a large autism study. For example, show that during real dyadic interaction the conventional approach produces apparent AU changes that are actually driven by head orientation, whereas frontalization recovers facial responses or interpersonal coupling that would otherwise be obscured.

## **NATURE METHODS PAPER OUTLINE TEMPLATE \+ REQUIREMENTS**

Target: multi-view off-axis face capture \-\> frontalized reconstruction \-\> AU recovery

Tags: 

\[MUST\] \= reject/desk-reject risk without it. 

\[STRONG\] \= reviewers will ask.

\[NICE\] \= strengthens, not required. 

\[FALLBACK\] \= if the full version isn't reachable.

\===============================================================================

### **0\. FIT GATE: decide this BEFORE writing a word**

\===============================================================================

Nature Methods publishes A NEW TOOL OTHER LABS WILL USE, not a new finding.

Three things must all be true, and the paper must argue each explicitly:

\[MUST\] NOVELTY OF METHOD, not of result. The contribution is the pipeline/harness, and the claim is "this measures X better/at all, where before you couldn't."

\[MUST\] GENERAL UTILITY. Someone else's lab, someone else's rig, someone else's subjects. If it only works on your 8 cameras in your room, it's a specialized-journal paper.

\[MUST\] QUANTITATIVE SUPERIORITY over the current standard practice, measured on a defined benchmark with error bars. "Ours is different" is not publishable; "ours recovers N% more AU variance at \>40 deg yaw, p=..., n=... subjects" is.

\[STRONG\] Send a PRESUBMISSION ENQUIRY (abstract \+ 1 figure \+ cover paragraph).

Free, fast, and tells you whether the editor sees a methods paper or a psychology paper. Do this before spending months on figure polish.

\===============================================================================

### **3\. RESULTS reference (5-7 subsections, each \= one display item, each titled as a CLAIM)**

\===============================================================================

Canonical NM ordering: what it is \-\> is it right \-\> is it better \-\> when does it break \-\> does it generalize \-\> what did it discover.

#### **R1 METHOD OVERVIEW \+ PIPELINE.**

Fig 1: rig geometry, data flow, the reconstruction/frontalization stages, the AU readout. Enough for a reader to reimplement the concept. Also state throughput/compute cost here (per-frame seconds, hardware).

#### **R2 GROUND-TRUTH VALIDATION (accuracy against known truth).**

Ground truth must be \*known\*, not "the other camera's guess":

\- Synthetic arm: parametric face model with known AU/expression parameters rendered through the true rig geometry, degraded to match real image statistics (noise, blur, resolution, Bayer, exposure). Report the domain-gap measurement, don't assume it away.

\- Real arm: FACS-coded or instructed-expression takes; and/or a held-out true-frontal camera as reference.

\[MUST\] Report geometric accuracy (mm) AND the downstream measure (AU correlation/CCC). Geometry that doesn't move AU is a null result, say so.

\[MUST\] Domain-gap quantification between synthetic and real is a named analysis, with its own panel. Reviewers will not accept synthetic-only claims.

#### **R3 BENCHMARK VS ALTERNATIVES (the "is it better" panel).**

   Baselines, all run by you on the same frames:

     \- AU tool applied directly to the raw off-axis camera (the honest status quo).

     \- AU tool on the best single camera available.

     \- Monocular 3D-recon frontalization (\>=1 published method).

     \- Multi-view learned recon (\>=1 published method).

     \- Your method.

\[MUST\] Same data, same AU extractor, same frames, paired stats.

\[MUST\] Two independent AU extractors, reported jointlyone tool alone is known inflation risk and reviewers increasingly know it.

\[MUST\] Effect sizes with CIs and exact p; subject as the unit of analysis (mixed-effects model with random intercept per subject/take), not frame-level n.

#### **R4 \[MUST\] THE DOSE-RESPONSE / SCOPE CURVE your headline.**

   Gain vs off-axis fraction (or vs yaw magnitude). Show the crossover: the angle

   below which the method is unnecessary and above which it is required. A method

   paper that states its own break-even point is trusted; one that claims uniform

   superiority is not.

#### **R5 \[MUST\] ROBUSTNESS / SENSITIVITY ABLATIONS.**

   Camera count (4 \-\> 3 \-\> 2), angular configuration, calibration error injection,

   camera dropout, illumination, image noise/resolution, occlusion (hair, glasses,

   hands, partner's head). Each one is a "can I use this in my lab?" question.

   Deliver a defaults table: recommended \#cameras, angles, resolution, fps.

#### **R6 \[MUST\] GENERALIZATION.**

   Held-out identities; demographic spread (skin tone, age, sex, facial hair,

   eyewear) â€” NM reviewers now ask about skin-tone coverage explicitly for face

   methods; ideally a second rig, second room, or a public multi-view face dataset

   you never tuned on. \[STRONG\] External dataset \> your own held-out split.

#### **R7 \[STRONG, often what wins acceptance\] APPLICATION / DEMONSTRATION.**  

A real result the method makes possible: e.g. AU dynamics during natural dyadic conversation, mimicry/synchrony that is invisible to single-camera AU. Doesn't need to be a complete psych paper, it needs to prove the tool yields science.

\[MUST\] FAILURE MODES 

stated by you, as a labeled subsection or panel. Where it breaks, what it does when it breaks (fails loudly vs silently), and how a user detects the failure. Silent failure modes must be disclosed.

\===============================================================================

### **4\. DISCUSSION  (\~3-4 paragraphs, short)**

\===============================================================================

\[MUST\] P1 â€” What is now measurable that wasn't.

\[MUST\] P2 â€” Honest limitations: cost/complexity of the rig, calibration burden,

       compute, subject count, what the ground truth does and doesn't certify,

       residual domain gap.

\[STRONG\] P3 â€” Comparison to where the field is going (does a cheaper 2-camera

       version work? does it fold into existing pipelines?).

\[STRONG\] P4 â€” Adoption path: what a new lab needs to buy/build/run, and for how long.

NM discussions are short. No new data, no re-listing results.

\===============================================================================

### **5\. METHODS  (separate section, after Discussion; detailed, subsectioned)**

\===============================================================================

\[MUST\] Reproducible to the level that a competent lab could rebuild it:

   \- Participants: n, recruitment, demographics table, IRB/ethics approval body and protocol number, informed consent obtained, AND explicit consent for publication of identifiable face images/video.

   \- Hardware: cameras, lenses, sensor, resolution, fps, shutter type, sync hardware, trigger scheme, exposure, gain, raw format, cabling/bandwidth limits.

   \- Rig geometry: exact yaw/pitch/distance table, mounting, and the design rationale.

   \- Calibration: intrinsics/extrinsics procedure, target, reprojection error achieved, color calibration, focus/exposure verification, drift checks and re-calibration cadence.

   \- Session protocol: task, duration, instructions, lighting, number of takes.

   \- Preprocessing: demosaic, color transform, undistortion, sync verification and

     the data-integrity gate (dropped-frame / desync detection criteria).

   \- Reconstruction: full algorithm, all hyperparameters, initialization,

     convergence criteria, and every threshold with its value.

   \- Frontalization \+ rendering: camera model, texture handling, output resolution.

   \- AU extraction: tool versions, model weights, exact invocation, which AUs,

     intensity vs occurrence, any calibration/normalization applied.

   \- Synthetic harness: face model \+ version, expression/AU parameterization,

     identity sampling, rendering engine, degradation model and how its parameters

     were fit to real images.

   \- Statistics: model specification, unit of analysis, assumptions checked,

     multiple-comparison correction, software+versions, exact tests, exact p,

     effect sizes with CIs. Define every error bar in every caption.

   \- Compute: hardware, wall-clock per stage, memory.

\[MUST\] Every number in a figure must be traceable to a described procedure.

\[STRONG\] Analysis-plan discipline: state which analyses were pre-specified vs

         exploratory. Cheap to write, expensive to omit under review.

\===============================================================================

### **6\. MANDATORY STATEMENTS \+ COMPLIANCE**

\===============================================================================

\[MUST\] Data availability â€” where the data live, accession/DOI. Faces are

       identifiable human data: expect a controlled-access repository \+ data use

       agreement \+ a named access committee and a response-time commitment.

       "Available on request" alone is increasingly rejected.

\[MUST\] Code availability â€” versioned public repo, archived with a DOI (Zenodo or

       equivalent), OSI license, README with install \+ a runnable end-to-end

       example on sample data. NM may send the code to a reviewer. Include

       environment pinning and expected runtime/outputs.

\[MUST\] Nature Portfolio Reporting Summary (life-sciences form), completed.

\[MUST\] Ethics/IRB statement, consent statement, consent-to-publish for images.

\[MUST\] Author contributions (CRediT), competing interests, funding,

       acknowledgements.

\[STRONG\] Preprint (bioRxiv/arXiv) \+ a demo dataset \+ a short "how to build this

         rig" supplementary doc. Adoption evidence helps at editorial triage.

\===============================================================================

### **7\. DISPLAY-ITEM PLAN  (design the figures first, then write around them)**

\===============================================================================

Fig 1 \[MUST\] Concept \+ pipeline \+ rig geometry. Must be readable in 10 seconds.

Fig 2 \[MUST\] Ground-truth accuracy: geometry AND AU, synthetic \+ real, with the

             domain-gap panel.

Fig 3 \[MUST\] Head-to-head benchmark vs published alternatives \+ status quo.

Fig 4 \[MUST\] Dose-response: gain vs off-axis time/angle, with the break-even point.

Fig 5 \[MUST\] Robustness grid (cameras, angles, calibration error, noise, occlusion).

Fig 6 \[STRONG\] Application: the science the method enables.

Extended Data (up to \~10): per-AU breakdowns, per-subject results, failure-mode

             galleries, calibration diagnostics, full ablation tables, qualitative

             reconstruction montages with the baselines side by side.

Supplementary: videos (side-by-side raw vs frontalized vs AU traces â€” very

             persuasive for this method), full parameter tables, rig BOM/CAD.

\[MUST\] Show raw/qualitative examples including a BAD case. Curated-best-frame

       figures read as evasion.

\===============================================================================

### **8\. TYPICAL BUILD ORDER  (not the reading order)**

\===============================================================================

 1\. Lock the claim in one sentence, with the number that would falsify it.

 2\. Define the benchmark: dataset, baselines, metrics, statistical model â€”

    BEFORE running the comparison.

 3\. Secure ground truth. This is the long pole; everything downstream inherits it.

 4\. Run the status-quo baseline first. If the gap is small, restructure now.

 5\. Produce Fig 4 (dose-response) early â€” it is the paper; if it's flat, pivot.

 6\. Ablations \+ robustness (cheap once the pipeline is frozen; freeze it first).

 7\. Generalization arm (new identities / new rig / external dataset).

 8\. Application arm.

 9\. Freeze code, write Methods from the frozen code, then Results, then Intro,

    then Abstract, Discussion last.

10\. Internal red-team: hand the draft \+ code to someone told to break it.

11\. Presubmission enquiry (or earlier, at step 5).

12\. Preprint \+ Zenodo DOI \+ data deposit, then submit.

\===============================================================================

### **9\. REVIEWER ATTACK SURFACE â€” pre-answer these in the text**

\===============================================================================

\- "Your ground truth is synthetic; real faces differ." \-\> the domain-gap analysis.

\- "Your baseline is a strawman." \-\> use each competitor's official code \+ tuning,

  and say so.

\- "n subjects are too small." \-\> subject-level mixed model, per-subject effects

  shown individually, and a power/precision statement.

\- "The gain is from your renderer, not your geometry." \-\> a control where geometry

  is degraded but rendering is held fixed (and vice versa).

\- "Would 2 cameras / a webcam do this?" \-\> the camera-count ablation.

\- "Only works on your rig." \-\> the generalization arm.

\- "AU tool X is unreliable; you measured its noise, not your signal." \-\> two

  independent extractors \+ the extractor's own reliability floor reported.

\- "Off-axis frames are also lower quality â€” is this pose or image quality?" \-\>

  a control that separates medium/quality from viewpoint.

\- "Does it help downstream science?" \-\> the application figure.

\- "Can I run it?" \-\> code, container/env, sample data, runtime, defaults table.

\===============================================================================

10\. SCOPE FALLBACKS (if the full Article isn't reachable on the timeline)

\===============================================================================

\- Brief Communication: method \+ ground-truth validation \+ benchmark \+ dose-response.

  Drop the application arm and most ablations to Extended Data/Supplementary.

\- Resource/tool framing: lead with the released harness \+ benchmark suite as the

  contribution, with the recon method as one instance evaluated on it.

\- Adjacent venues with the same skeleton: Behavior Research Methods, IEEE TAFFC,

  Scientific Data (for the dataset), Imaging Neuroscience, PLOS Comp Bio.

  The outline above transfers; only the word budget and novelty bar change.

## **MANUSCRIPT SCAFFOLD: NATURE METHODS (ARTICLE FORMAT)**

Project: multi-view off-axis face capture, frontalized reconstruction, and action-unit recovery during natural dyadic interaction.

**HOW TO USE THIS SCAFFOLD**

\[\[LIKE THIS\]\] marks a number, name, citation, or decision you still need to supply. Search for the double bracket to find everything unwritten.

EVIDENCE NEEDED: lines state what a paragraph is spending. If you do not have it, the paragraph cannot stay. Delete these lines before submitting.

NOTE: lines are drafting guidance. Delete these before submitting.

Word targets are per section, main text only, excluding abstract, Methods, references, and captions. The total main text target is 3,000 to 4,000 words.

**Write in this order:** 

**figures first \-- those that i have have been embedded in results and some are pending to be added into methods,** 

**Methods,** 

**Results,** 

**Introduction,** 

**Discussion,** 

**Abstract, then Title.** 

### **TITLE PAGE**

Option A: Multi-view frontalization recovers facial action units during unconstrained face-to-face interaction. 

Option B: Action-unit measurement without a frontal camera. 

Option C: \[\[VERB\]\] \[\[MEASUREMENT\]\] from non-frontal views using a \[\[N\]\]-camera synchronized rig and \[\[METHODNAME\]\].

Authors: \[\[A. Author\]\] 1, \[\[B. Author\]\] 1,2, \[\[Senior Author\]\] 1\*

Affiliations: 1 \[\[Department, Institution, City, Country\]\]. 2 \[\[Department, Institution, City, Country\]\].

Correspondence: \[\[email\]\]  
**Pose-Invariant Facial Action-Unit Measurement using Sparse-view frontalization for Naturalistic Dyadic Paradigm**

Ruojun (Kay) Sun1,2, Adam E. Friedman3, Katherine Dokholyan3, Karmiella S. Ferster3, Gaurav H. Patel1,2, Cheryl M. Corcoran3, Muhammad A. Parvaz3, Jack Grinband1,2

1. Department of Psychiatry, Columbia University, New York, NY  
2. New York State Psychiatric Institute, New York, NY  
3. Department of Psychiatry, Mount Sinai, New York, NY

*Correspondence: kaysuninf@gmail.com*

### **ABSTRACT**

Target 150 words, unreferenced, five sentences.

Automated facial action unit (AU) measurement underpins quantitative research on \[\[affect, social interaction, clinical phenotyping\]\], but every widely used AU detector assumes a near-frontal view, so studies must either constrain participants' head position or accept unmeasured signal loss during exactly the periods when people are turned toward one another. Here we present \[\[METHODNAME\]\], which reconstructs a frontalized view of the face from \[\[N\]\] synchronized off-axis cameras and recovers AU estimates from that reconstruction. We validate against \[\[ground truth: parametric-model renders with known AU parameters, FACS-coded takes, or a held-out true-frontal camera\]\] across \[\[N\_SUBJ\]\] participants and \[\[N\_FRAMES\]\] frames, and show that AU fidelity improves by \[\[GAIN\]\] (\[\[confidence interval\]\], \[\[p value\]\]) relative to the single best available camera, with the gain scaling monotonically with the fraction of time the face is off-axis. The method retains \[\[X\]\] percent of its benefit with \[\[N minus 2\]\] cameras and generalizes to \[\[held-out identities, a second rig, or an external dataset\]\]. Applied to \[\[N\_DYADS\]\] natural conversations, \[\[METHODNAME\]\] reveals \[\[APPLICATION RESULT\]\], which is undetectable from any single camera.

Automated facial action unit (AU) measurement underpins quantitative research on \[\[affect and clinical phenotyping\]\], but detectors are trained predominantly on near-frontal imagery, and in face-to-face interaction each participant's frontal axis is occupied by the other, so studies either constrain head position or lose the frames in which social engagement is highest. We present \[\[METHODNAME\]\], which reconstructs a frontalized view of the face from \[\[N\]\] synchronized off-axis cameras and reads AUs from that reconstruction. Against known AU state across \[\[N\_SUBJ\]\] identities and \[\[N\_FRAMES\]\] frames, fidelity improves by \[\[GAIN\]\] over a conventional single camera (\[\[CI\]\], \[\[p\]\]), with the advantage growing as a function of off-axis time and crossing break-even at \[\[BREAKEVEN\]\] degrees. The method returns a valid reading on \[\[X\]\] per cent of frames against \[\[Y\]\] per cent conventionally, retains \[\[Z\]\] per cent of its benefit with \[\[N minus 2\]\] cameras, and transfers without refitting to an independent corpus and to held-out identities. Applied to \[\[N\_DYADS\]\] natural conversations it separates facial movement from head orientation, removing an apparent AU signal that single-camera measurement attributes to the face but that in fact tracks where the head is pointing.

### **INTRODUCTION**

*Target 600 to 750 words, four paragraphs, no heading, no subsections.*

Facial movement is a primary channel of human social signalling, and the Facial Action Coding System decomposes it into anatomically grounded action units that have become the standard currency for quantifying facial behaviour (Ekman & Friesen, 1978). Automated AU detectors have made that measurement tractable at scale \[\[OpenFace, Py-Feat, LibreFace (citations to be included)\]\], and they now underpin social-neuroscience and computational-psychiatry paradigms including hyperscanning and naturalistic dyadic interaction \[\[REF application areas\]\]. Those paradigms share a defining feature: two people orient toward one another, and their heads move freely.

That orientation is what breaks the measurement. Dyadic studies record each participant with a single camera placed as near-frontal as the partner's position allows (Cohn & Sayette, 2010; Girard et al., 2015; Palmero et al., 2021; Shore et al., 2023; Thorsson et al., 2024; Manelis-Baram et al., 2025), and the frontal axis is occupied by the other participant, so the camera is compromised by construction. The cost appears in these studies' own yields: 22 per cent of frames left uncoded for occlusion in a reference spontaneous corpus (Girard et al., 2017), a valid face in 0.43 to 0.63 of frames during clinical dyadic assessment (Manelis-Baram et al., 2025), and 75 per cent detection from a fixed camera against 100 per cent from a head-mounted one, attributed explicitly to the face turning away (Cheong et al., 2019). Where a screen rather than a person occupies the frontal axis, the same class of tools analyses 99.8 per cent of frames (Marx et al., 2025). The lost frames are not missing at random. People avert gaze for roughly a quarter of listening time and the large majority of thinking time (Doherty-Sneddon et al., 2012), aversion increases with cognitive load and improves recall rather than reflecting disengagement (Glenberg et al., 1998), head orientation during social viewing differs measurably in autism (Martin et al., 2018), and facial expression is itself produced far more readily in the presence of a partner than alone (Ruiz-Belda et al., 2003). Discarding off-axis frames therefore discards the moments of highest social engagement, and does so unevenly across the very populations these paradigms exist to compare.

Existing computational remedies address part of the problem. Monocular 3D face reconstruction recovers a canonical face from a single view (Feng et al., 2021; Danecek et al., 2022; Filntisis et al., 2023), but expression parameters are regressed from the same degraded evidence, and 3D shape features have been shown to match 2D appearance baselines on only a handful of action units while performing worse across the rest (Tellamekala et al., 2023). General-purpose multi-view reconstruction recovers geometry across wide baselines (Wang et al., 2024; Leroy et al., 2024; Wang et al., 2025\) but is not face-specific. Multi-view work aimed at action units either predicts the viewpoint and dispatches to a pose-specific single-view detector (Romero et al., 2018), or fuses views inside a jointly trained occurrence network alongside additional sensing modalities, where the view-only ablation contributes little of the reported gain (Chen & Dey, 2024). Better training also helps: a deep model trained across nine poses compresses the accuracy spread considerably (Niinuma et al., 2021), although its pose grid stops at 40 degrees. The closest hardware analogue, a ten-camera multi-angle facial database, analysed only its frontal view because that is where the detectors work (Namba et al., 2023). What no existing corpus permits is varying head pose while holding identity, expression, context and resolution fixed, so the causes of degradation can only be inferred rather than measured (Onal Ertugrul et al., 2020).

We built \[\[METHODNAME\]\]: eight hardware-synchronized global-shutter cameras, four per subject, arranged in a 120-degree arc about each participant's partner-facing axis so that no camera is frontal to either subject at any time, together with a pipeline that fuses the four views into a frontalized rendering from which standard AU detectors read out. We validate against known AU state on synthetic arms rendered through the measured rig geometry, and benchmark against a ladder in which each rung isolates one design decision, from a conventional single camera through to published reconstruction methods run on our own frames. Our central claim is that AU fidelity recovered from the reconstruction exceeds that obtained from a conventional single camera, and that the advantage grows with the fraction of time the subject is off-axis; the claim is falsified if the gain is indistinguishable from zero under a subject-level paired test, or if it does not increase with off-axis fraction. We report both the regime in which the method is required and the regime in which a single camera suffices, and release the code, calibration tooling, synthetic harness, and the screening statistic that lets a laboratory measure its own paradigm before building a rig.

### 

### **RESULTS**

Target 1,800 to 2,200 words total, six to seven subsections, each heading phrased as a claim.

#### **R1. Rig and pipeline for reconstructing a frontal view from off-axis cameras**

*Target 250 words. Supports Figure 1 \-* The design constraint and how the rig answers it. 

\[\[METHODNAME\]\] is built around a constraint specific to dyadic recording: each subject's frontal axis is occupied by their partner, so no camera can be placed there, and that space must stay clear for entry and seating while both subjects move their heads freely. We therefore place four global-shutter cameras per subject behind the partner, spanning a 120-degree arc about the partner-facing axis at approximately eye level, at yaw and pitch of (-60, \+12), (-20, \-12), (+20, \+12), and (+60, \-12) degrees, 0.9 m from the subject (Fig. 1a). Angles are defined relative to the fixed partner-facing axis of the rig, not to any instantaneous head pose. The configuration was selected by ablation (Methods). All eight cameras are triggered from a common clock at 50 frames per second with 10 millisecond exposure, giving cross-camera synchrony of 2.0 microseconds SD (worst-case excursion 8.2 microseconds; Methods).

![](figures/image1.png)

Fig-1.a Rig Camera Placement

The pipeline proceeds in four stages (Fig. 1b). Calibration and preprocessing validates each camera's intrinsics and extrinsics per session and sets white balance and exposure against the subject's skin tone. Anchor reconstruction selects an initial view pair, detects facial landmarks in each, and triangulates them into a sparse anchor surface covering the regions both views see well. Densification and refinement uses that anchor surface to guide photometric matching of small skin patches across the remaining views, extending correspondence into regions with no landmark detector labels. Frontalized rendering triangulates the refined correspondences into a dense mesh, textures each triangle from its source view, and renders from a virtual camera on the partner-facing axis. The pipeline runs at 2 s per frame on a 12-core workstation (AMD Ryzen 9 9900X, 64 GB RAM, NVIDIA RTX 5080\) with sharded parallel workers, and about 12 s per frame single-threaded.

![](figures/image2.png)

Fig-1.b Pipeline workflow

#### **R2. Frontalized reconstructions recover AU signal against known ground truth**

Target 400 words. Supports Figure 2\.

*Paragraph 1, the ground-truth design and why it is trustworthy.* 

And not optimising against centroids — the residual samples each triangle at 15 barycentric points, projects those same 3-D points into every source, and minimises cross-source disagreement. Vertices are the free parameters; the centroid never appears.

Validating AU recovery requires knowing the true AU state, which no in-the-wild recording provides. We therefore built a synthetic arm from the Ava-256 corpus, which is out of distribution for all three AU detectors evaluated here. Its meshes are metric and carry ground-truth geometry. Each identity and expression is rendered through the measured rig geometry at the same 0.85 m camera distance as the physical rig, then degraded to match its image statistics through a Gaussian point-spread function, Bayer mosaicing, read and shot noise, and demosaicing (Methods). The blur term was calibrated against real captures rather than chosen by hand, matching synthetic image sharpness to real (Laplacian variance 29 to 16.8 at sigma \= 0.5), and rendered resolution was matched to the rig's measured inter-ocular pixel count. We report the residual gap between synthetic and real image statistics explicitly (Fig. 2a).

![](figures/image3.png)

Fig-2.a

*Paragraph 2, geometric accuracy.* 

Frontalization returns a metric face surface, not only a frontal image, so the reconstruction is itself a measurement: head pose, surface deformation, and inter-landmark geometry are readable directly from it. We quantify surface accuracy on two independent synthetic arms. On FaceScape, reconstructed surfaces deviate from known geometry by a median of 3 mm ( p90 8 mm), measured as median per-point triangulation error against the ground truth mesh, across 17 x 13 pose cells spanning 20 identities and 20 expressions (Fig. 2b); \[\[these are development identities, and the held-out set (subjects 135-140) gives \[\[3.06\]\] mm\]\]. On Ava-256, the same frozen pipeline was applied without refitting across 3,072 cells spanning 12 identities, 4 expressions, and head poses to 55 degrees yaw and 45 degrees pitch in both directions, giving a median deviation of \[\[X\]\] mm (\[\[IQR\]\]; \[\[p90\]\] mm). Because no parameter was fitted, tuned, or selected on Ava-256, that arm measures cross-dataset transfer rather than in-domain fit. Accuracy is \[\[stable, or degraded by \[\[X\]\] mm\]\] beyond 40 degrees yaw, the regime the method exists to serve.

![](figures/image4.png)

Fig-2.b

*Paragraph 3, the downstream measure.* 

Reading AUs from the frontalized rendering yields \[\[r\]\] and \[\[CCC\]\] against the known AU state. To make that value interpretable we also report the ceiling: the same detector applied to a \[\[second\]\] frontal rendering of the ground-truth geometry, which bounds what any reconstruction could achieve given the detector's own error on a perfect input. The frontalized reading recovers \[\[X\]\] per cent of the ceiling (Fig. 2c), with the shortfall concentrated in \[\[upper-face AUs\]\] and \[\[lower-face, texture-driven AUs\]\] sitting closest to it. Fidelity is \[\[stable, or degraded by \[\[X\]\]\]\] across the pose pocket. We report OpenFace 2.2.0, LibreFace, and Py-Feat DetectorV2 separately (Fig. 2d), comparing each detector only against itself.

![](figures/image5.png)

![](figures/image6.png)

#### **R3. \[\[METHODNAME\]\] outperforms single-view and general-purpose multi-view alternatives**

*Target 350 words. Supports Figure 3\.*

*NOTE: the unit of analysis is subject/take, fitted as a mixed-effects model w/ random intercept per subject. Frame-level n inflates significance, is the one most common statistical objection to papers of this shape.*

![](figures/image7.png)

We benchmark against a ladder of six rungs, from a conventional single camera per participant, the standard arrangement in dyadic interaction research (Cohn & Sayette, 2010; Girard et al., 2015; Palmero et al., 2021; Shore et al., 2023; Thorsson et al., 2024; Manelis-Baram et al., 2025\) and the configuration this method replaces, through the best single view within the rig, direct combination of AU estimates read independently from all four cameras, a detector trained across head poses (Niinuma et al., 2021), and published reconstruction run on our frames with released code (EMOCA, Danecek et al., 2022; SPECTRE, Filntisis et al., 2023; VGGT, Wang et al., 2025), to \[\[METHODNAME\]\] (Fig. 3a). Each rung varies one design decision and holds the rest fixed. Because pose-trained AU pipelines in this lineage fit and frontalize monocularly (Toser et al., 2016; Jeni et al., 2016), the fourth rung traverses the same stages as the fifth and sixth, isolating the contribution of multi-view evidence from that of frontalization itself. No separate two-dimensional normalization rung is included, because the detectors register internally and several are trained on pose-augmented and frontalized views.

Because detection failure and measurement error are distinct failure modes that published evaluations tend to pool, we report three quantities for every rung, following established practice in selective prediction (Nadeem et al., 2009; Geifman & El-Yaniv, 2017\) and in instrument data-quality reporting (Kuntzler et al., 2021; Holmqvist et al., 2023). Coverage is the fraction of frames yielding a valid AU reading. Conditional fidelity is agreement with the reference on covered frames only. The composite is agreement over the full timeline with failed frames filled by the fallback a deployed pipeline would use, pre-specified before analysis. Reporting only the first discards measurement quality, reporting only the second rewards a method for discarding the frames it finds hard, and reporting only the third confounds the two.

\[\[METHODNAME\]\] achieved \[\[metric\]\] of \[\[VALUE\]\] (\[\[95 per cent CI\]\]) against \[\[VALUE\]\] for the conventional single camera (\[\[paired test\]\], \[\[statistic\]\] \= \[\[..\]\], p \= \[\[..\]\], n \= \[\[N\]\] subjects), and exceeded the strongest alternative rung (\[\[NAME\]\], \[\[VALUE\]\]) by \[\[DIFFERENCE\]\] (Fig. 3b). Coverage ranged from \[\[X\]\] per cent for the conventional single camera to \[\[Y\]\] per cent for \[\[METHODNAME\]\] (Fig. 3c), against yields of 22 to 100 per cent reported in comparable deployments (Girard et al., 2017; Cheong et al., 2019; Manelis-Baram et al., 2025; Marx et al., 2025). The ordering was preserved in \[\[M\]\] of \[\[N\]\] individual subjects (Fig. 3d) and under all three detectors (Fig. 3e). 

Decomposing the ladder attributes the gain to specific design decisions rather than to the system as a whole. Moving from the conventional camera to the best in-rig view buys \[\[A\]\], attributable to camera placement alone. Combining four independent AU readings buys a further \[\[B\]\]. Because averaging independent estimates reduces variance but leaves systematic error intact, the size of that step bounds how much of the off-axis penalty is random rather than systematic: \[\[a small step implies the penalty is dominated by pose-dependent bias, which no number of additional viewing angles can average away\]\]. Geometric reconstruction adds \[\[C\]\] beyond that. \[\[METHODNAME\]\] runs at \[\[T\]\] seconds per frame against \[\[T\]\] seconds for the strongest alternative (Fig. 3f), so the comparison is one of accuracy against compute rather than accuracy alone.

NOTES, 

\- Panel lettering assumes Fig 3a is the ladder schematic. Result panels shift accordingly: 3b fidelity, 3c coverage, 3d per-subject, 3e per-detector, 3f cost against accuracy.

\- Rung 4 availability is unresolved. Niinuma et al. (2021) compressed the nine-pose F1 spread to 0.587-0.625, the worst non-frontal pose only about 0.04 F1 below frontal, and that is the strongest published answer to "why not just a better network." If the model cannot be obtained, engage it in prose and note their grid stops at 40 degrees while this rig operates to 60\. Note also that Niinuma evaluates Procrustes alignment rather than full 3D frontalization, so the monocular-frontalization claim rests on Toser and Jeni, not on Niinuma.

\- Rung 5 selection principle: one monocular expression-focused method and one general multi-view method, chosen for strength rather than convenience. State the criterion in Methods.

\- The 22 to 100 per cent yield range spans different detectors, populations, resolutions and failure definitions. To present it as a range of reported yields, not as a controlled comparison.

![](figures/image8.png)

![](figures/image9.png)

![](figures/image10.png)

![](figures/image11.png)

#### 

#### **R4. The benefit scales with off-axis time, with a measurable break-even point**

Target 350 words. Supports Figure 4\. This subsection is the paper.

Paragraph 1, the dose-response. 

If the gain arises from recovering a pose-degraded signal, it should scale with how far the head is turned. Binning frames by off-axis angle, the advantage of \[\[METHODNAME\]\] over \[\[the conventional single camera\]\] rises from \[\[LOW\]\] below \[\[X\]\] degrees to \[\[HIGH\]\] beyond \[\[Y\]\] degrees (\[\[slope\]\] per 10 degrees, \[\[CI\]\], \[\[p\]\]) (Fig. 4a), and the same relationship holds when frames are binned by the fraction of a take spent off-axis rather than by instantaneous angle (Fig. 4b). The relationship is \[\[monotonic, or monotonic to X degrees then flattening\]\] and holds separately for \[\[lower-face and upper-face\]\] action units (Fig. 4c), with \[\[lower-face\]\] showing the steeper slope.

![](figures/image12.png)

Fig-4.a

![](figures/image13.png)

Fig-4.b

Paragraph 2, the break-even, stated as a recommendation. 

The curves cross at \[\[BREAKEVEN\]\] degrees off-axis (Fig. 4c). Below that point a conventional single camera is sufficient and \[\[METHODNAME\]\] adds cost without measurable benefit; above it, single-camera measurement forfeits \[\[X\]\] per cent of recoverable AU signal, and a further \[\[Y\]\] per cent of frames yield no reading at all. Coverage and fidelity degrade at different rates, with \[\[coverage falling away from \[\[A\]\] degrees while fidelity on surviving frames holds to \[\[B\]\]\]\], so a paradigm can be losing frames well before the frames it keeps appear degraded. We therefore recommend \[\[METHODNAME\]\] for paradigms in which participants exceed \[\[BREAKEVEN\]\] degrees for more than \[\[Z\]\] per cent of the session, and release the head-pose occupancy statistic and a screening script so a laboratory can measure its own paradigm before building a rig. The prevailing assumption that automated action-unit measurement is reliable to 15-20 degrees from frontal derives from seated multi-party paradigms whose own 95th-percentile yaw is 15.7 degrees, that is, from almost no observations beyond the threshold itself \[\[CITATIONS\]\].

![](figures/image14.png)

Fig-4.c

*EVIDENCE NEEDED: this figure requires takes that span the off-axis range with a valid reference at every level. If the high-off-axis takes have no frontal reference while the low-off-axis takes do, the curve is confounded with reference quality. Either design so that the reference is constant across bins, or build Figure 4 from the arm in which ground truth is exact at all poses and confine the real corpus to Figure 3 and the domain-gap panel.*

#### **R5. Robustness to camera count, geometry, calibration error, and image quality**

*Target 300 words. Supports Figure 5\.*

Removing cameras degrades \[\[metric\]\] gracefully: four cameras give \[\[VALUE\]\], three give \[\[VALUE\]\], and two give \[\[VALUE\]\] (Fig. 5a); \[\[N\_MIN\]\] is the smallest configuration at which the advantage over a conventional single camera remains significant. Angular configuration matters \[\[more, or less\]\] than count. The inner pair at plus and minus 20 degrees alone achieves \[\[VALUE\]\] while the outer pair at plus and minus 60 degrees alone achieves \[\[VALUE\]\] (Fig. 5b), identifying \[\[the inner pair as the correspondence baseline and the outer pair as extended coverage at extreme yaw\]\].

Injecting calibration error of \[\[VALUE\]\] millimetres in translation and \[\[VALUE\]\] degrees in rotation reduces \[\[metric\]\] by \[\[DIFFERENCE\]\] (Fig. 5c), implying a calibration tolerance of \[\[TOLERANCE\]\] that the per-session ChArUco procedure meets at \[\[X\]\] pixels reprojection error (Methods). Performance is \[\[stable, or degraded by \[\[X\]\]\]\] under \[\[N\]\] stops of illumination change (Fig. 5d), under added sensor noise (Fig. 5e), and under reduction of rendered resolution to \[\[Y\]\] pixels inter-ocular distance (Fig. 5f). Occlusion by hair, eyewear, hands, or the partner's head costs \[\[DIFFERENCE\]\] and is reflected in coverage rather than passing silently into the fidelity estimate.

\[\[METHODNAME\]\] fails when \[\[CONDITION 1\]\], \[\[CONDITION 2\]\], and \[\[CONDITION 3\]\]. In \[\[CASE\]\] the failure is silent: the reconstruction remains plausible while the AU estimate is wrong, which is the failure mode most dangerous to a downstream analysis because it produces confident numbers rather than missing ones. We therefore report \[\[DIAGNOSTIC\]\], which flags \[\[X\]\] per cent of such frames at a \[\[Y\]\] per cent false-positive rate (Fig. 5g), and recommend it as a per-frame gate for deployment.

![](figures/image15.png)

![](figures/image16.png)

![](figures/image17.png)![](figures/image18.png)![](figures/image19.png)![](figures/image20.png)

NOTES

\- Panel 5a (camera-count sweep) does not exist yet and is the first question any adopting laboratory asks. It is also promised by R1's sentence "the configuration was selected by ablation," so R1 currently writes a cheque this panel has to cash.

\- Calibration-error injection, illumination variation, and the failure gallery with detector ROC do not exist either. Assets currently in the folder cover angular placement, distance, threshold and patch-size sweeps, sharpness against grazing angle, two resolution comparisons, texture resolution, and several gate diagnostics.

\- Reporting occlusion through coverage rather than fidelity is deliberate and follows the three-quantity rule established in R3; keep the two sections consistent.

#### **R6. Generalization across identities, rigs, and datasets**

*Target 250 words. Supports Figure 5g to 5i, or Extended Data.*

Generalization was tested on three axes. Within FaceScape, \[\[metric\]\] on the six identities held out from all development (subjects 135 to 140\) was \[\[VALUE\]\] against \[\[VALUE\]\] in sample (Fig. 6a). Across datasets, the same frozen pipeline applied to Ava-256 without refitting gave \[\[VALUE\]\]; because no parameter was fitted, tuned, or selected on that corpus at any stage, that arm measures cross-dataset transfer rather than in-domain fit. On the physical rig, \[\[metric\]\] was \[\[VALUE\]\], quantifying what remains of the synthetic-to-real gap beyond the image-statistics match reported in Figure 2a.

The cohort spans \[\[Fitzpatrick or Monk skin-tone range\]\], ages \[\[range\]\], \[\[N\]\] men and \[\[N\]\] women, and includes participants with \[\[facial hair and eyewear\]\]. Per-group results appear in Extended Data Table \[\[N\]\] and show \[\[no systematic difference, or a difference of \[\[X\]\] for \[\[GROUP\]\]\]\]. We report these because automated facial measurement is known to generalize unevenly across demographic groups (Hernandez et al., 2022), and because a method whose benefit varied with the populations a study compares would introduce a confound rather than remove one.

*~~Two limits remain. All results derive from a single physical rig in a single room, so replication on an independently assembled rig is untested, and the geometry-dependent components of the pipeline are the ones most likely to be sensitive to that. The participant cohort is \[\[N\]\]~~*

NOTES

\- Confirm what the 135 to 140 holdout has already been spent on. The one-shot TEST evaluation on record scored contour predictors, not surface or AU fidelity, so a fresh AU or surface number on those identities may or may not still be available. If it is spent, present the figure as a report rather than as fresh held-out validation.

\- The Ava arm is the strongest generalization evidence in the paper because it is held out by construction rather than by protocol. Say so plainly; it is a stronger property than a train/test split and reviewers will not infer it.

\- Skin-tone coverage is now asked explicitly for face methods. Report it even if the cohort is narrow. A stated limitation survives review; an unstated one does not.

\- Nothing exists yet for a second rig or a second site. If it stays untested, keep it as a stated limit here and repeat it in the Discussion rather than letting a reviewer find it.

\- Fig 6 in this numbering is the generalization figure; if the application figure takes Figure 6, renumber this to Figure 5 panels or Extended Data.

#### **R7. \[\[METHODNAME\]\] reveals \[\[APPLICATION RESULT\]\] in natural conversation**

*Target 300 words. Supports Figure 6\.*

To show that the recovered signal supports analyses that are otherwise inaccessible, we applied \[\[METHODNAME\]\] to \[\[N\]\] unconstrained dyadic conversations (\[\[duration\]\], \[\[task\]\]) and extracted action-unit time courses for both participants (Fig. 6a).

Single-camera measurement produces apparent facial-action changes that track head orientation rather than facial movement. Across \[\[N\]\] dyads, AU \[\[X\]\] estimated from the conventional camera covaried with head yaw at \[\[r\]\] (\[\[CI\]\]), and \[\[X\]\] per cent of the variance in its time course was attributable to orientation rather than to the underlying facial state recovered by reconstruction (Fig. 6b). After frontalization that dependence fell to \[\[r\]\] while the action-unit signal itself was preserved, so the conventional measurement was not merely noisier but systematically displaced by where the head happened to be pointing.

The corrected signal supports \[\[ANALYSIS\]\]. We observed \[\[FINDING with statistics\]\] (Fig. 6c). The same analysis applied to the conventional single camera yields \[\[a null, or an attenuated result\]\] (Fig. 6d), and \[\[X\]\] per cent of the frames contributing to the effect fall beyond \[\[THRESHOLD\]\] degrees off-axis, where single-camera action-unit measurement is unreliable. The effect is therefore not one that a longer recording or a larger sample would recover: it is invisible to the conventional configuration by construction.

NOTES, delete before submitting.

\- Nothing exists for this section. The Fig 6 folder is empty: no dyadic AU time courses, no orientation-covariance analysis, no single-camera control.

\- The confound framing above is deliberately stronger than a generic application result. Showing that the status quo produces artefacts, not merely weaker signal, is a claim about validity rather than sensitivity, and it is the same mechanism as the systematic-bias component in R3's attribution paragraph. One phenomenon, measured twice, in synthetic and in real behaviour.

\- This section requires a corpus that can test it. The 0519 takes cannot: the 35 to 60 degree takes have no frontal spare camera, so no valid conventional-camera reference exists in exactly the regime where the confound should be largest.

\- This is the figure that most often decides whether an editor treats a submission as a methods paper. If only one remaining arm can be run, run this one.

\- Head yaw here must come from the estimated pose used throughout the pipeline, not from a reference unavailable at deployment, or the confound analysis inherits an oracle.

### **DISCUSSION**

Target 500 to 700 words, four paragraphs, no new data.

Paragraph 1, what is now measurable. \[\[METHODNAME\]\] makes AU measurement tractable in the one configuration where social behavior is most natural and least measurable, namely two people facing each other. \[\[Restate the scope in one sentence, for example: beyond \[\[BREAKEVEN\]\] degrees off-axis, single-camera measurement forfeits \[\[X\]\] percent of recoverable signal that multi-view frontalization recovers.\]\]

Paragraph 2, limitations stated plainly. The method requires \[\[N\]\] synchronized cameras and per-session calibration, which is a genuine barrier to adoption; our camera-count ablation shows that a \[\[N\_MIN\]\]-camera configuration retains \[\[X\]\] percent of the benefit, and we expect that to be the practical entry point. Our validation rests substantially on synthetic ground truth, and although we quantify the domain gap (Fig. 2a), residual mismatch in \[\[sharpness, noise, or skin appearance\]\] means that absolute values should be read as \[\[upper bounds, or as indicative\]\] rather than as guarantees. The cohort of \[\[N\_SUBJ\]\] participants is \[\[small, or demographically narrow in \[\[DIMENSION\]\]\]\]. Finally, \[\[METHODNAME\]\] inherits the limits of the downstream AU detector: it cannot recover signals the detector cannot represent, and \[\[AU X, or upper-face AUs\]\] remain poorly estimated regardless of view.

NOTE: name the limitation that a hostile reviewer would name first, and name it before they do. This paragraph buys credibility for every other one.

Paragraph 3, relation to where the field is heading. \[\[Two to four sentences covering cheaper configurations, integration into existing AU pipelines as a drop-in preprocessing stage, applicability to infant, clinical, or multi-party settings, and what would need to change for a two-camera or webcam version to work.\]\]

Paragraph 4, adoption. \[\[What a lab needs, one sentence each: hardware bill of materials and cost, build time, calibration time per session, compute, and the released software.\]\]

### **FIGURE PLAN**

Design these first; the text above is written to serve them.

FIGURE 1 PLACEHOLDER: Rig geometry and reconstruction pipeline

a. Schematic showing two seated participants, \[\[N\]\] cameras with angles annotated, and sightlines demonstrating that no camera is frontal. Top-down plus isometric view.

b. Pipeline flow: raw Bayer, then \[\[stage\]\], then \[\[stage\]\], then \[\[stage\]\], then frontalized render, then AU vector. One icon per stage.

c. Example input: the \[\[N\_PER\_SUBJECT\]\] simultaneous raw views of a single frame.

d. The corresponding frontalized reconstruction, beside \[\[the ground-truth frontal reference\]\].

e. Head-pose occupancy histogram from real dyadic takes, with the \[\[THRESHOLD\]\]-degree line marked. This panel motivates the entire paper.

Caption draft. Figure 1\. \[\[METHODNAME\]\] reconstructs a frontal view of the face from cameras that never see it frontally. a, Rig layout: \[\[N\]\] cameras at \[\[angles\]\]. b, \[\[Pipeline description\]\]. c, \[\[Description\]\]. d, \[\[Description\]\]. e, Distribution of head yaw relative to each participant's frontal axis across \[\[N\]\] dyadic sessions and \[\[N\]\] frames; \[\[P\]\] percent of frames exceed \[\[THRESHOLD\]\] degrees, the point beyond which single-camera AU estimates degrade (Fig. 2c). Scale bar, \[\[VALUE\]\].

Source data and script: \[\[path\]\]

FIGURE 2 PLACEHOLDER: Validation against known ground truth

a. Domain gap: distribution of \[\[image statistic\]\] for real versus degraded-synthetic images, with overlap quantified.

b. Geometric error: violin or box plot per pose condition across \[\[N\]\] cells.

c. AU fidelity versus the single-camera baseline, per AU, paired across subjects.

d. As in c, using the second AU detector; highlight the AUs on which the two agree.

e. Qualitative montage of input views, reconstruction, and ground truth, for one good case and one bad case. Include the bad case.

Caption draft. Figure 2\. \[\[Title\]\]. a, \[\[Description\]\]. b, \[\[Description\]\]. c, \[\[Description\]\]. d, \[\[Description\]\]. e, \[\[Description\]\]. Data are \[\[mean plus or minus 95 percent confidence interval\]\] across n equals \[\[N\]\] subjects; each point is one subject. \[\[Test name\]\], two-sided, \[\[p value\]\].

FIGURE 3 PLACEHOLDER: Benchmark against existing approaches

a. Dot plot of \[\[metric\]\] for \[\[K\]\] methods on identical frames, with confidence intervals.

b. Per-subject paired lines, \[\[METHODNAME\]\] versus the best baseline.

c. Replication under the second AU detector.

d. Compute cost versus accuracy scatter. Be honest here; you may be slower.

Caption draft. Figure 3\. \[\[Title\]\]. All methods were evaluated on the same \[\[N\]\] frames with the same AU readout, and baselines were run with their authors' released code (Methods). n equals \[\[N\]\] subjects; linear mixed model with a random intercept per subject; \[\[statistic\]\], \[\[p value\]\].

FIGURE 4 PLACEHOLDER: Gain scales with off-axis time. This is the headline figure.

a. Change in \[\[metric\]\] versus off-axis fraction, showing per-subject points, a fitted line, and a confidence band.

b. Change in \[\[metric\]\] versus instantaneous yaw magnitude.

c. Absolute \[\[metric\]\] for \[\[METHODNAME\]\] and for the single camera on the same axes, crossing at \[\[BREAKEVEN\]\], with the two regimes shaded and labelled "single camera sufficient" and "\[\[METHODNAME\]\] required".

Caption draft. Figure 4\. \[\[Title\]\]. Slope of \[\[VALUE\]\] per 10 percent off-axis time (\[\[95 percent confidence interval\]\], \[\[p value\]\]), n equals \[\[N\]\] takes from \[\[N\]\] subjects. Shaded regions indicate \[\[description\]\].

FIGURE 5 PLACEHOLDER: Robustness, requirements, and failure modes

a. Camera-count sweep.

b. Angular-configuration sweep.

c. Calibration-error injection.

d. Illumination.

e. Sensor noise.

f. Resolution and inter-ocular pixel count.

g. Held-out identities.

h. Demographic breakdown.

i. Failure gallery with the diagnostic's ROC curve.

Caption draft. Figure 5\. \[\[Title\]\]. The dashed line indicates the single-camera baseline; the shaded band indicates the region in which the advantage is no longer significant. \[\[Remaining panel descriptions\]\].

FIGURE 6 PLACEHOLDER: Application, showing \[\[RESULT\]\] in natural conversation

a. Example dyad with paired AU time courses for both participants.

b. Group-level \[\[synchrony, mimicry, or other\]\] statistic.

c. The same analysis from the best single camera, attenuated or null.

d. Fraction of contributing frames by off-axis angle.

Caption draft. Figure 6\. \[\[Title\]\]. n equals \[\[N\]\] dyads. \[\[Panel descriptions, test, p value\]\].

EXTENDED DATA, up to ten items

Extended Data Figure 1\. Full per-AU breakdown, both detectors, all conditions.

Extended Data Figure 2\. Per-subject results, all subjects, all methods.

Extended Data Figure 3\. Calibration diagnostics: reprojection error and drift over a session.

Extended Data Figure 4\. Synchronization verification, with dropped-frame and desynchronization detection.

Extended Data Figure 5\. Full ablation grid, with every pipeline stage removed in turn.

Extended Data Figure 6\. Qualitative montages against each baseline on matched frames.

Extended Data Figure 7\. Failure-mode gallery with the diagnostic's score on each case.

Extended Data Figure 8\. Synthetic harness identity and expression sampling coverage.

Extended Data Table 1\. Participant demographics.

Extended Data Table 2\. All hyperparameters and thresholds, with values and how each was chosen.

### **SUPPLEMENTARY**

Supplementary Video 1\. Side-by-side raw off-axis views, frontalized reconstruction, and live AU traces over \[\[30\]\] seconds of natural conversation. This is the single most persuasive item you can produce for this method.

Supplementary Video 2\. Failure cases.

Supplementary Note 1\. Rig construction guide, bill of materials, and CAD files.

Supplementary Note 2\. Calibration protocol, step by step.

Supplementary Note 3\. Full statistical model specifications and diagnostics.

### **METHODS**

Placed after the Discussion. No word limit. Subsectioned. Write this from frozen code.

Participants and ethics. \[\[N\]\] participants (\[\[demographics\]\]), recruited by \[\[method\]\]. Approved by \[\[institutional review board\]\], protocol \[\[number\]\]. All participants gave written informed consent, including explicit consent for the publication of identifiable facial images and video. \[\[Compensation\]\].

Hardware and synchronization. \[\[N\]\] \[\[FLIR Blackfly S BFS-U3-16S2C\]\] cameras at \[\[1440 by 1080\]\] resolution, global shutter, \[\[50\]\] frames per second, saved as \[\[BayerRG8\]\], with \[\[10,000\]\] microsecond exposure and \[\[TriggerOverlap set to ReadOut\]\]. Common trigger from a \[\[Teensy 4.1\]\] on \[\[Line0 falling edge\]\] at \[\[rate\]\]. Lenses: \[\[model, focal length, aperture\]\]. Include the bandwidth budget and the reason for saving raw Bayer, namely that \[\[USB3 cannot sustain N cameras at debayered RGB at 50 frames per second\]\].

Rig geometry. Exact yaw and pitch per camera, subject distance of \[\[DIST\]\] metres, mounting description, and the measurement of as-built versus nominal geometry.

Calibration. Four stages: \[\[ChArUco geometric calibration\]\]; \[\[colour calibration with a ColorChecker and CCM fitting\]\]; \[\[face-plane focus verification\]\]; and \[\[exposure verification\]\]. Report the reprojection error achieved (\[\[X\]\] pixels), the re-calibration cadence, and drift measured over \[\[duration\]\].

Session protocol. \[\[Task, duration, instructions, seating, illumination, and number of takes.\]\]

Preprocessing and data integrity. Demosaicing, colour transform, and undistortion. Synchronization verification requires equal frame counts across cameras and no inter-frame timestamp gap greater than \[\[30\]\] milliseconds; takes failing this gate were \[\[excluded or repaired\]\], amounting to \[\[N\]\] of \[\[N\]\] takes.

Reconstruction pipeline. \[\[Stage by stage, with every threshold given as a value and with the procedure by which it was chosen. State which parameters were fitted on data, and on which data, because parameters fitted on the evaluation set constitute a leak.\]\]

Frontalized rendering. \[\[Virtual camera model, pose convention, texture source and selection rule, output resolution, and background handling.\]\]

AU extraction. \[\[OpenFace version\]\] and \[\[LibreFace version\]\], with the exact invocation, model weights, AUs analyzed, whether intensity or occurrence, and any normalization applied. Both tools are reported, and only effects present in both are treated as supported.

Synthetic validation harness. Face model \[\[FLAME and version\]\], expression parameterization, identity sampling, renderer, and the degradation model (\[\[noise level, blur kernel, Bayer pattern, resolution\]\]), together with the procedure used to fit those degradation parameters to real captures.

Baseline implementations. For each baseline: version, source, configuration, and any adaptation required to run it on our data. State that defaults were used, or state exactly what was tuned and how.

Statistics. The unit of analysis is the \[\[subject or take\]\]. Model: \[\[linear mixed-effects, metric as a function of method with a random intercept per subject\]\], fitted with \[\[package and version\]\]. Assumptions were checked by \[\[procedure\]\]. Multiple comparisons across AUs were corrected by \[\[method\]\]. All tests are two-sided, with exact p values reported and effect sizes given with \[\[95 percent\]\] confidence intervals. All error bars are defined in the corresponding captions. Analyses are designated as pre-specified or exploratory as noted.

Compute. \[\[Hardware, wall-clock time per stage, peak memory, and total compute for the paper.\]\]

METHODS

#### **Participants and ethics**

\[\[N\]\] participants (\[\[demographics: age range, sex, Fitzpatrick or Monk skin-tone distribution, facial hair, eyewear\]\]) were recruited \[\[how\]\]. All procedures were approved by \[\[institutional review board\]\] under protocol \[\[number\]\]. All participants gave written informed consent, including explicit consent for publication of identifiable facial images and video. \[\[Compensation\]\].

#### **Hardware**

Each subject is recorded by four FLIR Blackfly S BFS-U3-16S2C cameras (Teledyne FLIR), eight in total across the dyad. The sensors are global shutter, colour, and are read out at 1440 x 1080 pixels and 50 frames per second with a fixed exposure of 10,000 microseconds. Frames are written to disk as raw BayerRG8; demosaicing is deferred to offline processing because USB 3.1 bandwidth cannot sustain eight cameras of debayered RGB at this frame rate. Auto-exposure, auto-gain and auto white balance are disabled, StreamBufferHandlingMode is set to OldestFirst, and ChunkModeActive is explicitly disabled. Lenses are \[\[model, focal length\]\] with the focus and aperture rings mechanically fixed and verified per session (see Calibration).

#### **Rig geometry**

The four cameras assigned to a subject are placed on a 120-degree horizontal arc about that subject's partner-facing axis, at approximately eye level and 0.9 m from the subject, at yaw and pitch of (-60, \+12), (-20, \-12), (+20, \+12) and (+60, \-12) degrees. Angles are defined relative to the fixed partner-facing axis of the rig and not to any instantaneous head pose. The partner is seated at \[\[0.7 m, PENDING: CameraTest documentation states 120 cm subject centre separation\]\] on that same axis. Because the partner occupies the axis, no camera can be placed frontally; the off-axis property of the views follows from the plus/minus 20 and plus/minus 60 degree arc rather than from placement behind the partner, which in a face-to-face room is approximately frontal by construction \[\[cite MPIIGroupInteraction as prior art for the placement\]\]. The sign convention for yaw is \[\[pinned to yaw\_sign \= \-1 in the placement code; confirm against the calibration before publication\]\]. The configuration was selected by ablation over candidate arc geometries (see Results, Fig. 5).

#### **Synchronization and its measurement**

All eight cameras are hardware-triggered from a common Teensy 4.1 clock on a Line0 falling edge with TriggerOverlap set to ReadOut. Each saved frame carries the camera's own hardware timestamp, written into the filename at save time; no host clock is persisted per frame.

Because each camera's clock is free-running with an arbitrary epoch, raw cross-camera timestamp differences measure clock offset rather than skew. We therefore first-difference the pairwise offset between matched trigger events, which removes both the unknown epoch and any slow wander, leaving per-trigger jitter; jitter in the shared trigger pulse cancels identically in a cross-camera difference. Across 329 camera pairs in 12 takes, cross-camera synchrony was 2.0 microseconds SD (p99 3.6 microseconds; worst single-trigger excursion 8.2 microseconds). This figure is an upper bound because it includes the cameras' own timestamp-latch noise.

Two properties of this measurement should be stated explicitly. First, it certifies trigger-to-trigger jitter and not a constant per-camera offset: a fixed latency difference is mathematically unobservable from camera-side timestamps alone, and bounding it would require an external reference such as a strobe in the shared field of view. Second, the raw pairwise offset ramps by up to 9.87 ms over a long take as a consequence of timestamp-crystal rate mismatch of approximately 9 parts per million, corroborated to within 0.11 ppm against each camera's own mean period. Because exposure is slaved to the shared trigger pulse, this drifts the timestamps and not the shutters, and must not be reported as desynchronization.

#### **Calibration**

Calibration is performed per session in four stages. Geometric calibration uses a ChArUco target to estimate per-camera intrinsics and pairwise extrinsics, achieving \[\[X\]\] pixels reprojection error and \[\[Y\]\] mm triangulation RMSE. Colour calibration \[\[ColorChecker; currently a record-only stage, chart pending\]\] sets white balance and per-camera colour transform. A face-focus stage verifies sharpness on the subject's face plane, and an exposure stage verifies the aperture setting on the subject's face; both exist because focus and aperture are mechanical rings that drift, and per-session verification catches a misadjusted ring before a take rather than after. Extrinsics are expressed as \[\[note the R\_to\_ref convention: it is the ref-to-cam transform, translation in metres\]\].

#### **Session protocol**

\[\[Task, duration, instructions, seating, illumination, number of takes.\]\] Lighting is provided by four bilateral LED panels at approximately 60 to 80 cm with a 30-degree forward angle, against a black backdrop.

#### **Preprocessing and data integrity**

Raw Bayer frames are demosaiced with an edge-aware algorithm, white-balanced per camera, and undistorted. A take passes the data-integrity gate only if all cameras recorded equal frame counts and no inter-frame timestamp gap exceeds 30 ms; \[\[N\]\] of \[\[N\]\] takes passed, and failures were \[\[excluded or re-recorded\]\]. Frame identity is verified across cameras by trigger index rather than by acquisition count, because the acquisition counter increments on frames acquired rather than on triggers issued and can therefore mask a silent dropout.

#### **Reconstruction pipeline**

The pipeline proceeds in four stages. First, calibration and preprocessing as above. Second, anchor reconstruction: an initial view pair is selected, facial landmarks are detected in each view and triangulated into a sparse anchor surface of \[\[105\]\] points covering the regions both views see well. Third, densification and refinement: guided by the anchor surface, small skin patches (\[\[9 x 9\]\] pixels) are matched photometrically across the remaining views, extending correspondence into regions carrying no landmark labels. Fourth, frontalized rendering: the refined correspondences are triangulated into a dense mesh, each triangle is textured from its source view, and the surface is rendered from a virtual camera on the partner-facing axis at \[\[output resolution\]\]. A representative frame yields \[\[249,420\]\] vertices within the face region of a \[\[391,132\]\]-vertex reconstruction; the remainder covers hair, shoulders and background and is excluded from surface-accuracy reporting. The mesh is not watertight.

#### **Single-view comparator**

Where a single-camera comparator is required, the view is selected as the rig camera with the smallest great-circle angle between its optical axis and the subject's frontal axis at that instant. The head pose used for this selection is the estimate produced by the pipeline itself, not a reference unavailable at deployment; head-pose estimation is required by the reconstruction regardless, so the comparator adds no information the deployed system does not already have.

#### **Action unit extraction**

AUs are extracted with OpenFace 2.2.0, LibreFace \[\[version\]\], and Py-Feat Detectorv2 \[\[version\]\]. The three differ in architecture and in what they emit: OpenFace and LibreFace report AU intensity, whereas Detectorv2 (MEGraphAUv2) reports AU occurrence probability. Each detector is therefore compared only against itself, never across tools, and an effect is treated as supported when \[\[at least two of three\]\] agree in the direction of the difference within their own metric. \[\[State whether the agreement rule was pre-specified or set after the sanitized evaluation, and label it accordingly.\]\]

#### **Coverage, conditional fidelity, and the composite**

Because detection failure and measurement error are distinct failure modes, three quantities are reported for every method. Coverage is the fraction of frames yielding a valid AU reading. Conditional fidelity is agreement with the reference computed on covered frames only. The composite is agreement over the full timeline with failed frames filled by \[\[the fallback a deployed pipeline would use\]\], pre-specified before analysis. This follows established practice in selective prediction and in instrument data-quality reporting rather than being introduced here \[\[cite Nadeem et al. 2009; Geifman and El-Yaniv 2017; Holmqvist et al. 2023; Kuntzler et al. 2021\]\].

#### **Synthetic validation harness**

Two synthetic arms are used. The Ava-256 arm draws on \[\[24\]\] locally available identities, each carrying 53 recorded segments, of which \[\[4\]\] were rendered for this study. Ava meshes are metric and carry ground-truth geometry, so cameras are placed at the true rig distance of 0.85 m; the placement call cancels a bicanthal normalisation that would otherwise convert metres to mesh units under the assumption of a 90 mm bicanthal width, which for Ava is unnecessary and would displace cameras by up to 20 per cent per subject. No parameter was fitted, tuned, selected or calibrated on Ava-256 at any stage, so that arm measures cross-dataset transfer rather than in-domain fit. The FaceScape arm is split into development identities 121 to 134 and test identities 135 to 140, with the test identities excluded from all development by assertion in code \[\[note what the one-shot test evaluation has already been spent on\]\].

Rendered images are degraded to match the image statistics of the physical cameras through a Gaussian point-spread function, Bayer mosaicing, read and shot noise, and demosaicing. The blur term was calibrated against real captures rather than chosen, by matching synthetic to real image sharpness measured as Laplacian variance on an eroded face mask, and rendered resolution was matched to the rig's measured inter-ocular pixel count. Because Laplacian variance scales with resolution, all sharpness comparisons resample images to a common face height before measurement; comparing native crops of differing size inverts the result.

#### **Baseline implementations**

Each published baseline was run with its authors' released code and \[\[default\]\] configuration \[\[state exactly what, if anything, was tuned\]\]. Methods were selected to represent the strongest current approach in each family rather than by convenience: \[\[EMOCA\]\] for monocular expression-focused reconstruction, \[\[SPECTRE\]\] for speech-aware mouth and jaw articulation, and \[\[VGGT\]\] for general multi-view reconstruction.

#### **Statistics**

The unit of analysis is the \[\[subject or take\]\], fitted as a linear mixed-effects model with a random intercept per subject; frame-level analysis is not used, because frames within a subject are not independent and frame-level n inflates significance. Models were fitted with \[\[package and version\]\]. All tests are two-sided with exact p values, and effect sizes are reported with 95 per cent confidence intervals. Multiple comparisons across AUs are corrected by \[\[method\]\]. All error bars are defined in the corresponding figure captions. Analyses are designated pre-specified or exploratory as noted.

#### **Compute**

The pipeline runs at 2.3 s per frame on a 12-core workstation (AMD Ryzen 9 9900X, 64 GB RAM, NVIDIA GeForce RTX 5080 with 16 GB) using sharded parallel workers, and at approximately 13 s per frame single-threaded. At 50 frames per second this corresponds to approximately \[\[1.9\]\] hours of processing per subject-minute of recording \[\[confirm whether the per-frame figure covers one subject or both\]\].

### **END MATTER**

Data availability. \[\[Repository\]\], accession \[\[number\]\]. Facial video is identifiable human data and is therefore under controlled access: applications to \[\[committee\]\], decided within \[\[N\]\] days, under \[\[data use agreement\]\]. Derived, non-identifiable data, including \[\[AU time series, landmark coordinates, and mesh geometry\]\], are openly available at \[\[DOI\]\]. Synthetic validation data are openly available at \[\[DOI\]\].

Code availability. \[\[URL\]\], archived at \[\[Zenodo DOI\]\] under \[\[licence\]\]. The release includes \[\[installation instructions, a pinned environment, an end-to-end example on the released sample data, and expected outputs and runtimes\]\].

Acknowledgements. \[\[Text\]\].

Author contributions, using CRediT roles. \[\[Text\]\].

Competing interests. \[\[Text\]\].

Funding. \[\[Text\]\].

Reporting Summary. \[\[The Nature Portfolio life-sciences reporting summary is attached.\]\]

### **\[GY\] SCOPE DECISION, TO RESOLVE BEFORE WRITING PROSE**

The third sentence of the abstract commits you to a positive, subject-level, paired gain over the best single available camera, and everything above inherits that commitment. There are three honest outcomes, each of which implies a different paper.

Outcome B: the gain is positive in the synthetic or controlled arm but unresolved on the current real corpus, for example because the high-off-axis takes lack a valid frontal reference, or because a difference in medium or image quality is confounded with pose. Re-scope to the following claim: we release a validated harness, a rig design, and a benchmark, and we characterize the conditions under which multi-view frontalization recovers AU signal. Figure 4 then comes from the arm in which ground truth is exact at every pose, while the real corpus supports Figure 3 and the domain-gap panel only. This is a legitimate Brief Communication or Resource, and it is considerably stronger than an Article whose central claim is contested.

Outcome C: there is no gain. A negative result remains publishable as a method's contribution provided that the benchmark and harness are the deliverable and the null is well powered. Reframe around what does and does not recover AU signal off-axis, and lead with the benchmark.

Decide with the data rather than with the deadline. Then rewrite the abstract first, and let it constrain everything below it.

### **FURTHER TODO DUMP**

OPEN ITEMS

1\. THE FOUR EVIDENCE BOXES

Independently proposed by GPT and matching the section scaffold. Status is honest as of today: roughly one of four is partially satisfied.

Box 1 \- Establish the measurement problem quantitatively

\- \[LEAD\] AU degradation over yaw and over pitch may already exist from 0519, from the comparison of CCC for the single best camera's OpenFace score against the reconstruction. Find that analysis, confirm what it covers, and decide whether it becomes the intro's degradation curve and Fig 1e. This is the thread most at risk of being lost.

\- \[OPEN\] Degradation must be shown across all three detectors, not one.

\- \[OPEN\] Separate attenuation/noise from systematic distortion. Never run. This is the highest-value missing analysis in the whole paper: if off-axis AU error is random, a reviewer says "average more frames, skip the rig"; if it is systematic pose-dependent bias, averaging cannot fix it and the method becomes necessary rather than merely better. Runnable entirely on the synthetic arm, where true AU state is known at every pose.

\- \[OPEN\] Head-pose occupancy histogram from real dyadic takes (what fraction of time beyond threshold). Needed for Fig 1e and for the intro's motivating number.

Box 2 \- Show frontalization solves it

\- \[BLOCKED\] Main Ava-256 ablation still to run. R2 cannot be finalized before it.

\- \[BLOCKED\] Absolute millimetre accuracy figures are pre-re-baseline (see 3).

\- \[NOTE\] Paired/relative conclusions survived the GT-sampling fix; absolute values did not.

\- \[LEAD\] Ava-256 is not limited to four expressions. Each subject carries 53 segments \- EXP\_eye\_squint, EXP\_eye\_wide, EXP\_eyebrow, EXP\_jaw001-005, EXP\_lip001-003, EXP\_cheek001/002, EXP\_nose001, plus gaze and speech segments. 24 subjects are local. The four rendered so far (1\_neutral, 2\_smile, 6\_jaw\_right, 20\_brow\_lower) are a chosen subset carrying FaceScape-style labels via SEG\_MAP in ava\_rig.py. Expression coverage can expand within Ava \- no need to mix datasets for it, which removes the identity-diversity tradeoff.

\- \[NOTE\] The 135-140 holdout is ALREADY SPENT. de\_sil3/TEST\_EVAL\_135\_140.md records a one-shot TEST evaluation (spec A7.6.4) over 1040 cells / 6 subjects. Split was DEV \= 121-134, TEST \= 135-140. It cannot be spent again \- treat any further use as reporting, not fresh validation.

\- \[BLOCKED\] Those held-out numbers are NOT surface-reconstruction error. M0 / H0 / H4 / P-CAL are spoke-based outline/silhouette predictors (RidgeCV over N\_SPOKES \+ 2 contour radii) \- they predict the face contour, not a reconstructed surface. Pooled held-out: M0 3.10 mm / p90 8.88; H4 3.01 / 7.33; P-CAL(H4) 2.68 / 7.13; P-CAL-T 1.51 / 4.63.

\- \[BLOCKED\] They are also centroid-cancelled. Scored about the target's own centroid, which cancels placement error; the deployable equivalent is \~4.6 mm median / 12.7 mm p90. R2's draft sentence "reconstructed surfaces deviate from known geometry by a median of 3 mm" therefore misstates the quantity twice over \- outline read as surface, placement-cancelled read as deployable. The 3 mm is suspiciously close to M0's 3.10, which is likely its origin.

\- \[OPEN\] Surface-error measurement has not been done. No recon/GT mesh pair exists: de\_ava\_jitter/\<cell\>/recon\_s5\_mesh.npy is a 901x3 reconstructed point set with no GT counterpart, and de\_sil3/\_cells\_ava/\*.npz holds landmarks and oval indices, not surfaces. Fig 2b's registered-mesh explainer and pose heatmap both depend on this.

\- \[DECIDE\] R2 P2 options: (a) drop the surface-accuracy sentence until the eval runs, or (b) reframe the paragraph around contour accuracy using the real held-out numbers plus the deployable framing \- defensible today, and still says something real about geometry.

Box 3 \- Benchmark against alternatives (largest hole)

\- \[OPEN\] Nothing has been run against MASt3R, VGGT, DECA, or EMOCA on your own frames. Current benchmark material is MediaPipe vs 3DDFA only.

\- \[OPEN\] Also needed: conventional 2D alignment, and direct multi-view averaging/fusion without reconstruction.

\- \[OPEN\] The editor's question \- why reconstruct in 3D rather than use a better neural network? \- currently has no answer in the evidence. Scope this now even if it runs later; it is the most expensive box and the most likely to sink the submission.

Box 4 \- Show the measurement difference matters

\- \[OPEN\] Fig 6 folder is empty. No dyadic AU time courses, no interpersonal coupling analysis, no single-camera control.

\- \[OPEN\] Strongest form (GPT's, better than the original scaffold): show the conventional single-camera approach produces apparent AU changes that are actually driven by head orientation, which frontalization removes. This is a confound demonstration \- the status quo generates artifacts, not merely weaker signal \- and it is the same mechanism as Box 1's systematic distortion, measured in real behaviour.

2\. OPEN DECISIONS \- R1

\- \[DECIDE\] \[\[METHODNAME\]\] \- still unnamed, and it appears throughout the manuscript.

\- \[DECIDE\] Yaw sign convention. Fig 1a draws \+yaw as the subject's right. rig\_place.place\_camera carries yaw\_sign=-1.0 marked PINNED. If that governs, the figure mirrors left-to-right. Must match the code and the calibration.

\- \[DECIDE\] Inter-subject distance conflict. You said 0.7 m; CameraTest\\CLAUDE.md says "120 cm subject center separation." At 1.2 m the partner sits beyond all four cameras (furthest is 0.83 m) and no camera is behind them, which changes Fig 1a's story.

\- \[DECIDE\] "Behind the partner" is true only for the inner pair. At 0.9 m with a 0.7 m partner: \+/-20 degrees cameras are 0.33 m from the partner and 0.13 m past their plane (genuinely behind); \+/-60 degrees cameras are 0.81 m away and 0.26 m short of that plane (beside the dyad). Either soften to "positioned so that none is frontal", or state it precisely \- the precise version doubles as the inner/outer rationale that is currently a placeholder.

\- \[DECIDE\] Does 2.3 s/frame cover one subject or both? Changes the Methods throughput figure only, not R1.

\- \[OPEN\] R1's ablation sentence points at a camera-count sweep in Fig 5 that does not exist yet.

\- \[DECIDE\] Heading style: claim-style ("Rig and pipeline for reconstructing a frontal view from off-axis cameras") vs your PI's plainer "Pipeline overview".

3\. OPEN DECISIONS \- R2

\- \[BLOCKED\] Is the 3 mm median still current? The GT-sampling half-pixel bias was fixed; absolute tri\_mm had been inflated by roughly 0.8-3 mm and a full re-baseline was pending. Until that re-baseline runs, no absolute millimetre figure can go in the manuscript.

\- \[DECIDE\] Cell arithmetic does not close. Draft says "17x13 cells spanning 20 identities, 20 expressions" \- but 17x13 \= 221 and 20x20 \= 400\. Likely 17x13 is a yawxpitch pose grid and identities/expressions are a separate factor; the sentence must say so.

\- \[DECIDE\] Error metric is unstated. Point-to-surface after rigid alignment, or per-vertex correspondence? Rigid-only or with scale? Determines whether the millimetres are comparable to anything published. First thing a reviewer asks.

\- \[DECIDE\] Is "6 millimetres" an IQR or a p90? Labelled IQR, reads like p90.

\- \[NOTE\] Detector trio settled: OpenFace 2.2.0 \+ LibreFace \+ Py-Feat. Rule \= two of three, with the operator's constraint that OF and PF alone do not count as corroboration.

\- \[BLOCKED\] The stated rationale does not match the code. "OF and PF both trained on HOG" is true of PF-xgb, but the wired detector is Detectorv2 (MEGraphAUv2) \- see de\_au\_dv2.py:48, de\_sil\_ava\_eval.py:302, de\_sil\_gd1\_eval.py:211. DV2 is deep and architecturally independent of OpenFace, so the shared-substrate argument does not apply to it. Decide which PF the paper uses, because it changes which pairs count as independent.

\- \[BLOCKED\] DV2 emits AU OCCURRENCE PROBABILITIES, not intensities (its own docstring says so; de\_au\_dv2.py:123 warns "WITHIN-TOOL; do NOT compare to OF's scale"). So the three legs do not share a metric: OF intensity, LibreFace intensity, PF-DV2 occurrence probability. "Two of three agree" must therefore be defined as agreement in the direction of the recon-vs-single-view effect within each tool's own metric \- never as agreement on a common scale.

\- \[DECIDE\] Agreement rule deferred by operator decision. All three detectors are kept for now because they react to different reconstruction noise and their behaviour is not yet predictable; the rule is settled after a sanitized eval on Ava. Timing risk: fixing the rule after seeing which detectors behave how is a post-hoc researcher degree of freedom, and reviewers ask when the rule was set. Two clean exits \- pre-specify on the synthetic/DEV side before the Ava eval is read, or report all three in full and label the agreement summary explicitly as post-hoc characterization. Do not fix it silently afterwards.

\- \[NOTE\] Detectors are instrumentation, not an object of study \- the paper does not characterize AU tools. Three are carried as a robustness check on the method; the agreement rule is internal QC. Keep detector discussion out of the Results narrative.

\- \[OPEN\] Keep per-AU multiplicity correction regardless \- a 2-of-3 rule over three legs carries a non-trivial false-positive rate even under independence.

\- \[NOTE\] Single-view comparator is clean. bestcam (auditor\_scratch/prodhead/audit\_recompute.py:27) is minimum great-circle angle between the head-pose-rotated frontal axis and any rig camera \- no AU, no ground truth. Operator confirms it runs on estimated head pose, coded and tested, and that head-pose estimation is required by the pipeline regardless.

\- \[BLOCKED\] Do not mix arms silently. P1 frames the synthetic arm as Ava-256; the geometric-accuracy numbers currently come from FaceScape. Whichever arm supplies a number must be named in the sentence that quotes it \- otherwise the two paragraphs describe different experiments. (The draft's "17x13 cells spanning 20 identities, 20 expressions" is a FaceScape figure; the real Ava grid is 3,072 cells over 12 identities x 4 expressions x \~56-68 pose cells, yaw 55 degrees...+55 degrees, pitch 45 degrees...+45 degrees.)

\- \[DECIDE\] Dataset scheme for Ava still to confirm. Faithful 3D textured mesh exists (kinematic\_tracking, uv\_image, head\_pose in the decoder; ava\_rig builds metric verts \+ texture and renders through rig\_place at DIST\_AVA \= 0.85), so full pose-pocket rendering at true rig placement is available. Numbers may shift once the scheme is settled \- write them down now, revise later.

4\. FIGURE STATUS

 Figure | State | Outstanding

 1a rig layout | Draft built | Yaw sign; partner distance conflict. Old \+/-30 degrees square layout retired.

 1b pipeline | Draft built | Relabel cameras by yaw/pitch (needs the 0519 camera-to-angle map); subject's eyes closed in frame 59 (19 alternatives available); frontalized source PNG has a burned-in debug annotation, cropped for now but final assets need a clean re-render.

 2a domain gap | Draft built | Rebuild the real leg from a finalized-setup session \- 0519 used a different arrangement. Minor: cam 0/cam 1 labels overlap.

 2b geometry | Draft built | Rework required. (i) Add the yaw dimension \- current source (d2\_descriptive.csv) resolves pitch only (0/10/20/30), so the yaw x pitch pocket is not yet representable, and pitch caps at 30 degrees while R2's closing sentence claims the 40 degrees+ regime. (ii) Drop the per-matcher legend (flat ZNCC, first-triangle, perturbed/GT normals) \- stage-by-stage method internals are not introduced at this point in the paper; that characterization belongs later. (iii) Reduce to GT vs recon (and recon-with-noise) tri\_mm. (iv) Add percentiles and/or per-identity / per-subject clustering for completeness.

 2c/2d AU | Assets exist | From sfn\_plan/figures; needs the three-detector decision.

 3 benchmark | Partial | No published baselines run. See Box 3\.

 4 dose-response | Partial | Panel 4c \- the two methods on shared axes with the break-even crossing marked and both regimes shaded \- does not exist and is the most persuasive single image available to you.

 5 robustness | Partial | Missing: camera-count sweep (4 \-\> 3 \-\> 2), calibration-error injection, illumination, failure gallery with detector ROC.

 6 application | Empty | See Box 4\.

 Supp. Video 1 | Does not exist | Side-by-side raw off-axis views / frontalized reconstruction / live AU traces over \~30 s of conversation. Most persuasive single item you can produce.

5\. NUMBERS TO RECONCILE BEFORE SUBMISSION

\- \[OPEN\] Synchrony. Measured cross-camera jitter is 2.0 us SD (p99 3.6 us, worst excursion 8.2 us, 329 camera pairs across 12 takes). Three documents disagree and must be brought into line: PI\_REFERENCE\_REPORT.md:172 asserts "0.01 ms drift" with no derivation; July\_for\_finalization\\PAPER\_SKELETON.txt:216 and LAB\_STATUS\_DECK.md:35 say "\<1 ms", roughly 500x too loose.

\- \[DECIDE\] That 2.0 us certifies trigger-to-trigger jitter, not a constant per-camera offset \- a fixed latency difference is mathematically unobservable from camera-side timestamps. Either word the claim in the jitter sense, or close the gap with a short instrumented session (LED strobe in shared field of view, or a scope on the eight Line0 lines).

\- \[OPEN\] Camera distance. Real rig is 0.85-0.9 m. The ava-256 arm renders at DIST\_AVA \= 0.85 true metres and is correctly matched. The FaceScape/TU arm renders at DIST\_7FT \= 2.134 \- a 2.4x mismatch. Any claim resting on the FaceScape arm carries a perspective domain gap the ava arm does not.

\- \[OPEN\] Drop the legacy "synth 29 \-\> real 16.8" sharpness figures from all drafts. They came from de\_recon at the 7 ft scale near 177 px and do not reproduce on the current artifacts.

6\. FINDINGS TO CARRY FORWARD \- DO NOT RE-DERIVE

\- \[NOTE\] Domain gap, measured at a common 240 px face height (n \= 150 paired synthetic cells, 80 real crops): synthetic undegraded median 32.3 (IQR 26.4-37.9); synthetic degraded 21.1 (18.9-23.7); real rig 24.5 (15.8-35.7). Degradation matches the real median to within \~14% but under-disperses roughly threefold. State this rather than claim a clean match.

\- \[NOTE\] Laplacian variance scales with resolution and the native crops were never matched (synthetic 239 px vs real 518 px face height). Comparing native crops inverts the result \- it makes real look far softer than degraded synthetic. Always resample to a common face height first.

\- \[NOTE\] Per-camera sharpness split on 0519: cam\_0 15.8 and cam\_1 15.5 versus cam\_2 33.2 and cam\_6 37.7 \- a 2.3x difference with within-camera spread of only \+/-1-2. Verified not a resampling artifact (identical native face height and scale factor across all four; the split is present at native resolution too). Cause not established; likely moot once the finalized-setup session replaces it, but if any real-data camera selection is sharpness-adjacent it may be selecting the sharp camera rather than the most frontal view \- the medium-versus-pose confound again.

\- \[NOTE\] Timestamp crystal drift is not skew. Raw pairwise offsets ramp by up to 9.87 ms over a long take from \~9 ppm crystal rate mismatch (corroborated to within 0.11 ppm). Exposure is slaved to the shared Line0 pulse, so this drifts the timestamps, not the shutters. Anyone plotting raw offsets will "find" a 10 ms desync that does not exist.

\- \[NOTE\] Frame timestamps are recoverable from filenames alone (save\_process.cpp:267 writes \_ts\<ns\>), so synchrony can be recomputed on any retained take without a fresh session. The clock is the camera's own free-running hardware clock \- no host clock is persisted per frame, contrary to earlier recollection.

\- \[NOTE\] The fused mesh is not watertight and is not face-only: 391,132 vertices total, of which 249,420 fall in the face region; the remainder is hair, shoulders, and background. Quote the face-region count, not the total.

7\. STANDING REQUIREMENTS NOT YET STARTED

\- \[OPEN\] Generalization arm: held-out identities, plus demographic coverage including skin tone \- now asked about explicitly for face methods. Report it even if the cohort is narrow.

\- \[OPEN\] Failure modes, disclosed by you, including any silent ones and a shipped detector for them.

\- \[OPEN\] Data availability under controlled access (identifiable facial video) with a named committee and response-time commitment; derived non-identifiable data open.

\- \[OPEN\] Code availability: versioned repo, Zenodo DOI, licence, pinned environment, runnable end-to-end example on sample data.

\- \[OPEN\] Ethics/IRB statement and explicit consent for publication of identifiable facial images.

\- \[OPEN\] Nature Portfolio life-sciences Reporting Summary.

\- \[DECIDE\] Presubmission enquiry \- worth sending once Box 1 is closed and Box 3 is scoped, before investing in figure polish.

8\. NOVELTY VERDICTS (ADVERSARIAL CHECK, 2026-08-26)

Four candidate contributions were sent to four independent searchers tasked to refute them. Full adjudication in NOVELTY\_VERDICT.md. Two failed as written; none survived unchanged.

\- \[DO NOT CLAIM\] C2 \- the coverage/fidelity trade-off framework. Killed twice over. Kuntzler et al. (2021, Front Psychol 12:627561) compares three commercial systems on identical images with an explicit inversion (Face++ 0.5% dropout / 32% accuracy vs Azure 20.3% / 57%), and re-runs on the commonly-detected subset because dropout differs. Behind it: accuracy-rejection curves (Nadeem et al. 2009), risk-coverage / AURC (Geifman & El-Yaniv 2017), and Bishay (2026) on AFFDEX 2.0 / OpenFace 2.0 / LibreFace. Cite the framework, never claim it \- the adjudicator calls claiming it "the single fastest way to lose a reviewer." Residue that may be claimed: the pose-indexed inversion at AU level only.

\- \[NARROW\] C1 \- joint coverage x fidelity vs pose. Fails as written: FERA 2017 prints per-view "% Detected frames" as the header row of the same per-view F1/ICC/PCC tables, and Girard et al. (2015) reports failure rate, conditional reliability, and HLMs of AU error per SD of |yaw|. What survives: nobody reports yield as a function of pose, nobody separates conditional from marginal accuracy (FERA zeroes failed landmarks and still emits predictions, so its per-view accuracy is a coverage-fidelity composite), and nothing exists past \~30 degrees. Also: Hagihara et al. (2024, doi:10.3758/s13428-024-02424-1) already ran this exact joint design for infant gaze \- the design is imported, not invented; cite it as precedent.

\- \[NARROW\] C3 \- attenuation vs systematic bias decomposition. All four searchers agree the decomposition is absent from the AU literature, but both components are published: the systematic leg is quantified in Emotient/Apple US 9,547,808 B2 (same face, same expression, smile probability 1.00 / 0.53 / 0.29 across three viewpoints), and FERA 2017 already tabulates ICC and PCC per view \- ICC penalises offset, PCC does not, so the ingredients sit in a published table. Contingent on retrieving Vangara et al. (2025), FG 2025, doi:10.1109/FG61629.2025.11099444 \- a purpose-built synchronized multi-camera AU corpus whose headline is "substantial inconsistencies in AU intensity detection depending on the camera angle." Two searchers failed to obtain the full text.

\- \[NARROW\] C4 \- multi-view fusion improves downstream AU. Refuted as written by a titled, indexed paper: Chen & Dey (2024), IEEE Access 12:69310-69324, doi:10.1109/ACCESS.2024.3401168, \+9.0% average AU F1 from graph fusion across viewpoints and modalities. The escape route is verified: their view-only ablation gave "limited improvements" and modality-only gave \+0.3%, so the 9.0% is confounded with RGB/NIR/depth fusion, and their endpoint is binary AU occurrence from two closely-spaced cameras. Do NOT concede the FERA lineage \- Romero et al. (2018) is view selection, not fusion. Tosar et al. (2016) kills any claim to frontalisation-via-reconstruction as the novelty; the novelty must be fusion across concurrent wide-baseline views, never frontalisation per se.

\- \[BLOCKED\] C4 is novel but not yet evidenced. The adjudicator independently flagged what the project record already says: the 0519 recon-gain result is UNSUPPORTED (OF \+0.067r vs DV2 \-0.186r, 10/10 takes; the real front camera beats recon in the \~13-degree takes; the 35-60 degree takes have no frontal spare). Do not draft C4 as a result until a dataset that can test it produces one.

Three retrievals required before any of this locks: Vangara et al. (2025) FG full text; Chen & Dey (2024) full text, to quote their own view-only ablation back at a reviewer; and Savran, Sankur & Bilge (2012), Pattern Recognition 45(2), doi:10.1016/j.patcog.2011.07.022 \- 3D scans are multi-view acquisitions, so if that paper reports 3D beating 2D on AU detection it is "multi-view-derived capture improves AU measurement" from 2012 with 100+ citations.

Manuscript-ready phrasing for whatever survives is in NOVELTY\_VERDICT.md under "HOW TO PHRASE THE CONTRIBUTION" \- use it verbatim rather than re-deriving, since each clause was written to be defensible rather than maximal.

9\. PRIOR MULTI-VIEW RIG CENSUS (2026-08-27)

48 rigs surveyed, 14 verified against primary sources. Full table, three-closest analysis, and a 15-row "must not claim" list in RIG\_CENSUS.md. Three near-duplicates exist; none holds the full combination, but all three constrain the wording.

\- \[NEAREST-PREMISE\] Zeng et al. 2025, IEEE TAFFC 16(3):2200-2214 (+ Qu et al. 2026 JADD replication). Four hardware-synchronized cameras on a real child-teacher dyad, motivated verbatim by "head movements and occluded faces" \- our sentence. But: seven-way expression posteriors into an ASD/TD classifier, no AUs, no 3D, no calibration, zero AU-detection and zero multi-view-geometry papers in its 67-item reference list; four cameras for the whole dyad, and only the child is measured. No head-pose or off-axis breakdown, so no dose-response.

\- \[NEAREST-PROBLEM\] MultiFace7 (Vangara et al., IEEE FG 2025). Real synchronized multi-camera video, AU intensity endpoint, camera angle as the independent variable, reporting "substantial inconsistencies in AU intensity detection depending on the camera angle." Kills "we are the first to show AU measurement varies with viewpoint." Leaves the entire recovery half: no fusion, no frontalization, no ground truth (consistency, not accuracy), no interaction context. Treat as a supporting citation, not a competitor. Do not quote its camera count \- the "7" is unverified.

\- \[NEAREST-CLAIM\] Chen & Dey 2024, IEEE Access 12\. Multi-view AU fusion, F1 endpoint, \~9% gain, motivated by "varying lighting and head positions." Preserved by three things: fusion is graph/feature-level not geometric; domain is single-subject driver monitoring not a dyad; no dose-response. Contingent: the gain is reported against single-modality, not clearly against best single camera. If their ablation is view-only, "multi-view fusion improves AU recognition" is already in print and our claim narrows to geometric frontalized fusion, in dyads, against best-single-camera, with a dose-response.

\- \[CORRECTION\] "Behind the partner" is not what makes the cameras off-axis, and the draft currently implies it does. In a face-to-face room a camera behind the partner sits approximately on the frontal axis by construction \- that is exactly why MPIIGroupInteraction (2018) puts two cameras behind each participant and gets near-frontal views. Our off-axis property comes from the plus/minus 20 and plus/minus 60 degree arc, not from the placement. R1 P1 and Introduction P2 both need rewording, and MPIIGroupInteraction must be cited as prior art for the placement trick.

\- \[SURVIVES\] The unclaimed intersection is real. No single row holds: co-present unmediated dyad \+ both partners measured \+ four real cameras each \+ none frontal \+ geometric fusion to a frontalized reconstruction \+ AU-intensity scored against best-single-camera \+ dose-response on off-axis time fraction. Weaker subsets also survive alone: all-off-axis-views-scored-for-AU-against-a-single-camera-baseline; geometric fusion with an AU endpoint; and the time-fraction dose-response. Note AU quality vs angle IS claimed (FERA 2017, MultiFace7, RIKEN 2025, MAD 2026\) \- only vs off-axis time in free interaction is not.

\- \[NOTE\] Runners-up to cite in related work: the RIKEN pair (2023 rig, 2025 multiview AU benchmark) is the closest geometry with an AU endpoint and sets the per-view baseline our fusion arm must beat; Ng et al. CVPR 2024 is the only work reconstructing faces from many synchronized views during a live two-person conversation, but screen-mediated, frontal-hemisphere cameras, view-invariant by design, no AU; PInSoRo 2018 already reports per-frame AUs for both members of a dyad.

Six PDFs to obtain before submission, in priority order: (1) Chen & Dey 2024 \- is the \~9% ablation view-only or modality-only? Highest impact on how narrowly the fusion claim must be scoped. (2) Zeng et al. 2025 section III \- is there a per-view-versus-fused ablation? (3) MultiFace7 \- confirm camera count and rule out a hidden fusion baseline. (4) Qu et al. 2026 JADD \- the census verdict rests on the title alone and this is what a clinical reviewer will raise. (5) RIKEN 2025 per-angle AU numbers. (6) Optional: the 2026 systematic review that may tabulate Zeng's withheld rig geometry.

10\. EXTERNAL VALIDATION ARM (PROPOSED 2026-08-27)

The paper currently has no external-dataset arm, which the Nature Methods scaffold asks for and which a reviewer will expect. Running the pipeline on someone else's multi-view corpus closes that hole and simultaneously answers "what do you add over the closest prior rig."

\- \[TARGET\] RIKEN multi-angle dynamic facial expression database (Namba et al. 2023, Sci Rep 13:21785, doi:10.1038/s41598-023-49209-8) plus its 2025 multiview AU benchmark. Ten Azure Kinect cameras at 22.5 / 45 / 90 degree separations plus one upper and two lower, 1920x1080 at 30 fps, 48 adults across 25 elicited events, manual FACS coding by certified coders, and the 2025 companion adds manual 0-5 intensity ground truth with published per-view AUC by tool (OpenFace 2.2 .75, OpenFace 3.0 .82, Py-Feat .83, PyAFAR .82).

\- \[WHY THIS ONE\] Four properties at once, available nowhere else: ground truth is human FACS coding, not model output, so no provenance dispute; per-view baselines are already published, so we beat their numbers rather than our own reimplementation of a competitor; it is the closest-geometry prior rig, so it answers the strongest comparison directly; and their 2023 paper states verbatim that only front-view footage was analysed, so recovering the views they discarded is the contribution.

\- \[KEY ADVANTAGE OVER OUR OWN DATA\] RIKEN includes a frontal camera. Hold it out, fuse only the off-axis views, and score against both the manual FACS ground truth and the real frontal view. That is exactly the comparison the 0519 corpus cannot support, because its 35-60 degree takes have no frontal spare.

\- \[SCOPE\] Validates AU recovery from off-axis views against human-coded ground truth: the P4+P6 combination the rig census found unclaimed. Strengthens R2, R3, R6. Does not support the dyadic claim (single subject) or the off-axis-time dose-response (elicited events, not free conversation), so R4 and R7 still need own-rig data.

\- \[CHECK FIRST\] Three gates before committing effort: (a) is the corpus actually downloadable and on what terms; (b) are camera extrinsics released \- without them geometry must be recovered from imagery, which is doable but adds a defensible-under-review failure mode; (c) is the FACS-coded subset large enough \- the 2023 paper had only 8 of 48 recordings coded, though the 2025 benchmark expanded it. Not yet verified: this session's web-search budget was exhausted before availability could be confirmed.

\- \[FALLBACKS\] UDIVA (Palmero et al. 2021\) is dyadic, calibrated and released, but gives each participant only two views and both are near-frontal. MPIIGroupInteraction has eight hardware-synced cameras and is released through the MultiMediate challenges, but its labels are OpenFace outputs, so scoring against them means scoring against a model rather than against human coding.

\- \[NOT VIABLE\] Zeng et al. (clinical ASD data, closed-access paper) and Chen & Dey (in-vehicle driver data on a Qualcomm prototype sensor under UCSD IRB) will not be public. Do not plan around them.

11\. THE SCOPE DECISION THAT GOVERNS EVERYTHING

The abstract commits to a positive, subject-level, paired gain over the best single available camera. Three honest outcomes, each a different paper:

\- A \- gain positive and dose-responsive on real data. The full Article as scaffolded.

\- B \- gain positive in the controlled arm, unresolved on the current real corpus (no valid frontal reference at high off-axis, or medium/quality confounded with pose). Re-scope to: we release a validated harness, rig design, and benchmark, and characterize when multi-view frontalization recovers AU signal. Fig 4 then comes from the arm where ground truth is exact at every pose. A legitimate Brief Communication or Resource, and far stronger than an Article whose central claim is contested.

\- C \- no gain. Still publishable as a methods contribution if the benchmark and harness are the deliverable and the null is well powered. Reframe around what does and does not recover AU signal off-axis, and lead with the benchmark.

Decide with the data, not the deadline. Then rewrite the abstract first and let it constrain everything below it.  





















