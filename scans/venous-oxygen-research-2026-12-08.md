# Daily Venous Oxygen Research Scan — 2026-12-08

**Scope.** Two topics: (1) non-invasive monitoring of *venous* blood oxygen (SvO₂ / ScvO₂ / peripheral venous oxygenation); (2) optical-imaging techniques for obtaining venous blood oxygen non-invasively (photoacoustic, NIRS, diffuse optics, hyperspectral, OCT incl. visible-light OCT, SFDI). Ranked by relevance to **non-invasive venous** (not arterial) oxygenation; tissue-level StO₂/VO₂ work is flagged as such.

> **⚠️ Verification caveat for this run.** The session's network policy today blocks all outbound HTTPS to scholarly hosts (arXiv, PubMed/PMC, Springer, ScienceDirect, De Gruyter, SPIE, Caltech COILab all returned proxy **403 — "no rule or network setting allows this host"**; WebFetch returned ENOTFOUND for every one). **I could not open any source page to verify metadata directly.** All titles, authors, venues, years and DOIs below are drawn from WebSearch result snippets and secondary indexes (e.g. the FDA Regulatory Science Tools catalog). Items where author lists or exact pagination could not be cross-checked are flagged **[metadata unverified]**. If direct source verification matters, the egress allow-list needs those domains enabled.

> **Honest sparseness note.** Genuinely new *venous-specific* work is published at very low volume. **Topic 1 produced no new venous paper today** — the field's established anchors recur unchanged from recent scans, and I have not padded with arterial SpO₂ work. **Topic 2 yielded three items new to this corpus**, all methods/metrology rather than true in-vivo human SvO₂, plus the two standing true-venous anchors.

---

## Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new venous-specific papers surfaced today.* The five entries below are the established corpus anchors, re-confirmed via WebSearch snippets this run and clearly marked as previously surfaced. Scores reflect venous relevance, not novelty.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed this run)*
- **Authors:** (group incl. J. F. Hill, J. Campbell, J. G. Chase, C. G. Pretty) — **[metadata unverified this run]**
- **Year / Venue:** 2025 · IEEE EMBC 2025 (proceedings)
- **Link/DOI:** https://doi.org/10.1109/embc58623.2025.11254941
- **Relevance:** 9/10 (true venous, jugular, continuous)
- **Novelty:** Flexible sensor array detects internal-jugular-vein pulsations to estimate SvO₂; proof-of-concept in 6 healthy adults, estimates ~66–81%. Also frames oxygen-extraction estimation.
- **Integration insights:** Still the clearest attempt at *continuous, true-venous* SvO₂ at the jugular with a wearable-style optical probe — the benchmark Topic-1 methods are measured against. Small-n, uncalibrated against a gold standard.

### 1.2 — Near-Infrared Spectroscopy for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed this run)*
- **Authors:** [metadata unverified]
- **Year / Venue:** 2026 · Journal of Clinical Monitoring and Computing
- **Link/DOI:** https://doi.org/10.1007/s10877-026-01477-1
- **Relevance:** 8/10 (mixed venous surrogate, clinical)
- **Novelty:** Jugular-placed NIRS tested as a surrogate for pulmonary-artery mixed venous SvO₂ and for continuous cardiac-output estimation; accuracy depended on jugular vein depth (best ~1.38 cm).
- **Integration insights:** One of the few *prospective clinical* evaluations of cervical NIRS against an invasive mixed-venous reference; quantifies the anatomy-dependence that any jugular optical method must overcome.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum — A Proof of Concept Study *(previously surfaced — first logged 2026-09-08; re-confirmed this run)*
- **Authors:** [metadata unverified]
- **Year / Venue:** 2026 · Medical & Biological Engineering & Computing
- **Link/DOI:** https://doi.org/10.1007/s11517-026-03648-3
- **Relevance:** 7.5/10 (mixed venous trend, non-jugular site)
- **Novelty:** Sternal PPG calibrated against pulmonary-artery SvO₂; tracks *changes* in mixed venous saturation from a convenient body surface.
- **Integration insights:** Suggests an alternative, non-cervical acquisition site for venous-weighted signals — relevant for wearable form factors where jugular access is impractical. Proof-of-concept only.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed this run)*
- **Authors:** [metadata unverified] · Device: Mespere LifeSciences VO100
- **Year / Venue:** device/method literature + active trials (ClinicalTrials.gov NCT04624009 critically ill; NCT04778150 liver transplant)
- **Link:** https://clinicaltrials.gov/study/NCT04624009 · https://clinicaltrials.gov/study/NCT04778150
- **Relevance:** 7/10 (true central-venous target, commercial)
- **Novelty:** Transcutaneous jugular NIRS marketed as a non-invasive ScvO₂/SjvO₂ surrogate; the two registered trials test agreement with invasive ScvO₂/SvO₂ but report no outcomes yet in the snippets found.
- **Integration insights:** The nearest-to-clinic commercial embodiment of the jugular-NIRS concept; its validation gap defines the bar a research device must clear.

