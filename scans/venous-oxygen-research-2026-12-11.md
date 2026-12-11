# Venous Blood Oxygen — Non-Invasive Optical Monitoring: Daily Research Scan
**Date (UTC):** 2026-12-11
**Agent:** PaperScraper daily literature scan
**Topics:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (PA/PACT, NIRS, DOI/DOT, hyperspectral, vis-OCT, SFDI).

---

## Executive summary / honesty statement

- **One genuinely new-to-corpus item surfaced this run (previous scan 2026-12-09), and it is a Topic-1 clinical item:** a 41-patient pediatric cardiac-surgery study validating **non-invasive multisite NIRS (cerebral NIRS + the composite "Hoffman index")** against **invasively sampled central venous saturation (SvO₂)** — the Hoffman index correlated better with SvO₂ (r = 0.72) than cerebral NIRS alone (r = 0.55). It is directly in scope (non-invasive optical surrogate for a true venous target), so it **enters the Topic-1 ranked five at §1.2**. See §1.2 for full metadata and the ⚠ caveat that the Hoffman index blends cerebral + somatic NIRS rather than reading a named vein.
- **Topic 2 (optical imaging for venous sO₂): no new item this run.** Every Topic-2 identifier surfaced was already in corpus — the PA/PACT (§2.1–§2.3), vis-OCT (§2.4–§2.5) and discrete-optics (§2.6) anchors carry forward, re-confirmed via independent search-index snippets. The APM+ *Advanced Science* paper (§2.2), the transmissive-detected single-vessel HSI paper (BMEF, standing lead), and the four hyperspectral items logged 2026-12-09 all re-hit and remain in corpus.
- **This is a low-publication-volume niche, as repeatedly logged.** Twelve searches (several extended) were run across: non-invasive venous SvO₂/ScvO₂ optical sensing; PA/PACT jugular venous oximetry; newest arXiv PA-oximetry/unmixing preprints; vis-OCT retinal arterial/venous oximetry; NIRS/wearable ScvO₂ clinical validation; diffuse-optics/wearable venous saturation; Biomedical Optics Express PA/OCT venous sO₂; single-vessel transmissive HSI; SFDI tissue/venous oxygenation; internal-jugular NIRS clinical-trial results; wearable optoacoustic / e-tattoo venous patches; and a broad "non-invasive venous oximetry new method 2026" sweep.
- **Verification note:** page-level `WebFetch` was DNS-egress-blocked this run for `pubmed.ncbi.nlm.nih.gov`, `visualize.jove.com`, and `metatoc.com` (getaddrinfo ENOTFOUND). All §1.2 metadata below is from cross-referenced search-index snippets (JoVE Visualize summary + journal "Ahead of Print" listing) and is marked ⚠ page-unconfirmed where the DOI/author list could not be fetched directly. **These hosts must be allow-listed in the session's network settings for page-level confirmation on future runs.**

---

# Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

Ranked by relevance to a **true, named-vein, non-invasive venous saturation** target.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — the flagship new-generation true-venous device; re-confirmed this run)*
- **Authors:** (IEEE EMBC 2025 author group; flexible IJV sensor-array team.)
- **Year / Venue:** 2025 · **IEEE EMBC 2025** proceedings. IEEE Xplore doc 11254941; PubMed 41335695; DOI 10.1109/EMBC58623.2025.11254941.
- **Link:** https://ieeexplore.ieee.org/document/11254941/ · https://doi.org/10.1109/embc58623.2025.11254941
- **Relevance:** **9/10.** True non-invasive venous saturation at a named deep vein (IJV), continuous, with an oxygen-extraction readout.
- **Novelty:** Flexible sensor array reads IJV pulsations to estimate venous saturation and the oxygen-extraction ratio non-invasively; tested in 6 healthy adults. Authors note larger validation and direct blood-gas comparison are still required.
- **Integration insights:** The surface-sensor counterpart of the §2.1 photoacoustic IJV imaging line and the §1.NEW TOUCAN-1 off-the-shelf dual-probe trial. The shared unsolved step across all three is separating venous from arterial/tissue signal at depth; this device attacks it with pulsation gating rather than spectral/acoustic vessel resolution.

### 1.2 — ⭐ NEW TO CORPUS — Correlation Between Cerebral Near-Infrared Spectroscopy and Hoffman Index With Central Venous Saturation in Children Who Underwent Surgery for Congenital Heart Disease
- **Authors:** ⚠ full author list page-unconfirmed this run (PubMed/JoVE hosts DNS-blocked). First/corresponding author not confirmed — a related Castañuela-Sánchez group ΔCO₂ paper exists but is a *different* 2023 study; **do not assume shared authorship**.
- **Year / Venue:** Published online **12 Dec 2025** (indexed ~2026) · ***World Journal for Pediatric and Congenital Heart Surgery*** (SAGE), **Ahead of Print**. PubMed **41384916**. ⚠ DOI not captured this run.
- **Link:** https://pubmed.ncbi.nlm.nih.gov/41384916/ · https://visualize.jove.com/41384916 *(both DNS-blocked for WebFetch this run; metadata from search-index snippets)*
- **Relevance:** **6.5/10.** Non-invasive optical (multisite NIRS) surrogate validated head-to-head against an **invasively sampled true venous target (central venous SvO₂)** in a real clinical cohort — squarely in Topic 1. Scored below the true named-vein devices because the Hoffman index is a **composite cerebral + somatic NIRS StO₂ ratio**, not a direct read of venous blood in a named vein.
- **Novelty:** Prospective study of **41 pediatric patients** undergoing cardiovascular surgery with cardiopulmonary bypass. The **Hoffman index** (computed from multisite NIRS) correlated more strongly with SvO₂ (**r = 0.72, P < .001**) than **cerebral NIRS alone** (**r = 0.55, P < .001 at 12 h**), with high correlations preserved across biventricular-repair, univentricular-physiology and neonatal subgroups. Conclusion: the multisite-NIRS Hoffman index is a more reliable non-invasive marker of global perfusion / venous oxygenation than single-site cerebral NIRS.
- **Integration insights:** Direct clinical evidence that **fusing multiple NIRS sites** improves the venous-oxygenation estimate over a single cerebral channel — the tissue-level, clinically-deployed analogue of the "combine volume + saturation / combine sites" theme running through §2.NEW-1 (HSI tissue-Hb vs StO₂) and the §1.1/§1.NEW IJV efforts. It also quantifies how far a pure-StO₂ surrogate sits from true SvO₂ (r ≈ 0.55–0.72), reinforcing why the field is pushing toward vessel-resolved optical/acoustic methods (Topic 2) that read venous blood directly rather than inferring it from tissue StO₂. A useful clinical benchmark for any wearable/NIRS venous-oxygenation claim.

### 1.3 — Near-Infrared Spectroscopy for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump Coronary Artery Bypass Grafting: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed this run via PubMed snippet)*
- **Year / Venue:** 2026 · ***Journal of Clinical Monitoring and Computing*** (Springer); DOI **10.1007/s10877-026-01477-1**. PubMed 42606675.
- **Link / DOI:** https://link.springer.com/article/10.1007/s10877-026-01477-1
- **Relevance:** **7.5/10.** Jugular/cerebral NIRS vs mixed venous saturation (SvO₂) in 25 adults during off-pump CABG.
- **Novelty:** After a one-point calibration, calibrated cerebral oximetry over the IJV tracked SvO₂ with bias 0.8 % (LoA −7.8 to 9.4 %); jugular NIRS bias 2.0 % (LoA −14.9 to 18.9 %); accuracy varied with IJV depth (best at ~1.38 cm). A modified-Fick cardiac-output estimate was *not* clinically adequate. Authors stress the calibration requirement means the method is not fully non-invasive.
- **Integration insights:** Pairs with §1.2 — both quantify how well non-invasive NIRS surrogates track an invasive venous reference, and both land in the "useful for trending, not yet absolute" regime that motivates the Topic-2 vessel-resolving imaging program.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial NIRS device; re-confirmed this run)*
- **Year / Venue:** (J. Cardiothorac. Vasc. Anesth. line; Mespere LifeSciences VO100.) Corpus id S1053-0770(23)00782-6. Registered validation: NCT04624009 (jugular NIRS SjvO₂ vs ScvO₂, ICU).
- **Relevance:** **7/10.** Commercial transcutaneous jugular-NIRS device explicitly targeting non-invasive ScvO₂.
- **Novelty / status:** VO100 places a NIRS optode over the IJV to estimate central venous saturation; validation trials against sampled ScvO₂ continue. The lowest-barrier commercially-available route to the §1.1/§2.1 endpoint.
- **Integration insights:** The deployed-hardware baseline the research devices must beat on accuracy; its known limits (anatomy dependence, tissue-signal contamination) are the same ones §2.1–§2.2 attack with vessel resolution and fluence correction.