### 1.5 — Proof-of-Concept Non-Invasive Estimation of Peripheral Venous Oxygen Saturation (arterio-venous compliance / pulse-modulation venous oximetry) *(previously surfaced — foundational method ancestor; re-confirmed this run)*
- **Authors:** [metadata unverified]
- **Year / Venue:** earlier PMC-indexed proof-of-concept (foundational)
- **Relevance:** 7/10 (peripheral venous, transferable method)
- **Novelty:** Modulates venous signal (induced compliance / pressure changes) to isolate a venous PPG component and estimate peripheral SvO₂ without a catheter.
- **Integration insights:** Methodological ancestor to current wearable venous-oximetry efforts (e-tattoo, sternal PPG); establishes the venous-signal-isolation principle those build on.

---

## Topic 2 — Optical imaging techniques for non-invasive venous blood oxygen

Three items are **new to this corpus** this run (2.1–2.3); 2.4–2.5 are the standing true-venous anchors.

### 2.1 — ★ NEW — Blood-mimicking Dye Phantoms for Evaluating Photoacoustic Oximetry Accuracy
- **Authors:** Y. Zhou, Z. Wang, K. A. Wear, T. J. Pfefer, J. V. Jokerst, W. C. Vogt *(per FDA Regulatory Science Tools catalog citation)*
- **Year / Venue:** 2026 · *Photoacoustics* **47**, 100795
- **Link/DOI:** https://doi.org/10.1016/j.pacs.2026.100795 · FDA RST: https://www.fda.gov/medical-devices/regulatory-science-tools-catalog/blood-mimicking-dye-phantoms-evaluating-photoacoustic-imaging-devices
- **Relevance:** 7.5/10 (metrology directly spanning the venous sO₂ range)
- **Novelty:** Polyacrylamide tissue-mimicking hydrogel with depth-varied fluid channels filled by binary NIR-dye mixtures that reproduce blood's photoacoustic response at 750/850 nm across **sO₂ 40–100%** (explicitly covering the venous 60–80% band). Dye-based accuracy estimates (RMSE 4–18%) matched blood-based testing (RMSE 6–17%). Now an FDA-catalogued regulatory science tool. *Limitation: single OPO-based PA system, two wavelengths only.*
- **Integration insights:** A standardized, blood-free phantom covering the **venous** saturation range is exactly the missing metrology for validating any PA venous-oximetry device — it lets labs benchmark deep-vessel sO₂ accuracy against a traceable reference instead of fresh blood, accelerating translation of the Topic-2 in-vivo methods below.

### 2.2 — ★ NEW — Frequency-Domain Photoacoustic Microscopy with Resonant Transducer and Interferometric Modulation for High-reliability sO₂ Imaging
- **Authors:** Yong-Jae Lee, Tae Joong Eom, Lihong V. Wang *(Caltech COILab)*
- **Year / Venue:** 2026 · *Photoacoustics* (journal pre-proof)
- **Link/DOI:** https://doi.org/10.1016/j.pacs.2026.100834 · PDF: coilab.caltech.edu/documents/34594/Lee-2026-Photoacoustics.pdf *(host blocked this run)*
- **Relevance:** 7/10 (sO₂ method; vessel-type-agnostic, applies to venous)
- **Novelty:** AOM-based interferometric modulation in frequency-domain PAM enables use of a high-Q resonant ultrasound transducer while preserving simultaneous dual-wavelength acquisition — targeting more reliable sO₂ quantification and therapy-response assessment. *[performance figures unverified — full text not accessible this run]*
- **Integration insights:** Reliability/SNR of the dual-wavelength sO₂ estimate is the core limiter for resolving the *low-contrast* deoxygenated venous signal; a modulation scheme that stabilizes simultaneous two-wavelength PAM feeds directly into deep-vessel venous sO₂ accuracy.