### 1.5 — Proof-of-Concept Non-Invasive Estimation of Peripheral Venous Oxygen Saturation (arterio-venous compliance pulse-modulation) *(previously surfaced — foundational method ancestor; re-confirmed this run via PMC snippet)*
- **Year / Venue:** 2017 · *BioMedical Engineering OnLine* 16:60; DOI 10.1186/s12938-017-0351-x; PMC5437414.
- **Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5437414/
- **Relevance:** **6.5/10.** Peripheral venous sO₂ via induced venous pulsation; method ancestor of the e-tattoo / cuff-modulation wearables.
- **Novelty:** Exploits the arterial-vs-venous compliance difference to make venous blood pulsatile, then reads the induced PPG for a regional venous-sO₂ calibration (8 volunteers; SpvO₂ ≈ 3.1 ± 4.2 % below arterial). Siblings in corpus: EMBC digit-cuff modulation (10.1109/embc.2015.7319858), PMC4952148, PMC5655584 co-oximetry comparison (r ≈ 0.81, "significant refinement needed").
- **Integration insights:** The physical principle underneath the UT-Austin arterial+venous e-tattoo line and the §1.1 IJV pulsation sensor — induce or isolate a venous-specific pulsatile signal, then apply dual-wavelength oximetry.

### 1.6 — Multi-Optical Sensing for Estimating SvO₂ and Hematocrit Trends in Extracorporeal Circulation Tubing *(previously surfaced — first logged 2026-11-21; re-confirmed this run)*
- **Year / Venue:** 2026 · ***Optics Express*** **34**(23):44351–44364; DOI **10.1364/OE.615247**; PubMed 43040720.
- **Link / DOI:** https://doi.org/10.1364/OE.615247
- **Relevance:** **6/10** as a transferable technique (⚠ in-line/extracorporeal, not in-vivo non-invasive).
- **Novelty:** Multi-wavelength optical + attention-based multi-task CNN with explicit long-horizon **drift correction**; co-estimates SvO₂ and hematocrit trends in ECC tubing. Companion to the JTEHM in-line sensor (PubMed 41668774).
- **Integration insights:** Attacks the baseline-drift/calibration-stability problem that blocks continuous *wearable* venous oximetry (§1.1 IJV, §1.3 NIRS) — treat as a transferable method, not a non-invasive measurement.

> **Standing lead — §1.NEW TOUCAN-1 combined-arteriovenous noninvasive IJV oximetry** *(first logged 2026-11-23; carried, NOT ranked.)* *Tissue Oxygen Use With Combined Arteriovenous Noninvasive Oximetry (TOUCAN-1)*, **NCT06072755**, University of Wisconsin–Madison. Completed observational trial (20 enrolled, 2024) using **two off-the-shelf pulse oximeters — a finger probe and a neck probe over the IJV** — to non-invasively estimate IJV saturation and whole-body VO₂ against sampled jugular venous blood. ~6.5/10 for in-scope true-venous targeting, but ⚠ **registry entry, no posted results.** Watch for publication. Link: https://clinicaltrials.gov/study/NCT06072755

---

# Topic 2 — Optical imaging techniques for non-invasively obtaining venous blood oxygen

**No new-to-corpus item this run.** The ranked five below carry forward, re-confirmed. New-to-corpus hyperspectral items from 2026-12-09 (§2.NEW-1–4) and the transmissive-detected single-vessel HSI paper re-hit and remain logged (standing leads).

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — the Topic-2 anchor; re-confirmed this run)*
- **Authors:** Garcia-Uribe et al. (Caltech, Wang lab).
- **Year / Venue:** 2023 · preprint **arXiv:2303.10775** (Caltech authors-library record 5jp3j-jnz35).
- **Link:** https://arxiv.org/abs/2303.10775 · https://authors.library.caltech.edu/records/5jp3j-jnz35
- **Relevance:** **9/10.** Direct, vessel-resolved, non-invasive venous saturation at a named deep vein.
- **Novelty:** Dual-wavelength PA + ultrasound images the IJV in 7 healthy volunteers; cohort-average sijvO₂ ≈ 72 ± 7 % (carotid ≈ 96 % in the same subject). Real-time, non-invasive.
- **Integration insights:** The imaging anchor the whole Topic-2 program builds toward — the vessel-resolving counterpart of §1.1's surface device and the §1.NEW probe trial. NIH continuation K99EB035645 extends it to carotid+IJV OEF/CMRO₂; the 2025 SPIE WashU+Philips PA/US carotid+jugular system is the device-engineering sibling.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed this run via the Advanced Science DOI and coilab PDF)*
- **Authors:** Sastry et al. (Caltech, Wang lab).
- **Year / Venue:** 2026 (accepted Jun 2026) · ***Advanced Science*** (Wiley); DOI **10.1002/advs.76366** (e76366); PubMed 42397001; PMC13334587.
- **Link:** https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.76366 · https://coilab.caltech.edu/documents/34878/Sastry-2026-AdvancedScience.pdf
- **Relevance:** **8.5/10.** In-vivo human venous sO₂ with an explicit fluence-correction strategy.
- **Novelty:** Uses the known high oxygenation of arterial blood as an in-situ fluence reference (APM+) to correct deep-tissue PA oximetry. In 8 volunteers at the radial artery–vein pair: APM+ median venous sO₂ **72.3 %** (IQR 8.9 %) vs conventional linear-unmixing 84 ± 2 % / 75.2 % (IQR 34.4 %); phantom median error **2.9 %** vs 9.8 %. Names carotid–IJV + flow as the route to organ O₂ consumption, and DOT/AOT as adjuncts to mitigate ill-posedness.
- **Integration insights:** The concrete illustration of the fluence/spectral-coloring bottleneck that remains the field's center of gravity — the same obstacle §2.5 (dynamic scattering) and GenMC (standing lead) attack from the modeling side.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced)*
- **Year / Venue:** (Human PACT in-vessel flow + oxygenation; corpus id PMC11161372.)
- **Relevance:** **7.5/10.** Per-vessel oxygenation + flow in human vessels.
- **Integration insights:** Co-registered per-vessel flow + sO₂ is exactly the data an O₂-extraction / CMRO₂ estimate needs — shared with the ULM+PA planar-matrix preprint (standing lead) and MOBILE's depth-resolved occlusion readout.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced)*
- **Year / Venue:** (Human retinal vis-OCT oximetry; corpus id s43856-023-00288-8.)
- **Relevance:** **7/10.** Reference vis-OCT venous-oximetry method (retinal veins).
- **Novelty:** Adaptive spectral-contamination removal gives repeatable arterial/venous sO₂ across vessel diameters in 18 volunteers (125 vessels; repeatability ≤ 2.5 %; venous ≈ 72 %, arterial ≈ 95 %).
- **Integration insights:** The vis-OCT venous-oximetry reference; §2.5 is its direct methods descendant pushing to pixel-wise maps.

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14)*
- **Year / Venue:** 2026 · ***Optics & Laser Technology*** **204**:116070; DOI **10.1016/j.optlastec.2026.116070**; ScienceDirect pii S0030399226014210.
- **Link / DOI:** https://doi.org/10.1016/j.optlastec.2026.116070
- **Relevance:** **6.5/10.** Pixel-wise retinal venous/arterial sO₂.
- **Integration insights:** Moves vis-OCT from vessel-averaged to pixel-resolved venous readout — the same vessel→pixel trajectory as the transmissive-detected single-vessel HSI line.

### 2.6 — Feasibility of Continuous Microvascular Tissue Oxygenation Monitoring Using Discrete Optical Semiconductor Devices *(previously surfaced — first logged 2026-11-22; re-confirmed this run)*
- **Year / Venue:** 2026 · ***Biosensors and Bioelectronics*** **294**:118163; DOI **10.1016/j.bios.2025.118163**.
- **Link / DOI:** https://doi.org/10.1016/j.bios.2025.118163
- **Relevance:** **5.5/10** (⚠ microvascular tissue StO₂, not true venous).
- **Integration insights:** Cheap discrete-LED/photodiode front-end — the low-cost wearable end of the same sensing theme as §1.1 and MOBILE; still reports tissue StO₂, not a named-vein sO₂.