### 2.3 — ★ NEW — Diffusion Correction of the Beer–Lambert Law in Visible-Light OCT for Retinal Vessels
- **Authors:** [metadata unverified]
- **Year / Venue:** 2026 · Medical & Biological Engineering & Computing
- **Link/DOI:** https://doi.org/10.1007/s11517-026-03563-7
- **Relevance:** 7/10 (includes venous vessels; pixel-wise sO₂)
- **Novelty:** Adds a diffusion correction (dcBLL) to the modified Beer–Lambert model in vis-OCT retinal oximetry, enabling **pixel-wise** sO₂ maps rather than large-vessel averaging. Explicitly reports that **venous measurements remain less accurate than arterial** — a candid statement of the venous-contrast problem.
- **Integration insights:** Retinal veins are the most accessible true-venous optical target in humans; a correction that narrows the arterial–venous accuracy gap in vis-OCT is a concrete step toward reliable non-invasive *venous* sO₂, and its scattering-correction logic generalizes to other diffuse-optical venous estimates.

### 2.4 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — the Topic-2 true-venous anchor; re-confirmed this run)*
- **Authors:** [metadata unverified]
- **Year / Venue:** prior (PA jugular venous, human)
- **Relevance:** 9/10 (true venous, jugular, human, imaging)
- **Novelty:** Direct in-vivo human PA measurement of internal-jugular venous oxygenation — the clearest demonstration that an optical-imaging modality can read a named deep vein non-invasively.
- **Integration insights:** The reference point the new PA metrology (2.1) and reliability methods (2.2) ultimately serve; remains the anchor for Topic 2.

### 2.5 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed this run via FDA/secondary sources)*
- **Authors:** Sastry et al. *(Caltech COILab, Wang group)* — [full list unverified this run]
- **Year / Venue:** 2026 · *Advanced Science*
- **Link:** coilab.caltech.edu/documents/34878/Sastry-2026-AdvancedScience.pdf *(host blocked this run)*
- **Relevance:** 8.5/10 (in-vivo human venous sO₂, deep vessel)
- **Novelty:** Deep-tissue PA oximetry using arterial blood as an internal reference; in radial artery–vein pairs of 8 healthy adults, APM+ venous sO₂ clustered in the physiologic 60–80% band (median 72.3%, IQR 8.9%) and was far tighter than conventional linear-unmixing (median 75.2%, IQR 34.4%). Includes an intra-vascular fluence correction.
- **Integration insights:** The strongest recent evidence that PA can quantify a *peripheral deep vein's* sO₂ in humans with controlled variance — the methodological counterpart to the metrology (2.1) and reliability (2.2) advances this run.

---

## Cross-topic synthesis

- **The field is in a tooling-and-reliability phase, not a new-clinical-demonstration phase.** Today's genuinely new work (Topic 2) is a **phantom standard** (2.1), a **modulation/SNR method** (2.2), and a **scattering-correction model** (2.3) — all aimed at making venous sO₂ estimates *trustworthy*, not at a new organ/vessel demonstration. This mirrors Topic 1's stagnation: the true-venous demonstrations (jugular PA, APM+ radial vein, jugular NIRS) already exist; what's missing is validated accuracy.
- **The venous problem is explicitly the contrast/variance problem.** Two independent new items converge on the same admission: linear unmixing gives wildly variable venous sO₂ (APM+ IQR 34% → 9% once corrected), and vis-OCT venous estimates remain "less accurate than arterial." Deoxygenated blood's weaker/low-contrast signature is the shared bottleneck, and fluence/scattering/modulation corrections are the shared response.
- **Metrology is catching up to methods.** An FDA-catalogued blood-mimicking phantom spanning sO₂ 40–100% (2.1) is the first standardized way to benchmark the venous range across labs — a prerequisite for moving APM+ / jugular PA / jugular NIRS from single-site proofs toward regulatory validation.
- **Most accessible human venous target remains the retinal vein (vis-OCT)**; the deepest validated human venous reads remain PA (jugular, radial vein). NIRS/PPG venous surrogates (jugular, sternal) stay clinically oriented but anatomy- and assumption-limited.
- **Watch-list:** confirm authors/pagination of 2.1–2.3 once scholarly hosts are reachable; look for an in-vivo *application* of the APM+/FD-PAM corrections to a named vein, and for VO100 trial (NCT04624009/04778150) outcome postings.

---
*Generated by an automated daily scan. Metadata verified only via WebSearch snippets and secondary indexes this run — direct source-page verification was blocked by the session network policy (see caveat at top).*