### Standing leads carried forward (unchanged; already in corpus) — Topic 2
> **DW-RSOM skin mesoscopy** — *Recording Skin Oxygenation by Dual-Wavelength Ultra-Wideband Optoacoustic Mesoscopy.* 2026 · *npj Imaging* 4(1):51; DOI 10.1038/s44303-026-00184-5; PubMed 42432228; PMC13415847. Human, in-vivo, **explicitly resolves venule-compartment oxygenation**, validated during post-occlusive reactive hyperemia. **~7/10** — the strongest venule-specific optoacoustic result in corpus. Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC13415847/
> **GenMC** — Real-Time Generative Monte Carlo fluence surrogate for quantitative PA. 2026 · arXiv:2609.28261. In-vivo venous sO₂ ≈ 78.05 % vs non-physical uncorrected >100 %; 37 volunteers Fitzpatrick III–V with skin-tone-bias correction. **~7.5/10**; candidate to re-enter the ranked five on journal publication.
> **Transmissive-Detected HSI for Single-Vessel-Resolution Blood Oxygen Mapping** — Shaojun Liu et al.; *BME Frontiers* 6:0211 (16 Dec 2025); DOI 10.34133/bmef.0211; PMC12707973; PubMed 41409377. Single-vessel arterial/venous sO₂ in mouse skin; re-confirmed this run. **~6/10** (preclinical). Link: https://spj.science.org/doi/10.34133/bmef.0211
> **§2.NEW-1 — Next-Generation Flap Monitoring: Systematic Review and Meta-Analysis of Hyperspectral Imaging** — *Arch. Plast. Surg.* 53(1), 30 Jan 2026; DOI 10.1055/a-2660-4344; PMC12858309; PubMed 41625403. HSI tissue-hemoglobin-index **distinguishes venous congestion from arterial occlusion** non-invasively. **~5.5/10** — most venous-relevant HSI item. Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC12858309/
> **§2.NEW-2 — Snapshot Near-Infrared Hyperspectral Imaging for Blood Oxygen Saturation Estimation** — *J. Biomed. Opt.* 31(12):126001, Dec 2026; DOI 10.1117/1.JBO.31.12.126001; PMC13823062; PubMed 43122305. Deep-learning whole-blood sO₂ on phantoms (not venous-specific, not in vivo); transferable technique. **~4.5/10.** Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC13823062
> **MOBILE broadband-PA microvascular probe** — Wei Li et al.; *Nature Communications* 2026; DOI 10.1038/s41467-025-68190-6; PMC12887067. Compact fiber-US PA probe (~40 µm, ~10 mm depth) with cuff venous-occlusion depth-resolved dermal oxygenation. Microvascular/tissue-layer (~6.5/10). Link: https://pmc.ncbi.nlm.nih.gov/articles/PMC12887067/
> **SP-SFDI retinal venous oximetry** — Saccadic-Phase SFDI; *Eye* 2025 Nov;39(16):2872–2883; PubMed 41015611. Venous αSO₂ differs significantly between controls and diabetic retinopathy (p = 0.007). ~6.5/10.
> **Simultaneous 3D co-registered perfusion + oxygenation with ULM, PA, and a planar matrix array** — Davenet, Gateau, Bridal et al. (Sorbonne). arXiv:2608.19823. ⚠ venous specificity not established. ~6/10.
> **DOIT / Ultrasound Optical Tomography deep-tissue trial** — NCT07754500 (Lund). First-in-human UOT for myocardial/heart-depth oxygenation. ⚠ registered, no results. ~5/10 — the adjunct UOT/AOT route APM+ (§2.2) names for breaking PA's fluence ill-posedness. Link: https://clinicaltrials.gov/study/NCT07754500
> **Other standing leads (unchanged, already in corpus):** APM+ sibling corrections and SPOI-AE self-supervised sPA inversion (arXiv:2602.16357), Hybrid-Net DL-qPA (arXiv:2512.15394 / PubMed 41990476 / PMC13122505, *Ultrasonics* 2026), distribution-informed data-driven PA oximetry (arXiv:2403.14863), multiple-illumination learned spectral decoloring (arXiv:2102.11201) + human radial artery–vein application (arXiv:2202.01482), sulfate-phantom PA calibration (arXiv:2512.01458), §2.NEW-3 trauma HSI (10.1038/s41598-026-66067-2), §2.NEW-4 hand-vascular HSI (PubMed 41799671), fRSOM single-capillary mesoscopy (10.1038/s41377-025-02103-6 / PMC12764958), 2025 bone-marrow MSOT (10.1021/acs.nanolett.5c01802 / PMC12893716), QIMS stroke retinal oximetry (10.21037/qims-2024-2712), UTSW retinal hyperspectral system (PMC12997856 / PMC12535261), transcranial-PAT ICP preprint (arXiv:2508.16475), PA vector-tomography deep-vein hemodynamics (*Nat. Biomed. Eng.* 2023, s41551-023-01148-5), UTMB superior-sagittal-sinus cerebral-venous optoacoustic monitor (BOE 2012); vis-OCT: dcBLL (10.1007/s11517-026-03563-7), DGFT (Opt. Lett. 50(4):1061 / PMC13029094), 2022 parafoveal baseline (PMC9133487), 2020 PNAS capillary oximetry (10.1073/pnas.1918546117).

---

## Cross-topic synthesis

- **The one new signal this run is a clinical-validation data point, not a technique advance.** The pediatric Hoffman-index study (§1.2 NEW) quantifies how far non-invasive tissue-StO₂ NIRS sits from true central venous SvO₂ (single-site cerebral NIRS r ≈ 0.55; multisite composite r ≈ 0.72). It confirms two things the corpus has been circling: (i) **multisite / multi-parameter fusion beats a single channel** for venous oxygenation, and (ii) even the best non-invasive NIRS surrogate still only *trends* SvO₂ rather than measuring it absolutely — exactly the gap the vessel-resolving Topic-2 methods (§2.1 PA-IJV, §2.4–2.5 vis-OCT, DW-RSOM) exist to close by reading venous blood directly.
- **The "fuse complementary readouts" theme now has evidence on both sides.** §1.2's multisite-NIRS result is the tissue-level, clinically-deployed echo of §2.NEW-1's finding that an HSI *hemoglobin-volume* parameter (venous congestion) is complementary to an *StO₂* parameter (arterial compromise). Across scales, the practical route to venous-state monitoring keeps looking like **volume/flow + saturation + multiple sites**, not any single optical parameter.
- **The fluence/scattering bottleneck remains the field's center of gravity for the imaging route.** APM+ (§2.2, venous 72.3 % vs uncorrected linear-unmixing 84 %) and GenMC (uncorrected >100 % → corrected 78 %) stay the concrete illustrations; the adjunct UOT/AOT and DOT routes (DOIT trial, APM+'s own roadmap) are the named ways out.
- **Honest volume statement:** genuinely novel non-invasive *venous* oxygen work is published at low volume. This 2-day window yielded exactly one new-to-corpus venous item (a clinical NIRS-vs-SvO₂ correlation study), now ranked at §1.2; no new optical-imaging technique for venous sO₂ appeared. The PA/vis-OCT/NIRS anchors remain the state of the art and carry forward re-confirmed.

---

*Dedup basis: ≈420 unique DOIs / arXiv IDs / PMC / PubMed / NCT / ACTRN identifiers extracted from the prior `scans/` corpus (106 dated files). **One new-to-corpus identifier cleared the dedup check this run:** PubMed 41384916 (*World J. Pediatr. Congenit. Heart Surg.*, Hoffman-index NIRS vs central venous SvO₂, §1.2 NEW) — not present in any prior scan (no prior mention of "Hoffman index", WJPCHS, or PubMed 41384916). Candidates explicitly checked and confirmed already-in-corpus or out of scope this run: 10.1002/advs.76366 / PubMed 42397001 (APM+, §2.2), arXiv:2303.10775 (§2.1), 10.34133/bmef.0211 / PMC12707973 (transmissive single-vessel HSI — in corpus), PubMed 41609283 / 10.1016/j.jacadv.2025.102484 (HF cardiac-MRI SvO₂ model — in corpus, non-optical), PubMed 41335695 (§1.1), 10.1007/s10877-026-01477-1 / PubMed 42606675 (§1.3), 10.1364/OE.615247 (§1.6), 10.1016/j.optlastec.2026.116070 (§2.5), NCT04624009 / NCT06072755 / NCT06004466 (IJV-NIRS registry siblings), arXiv:2512.15394 (Hybrid-Net — in corpus), the 2023 flexible optoacoustic "blood stethoscope" (10.1038/s41467-023-40181-5 — in corpus), the UT-Austin arterial+venous e-tattoo line (in corpus). Page-level `WebFetch` verification was DNS-egress-blocked this run on pubmed.ncbi.nlm.nih.gov, visualize.jove.com and metatoc.com (getaddrinfo ENOTFOUND); §1.2 metadata is cross-referenced from search-index snippets (JoVE Visualize summary + journal "Ahead of Print" listing) and marked ⚠ where DOI/author list could not be page-confirmed. These hosts should be allow-listed in the session's network settings for direct confirmation on future runs.*
