# Venous Blood Oxygen Research Scan — 2026-12-29

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy again blocked outbound HTTPS to every scholarly host.** `WebSearch` worked normally, but `WebFetch` returned `getaddrinfo ENOTFOUND` / host-not-allowed for every host attempted this run (`arxiv.org`, `pubmed.ncbi.nlm.nih.gov`). The session proxy README (`/root/.ccr/README.md`) confirms this pattern is a **network-policy egress block (hosts not allow-listed), not a TLS or proxy misconfiguration** — there is no client-side workaround, and the guidance is to stop after a representative host fails this way rather than probing more sites.

This is now the **eighth consecutive network-restricted run** (2026-12-18, 12-21, 12-22, 12-23, 12-24, 12-25, 12-28, 12-29).

Consequence: **no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and/or **carried forward from prior dated scan files on disk**, and are marked **[snippet-verified only — source page NOT fetched this run]**. Corpus de-duplication (cross-checking against prior dated scans on disk) is solid; new-item metadata is provisional.

*To restore full verification on future runs, the session's network settings need to allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `nature.com`, `coilab.caltech.edu`, `www.degruyterbrill.com`, `thieme-connect.com`, `spiedigitallibrary.org`, `frontiersin.org`, `clinicaltrials.gov`, `anzctr.org.au`.*

---

## Honest state of the field this run

- **Zero genuinely new in-scope items surfaced today.** Across ~6 targeted WebSearches spanning both topics (jugular optical SvO₂ sensing; photoacoustic venous oximetry; vis-OCT retinal venous oximetry; hyperspectral venous-congestion/flap monitoring; diffuse-optical SvO₂/OEF; a broad `extended`-mode "novel non-invasive venous optical method December 2026" sweep; plus a ScvO₂-wearable/clinical sweep), **every relevant hit was already in the corpus.**
- Items re-encountered and explicitly confirmed-as-already-logged this run (grep-checked against on-disk prior scans):
  - Hill 2024 jugular optical-sensing paper (De Gruyter cdbme-2024-2072; DOAJ record) — Topic 1.
  - CANVOS IJV trial (ANZCTR ACTRN12625000866404; flexible optical sensor over the IJV, up to 24 h, validated against venous blood-gas, O₂ER = (SaO₂–SvO₂)/SaO₂) — Topic 1.
  - IJV plethysmographic/ultrasound-optical device (ClinicalTrials.gov NCT06004466, ~100 heart-failure patients) — Topic 1.
  - Mespere VO100 / SjvO₂-by-NIRS line (NCT04624009 critically ill; NCT04778150 liver transplant; NCT01788956 ICU comparison vs central venous catheter, 40 pts) — Topic 1.
  - UT Austin wearable optical **e-tattoo** for deep-neck (jugular) hemodynamic monitoring — already logged; research prototype, not an SvO₂ product.
  - Noninvasix *Livox* ScvO₂ monitor (FDA breakthrough-device designation; BioWorld listing) — already logged; no newer market status found this run.
  - Lynch et al. respiration-locked NIRS cerebral/central venous SvO₂ (R²≈0.80; PMC/UPenn 2014) — already logged — Topic 1.
  - Garcia-Uribe 2023 IJV photoacoustics (arXiv:2303.10775 + Caltech/WUSTL records + 2014 SPIE precursor) — Topic 2.
  - Sastry 2026 APM+ arterial-prior PA venous oximetry (*Advanced Science*, coilab PDF) — Topic 2.
  - Hybrid-Net DL quantitative-sPA (arXiv:2512.15394) — Topic 2, previously logged.
  - Rubinoff 2023 ADS-vis-OCT retinal oximetry (*Communications Medicine*, s43856-023-00288-8) — Topic 2.
  - Next-Generation Flap Monitoring HSI systematic review/meta-analysis (Thieme *Arch. Plast. Surg.*, 10.1055/a-2660-4344 / PMC12858309, Jan 2026) — already logged; tissue StO₂/THI venous-congestion detection.
  - Multi-modal DOSI pulsatile SvO₂/OEF (Lam et al., *J. Biomed. Opt.* 26(8):085002, 2021); hybrid TRS+DCS OEF×flow (JoVE 66062, 2024); Yaqub hybrid DOS critical-care (2024) — already logged — Topic 2.
  - "Validation of a Novel Method for Noninvasive Mixed Venous Oxygen Saturation Monitoring in Anesthetized Children" (PubMed 39093817, 2024) — re-seen this run; **capnography/Fick-based, not an optical method → out of scope for both topics**, noted for completeness.
  - **None is new to this corpus.**
- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** sparse as ever. No new true-venous primary publication appeared in the window. No arterial-SpO₂ padding added.
- **Topic 2 (optical imaging):** the top 5 remain the standing true-venous-relevant imaging anchors (PA of the IJV, APM+ PA, PACT intravascular flow, ADS-vis-OCT, dynamic-scattering vis-OCT). No new imaging paper displaced them.

This is the honest state of a low-volume niche on a single calendar day, now the eighth consecutive network-restricted run returning no new in-scope work. Genuinely novel non-invasive *venous* optical oximetry publishes at low volume, so the ranked lists below are standing anchors (all previously surfaced), re-confirmed against on-disk corpus files and WebSearch snippets, with honest relevance scores.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new item this run. All five are standing anchors, all previously surfaced; re-confirmed this run against corpus files and WebSearch snippets only (source pages could not be fetched — see caveat).*

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein (CANVOS device line) *(previously surfaced — flagship true-venous device; re-confirmed vs corpus/snippet)*
- **Authors:** (as logged in corpus) — research group developing continuous jugular SvO₂ / oxygen-extraction estimation.
- **Year / Venue:** 2024–2025 (per prior scans). The CANVOS ICU validation trial (ANZCTR ACTRN12625000866404) is the clinical-translation vehicle; the registry entry (flexible non-invasive optical sensor placed over the IJV, left in place up to 24 h, calibrated/validated against venous blood-gas analysis in ICU patients, with O₂ER computed as (SaO₂–SvO₂)/SaO₂; no results posted) was re-confirmed via snippet this run. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio (O₂ER).
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, moving beyond single-point estimates toward OER.
- **Integration insight:** Remains the Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling cross-modality comparison.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced; re-confirmed via WebSearch snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access; DOAJ record re-seen this run). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — pulse-oximeter-like optical sensor at the (external) jugular vein for continuous non-invasive SvO₂. Snippet re-confirms the authors' framing: current methods use catheters which are invasive, expensive and high-risk, yielding only discrete measurements; the sensor was tested on a small number of subjects giving estimates in the ~60–90% venous range; no market device yet provides a continuous non-invasive SvO₂ estimate.
- **Novelty:** Small proof-of-concept; a prior corpus note records a strong calibration (r²≈0.95) against measured SvO₂ in related work by the same group.
- **Integration insight:** Optical, surface, continuous, true-venous target — the most direct NIRS-class analogue to the photoacoustic jugular approach (§2.1); a natural low-cost screening companion to imaging methods.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — derives a non-invasive sternal saturation from PPG of intramedullary blood flow, calibrated against pulmonary-artery SvO₂; authors frame it as supporting further technical development, not clinical use yet.
- **Novelty:** Unusual anatomical site (sternum/intramedullary) for a surface optical SvO₂ surrogate.
- **Integration insight:** Expands the menu of surface sites beyond jugular/finger; relevant to where an optical-imaging probe might be placed for central-venous representativeness.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS + IJV plethysmographic/ultrasound-optical device) *(previously surfaced — commercial/translational devices; re-confirmed vs corpus/snippet)*
- **Year / Venue:** device/method literature + ongoing trials. Re-seen via snippet this run: **ClinicalTrials.gov NCT06004466** ("Noninvasive Internal Jugular Venous Oximetry" — a plethysmographic device combining ultrasound imaging with tissue optical modeling to estimate IJV saturation continuously; ~100 heart-failure patients, enrolling, no results); Mespere-line trials (NCT04624009 critically ill; NCT04778150 liver transplant; NCT01788956 ICU vs central venous catheter, ~40 pts, status unknown). No posted results found this run.
- **Relevance:** **7.5/10** — commercial/near-translation jugular optical approaches aimed at ScvO₂ surrogacy; the nearest-to-translation true-venous optical devices.
- **Novelty:** Commercialization/translation pathway; trials specifically test jugular-venous saturation as a stand-in for ScvO₂/SvO₂, and NCT06004466 fuses US anatomy with optical tissue modeling.
- **Integration insight:** Benchmark for clinical acceptability thresholds any imaging method must beat; the trials define the reference comparators (ScvO₂, SvO₂) imaging work should adopt. The US+optical fusion in NCT06004466 structurally resembles the PA+US pairing of §2.1.

### 1.5 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed vs corpus)*
- **Year / Venue:** per corpus record — prospective observational study, near-infrared spectroscopy for mixed-venous SvO₂ and cardiac-output estimation during off-pump coronary artery bypass grafting. **[carried forward from corpus — source page NOT fetched this run]**
- **Relevance:** **7/10** — tests NIRS-derived SvO₂ against an intraoperative reference in a defined surgical cohort; true-venous target, clinical setting.
- **Novelty:** Couples venous-saturation estimation to a hemodynamic output (cardiac output) in a real surgical workflow.
- **Integration insight:** Reinforces that bulk-NIRS venous estimation is feasible in theatre but trend-grade; underlines why vessel-resolved methods (§2.1, §2.4) are needed for absolute SvO₂.

**Also standing in corpus (Topic 1, unchanged):** 2026 *Journal of Critical Care Medicine* cerebral-oxygenation-monitoring review (jugular-bulb SjvO₂ + non-invasive NIRS; doi:10.62838/jccm-2026-0030); Geneva external-jugular vs central-venous correlation study in ICU/COVID/post-transplant patients (unige:182606); UT Austin wearable optical e-tattoo for deep-neck (jugular) PPG hemodynamics; continuous IJV reflectance-oximetry neck sensor; jugular transcutaneous NIRS in pediatric congenital cardiac surgery (PMC7491293, 2020); NIRS vs transcutaneous venous oximetry for jugular SvO₂ (J. Clin. Monit. Comput., 10.1007/s10877-012-9338-0); sublingual-vein NIRS ScvO₂ (*Technology and Health Care*, 2022, thc202793); thenar StO₂ as ScvO₂ surrogate (Intensive Care Med. 10.1007/s00134-009-1410-y; NCT02476630); DOSI thenar venous saturation (2021); mixed-venous tracking via cerebral NIRS oximetry (PMC10709586, 2023, retrospective); MRI-based non-invasive ScvO₂ validation (NCT05161884); MRI T2-based calibration-free venous saturation (US patent 11,026,606); respiration-locked NIRS vs invasive central-venous reference (Lynch 2014, R²≈0.80); artificial-venous-pulse / venous-blood-volume-modulation oximetry (Loughborough thesis; *Physiological Measurement* 28(8), 2007, PubMed 17664681); light-absorption cuff-stimulation venous method (*BioMedical Eng. Online* 2016, 10.1186/s12938-016-0208-8, RMSE 5.31, r 0.72); low-cost ($170) reflectance finger arterial-venous sensor (IEEE MESA 2024, 10.1109/MESA61532.2024.10704852); multi-optical sensing for SvO₂/hematocrit in extracorporeal tubing (first logged 2026-11-21); capnography/Fick noninvasive mixed-venous SvO₂ in anesthetized children (PubMed 39093817, 2024 — **non-optical, out of scope**); NCT06511999 continuous SjO₂ after cardiac arrest (**invasive catheter — out of scope**); hepatic regional-to-venous saturation correlation (NCT01891188). *(All older than the window; carried for the site/method map.)*

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 = the standing true-venous-relevant imaging anchors (all previously surfaced). No new imaging paper this run.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Authors / Year / Venue / Link:** Garcia-Uribe et al., 2023, arXiv:2303.10775 (+ Caltech/WUSTL records; related SPIE 2014 precursor). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — dual-wavelength PAT+US images the IJV and estimates s_ijvO₂ ≈ 72 ± 7% in 7 healthy volunteers. Snippet this run re-affirms the rationale: PA measurement can estimate brain O₂ consumption non-invasively in real time because the IJV drains the intracranial circulation. True intravascular venous saturation, central-adjacent vessel; authors propose extension to hepatic/femoral/renal veins. Related patent literature previously logged (US 12,076,138 B2 — US-guided optoacoustic oximetry of the left innominate vein to estimate central vena cava saturation).
- **Novelty:** Demonstrated depth-resolved, vessel-specific venous oximetry in humans at a clinically meaningful site.
- **Integration insight:** The direct imaging counterpart to Topic-1 §1.1/§1.2/§1.4 — same IJV target, enabling head-to-head cross-modality validation. The esophageal PA-TEE line (Li/Aguirre–Tearney, SPIE 9689, 2016) is the minimally-invasive cousin aimed at true mixed-venous SvO₂.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+) *(previously surfaced; re-confirmed via snippet)*
- **Authors / Venue:** Sastry et al., 2026, *Advanced Science* (Caltech coilab PDF, received Jan 2026). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — estimates venous sO₂ in radial artery–vein pairs (evaluated in 8 healthy adult volunteers); APM+ uses the fact that healthy arterial sO₂ is high (>95%) to locally calibrate optical fluence in tissue, correcting spectral coloring. Snippet this run re-confirms two stated limitations: the method gives a single arterial estimate rather than a full arterial+venous map, and it is less accurate for darker skin tones. *(Forearm, not deep central vein.)*
- **Novelty:** In-vivo fluence calibration from the arterial prior, tightening deep-tissue venous estimates.
- **Integration insight:** Addresses the central spectral-coloring/fluence problem that limits quantitative venous PA oximetry at depth — a methodological enabler for §2.1-style work. The darker-skin-tone accuracy gap is an equity flag any PA-oximetry translation must address.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2024, *Biomedical Optics Express* 15(5):2741 (opg.optica.org). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — PACT visualizes transient oxygenation variations inside human veins during fist-clenching; intravascular, venous-inclusive.
- **Novelty:** Exploits oxygenation heterogeneity as endogenous contrast for intravascular flow/oxygen mapping.
- **Integration insight:** Links venous oxygenation to dynamic hemodynamics — relevant to OER-style endpoints (§1.1). Related anchor: Zhang et al., *Nature Biomed. Eng.*, 2023 (s41551-023-01148-5) — photoacoustic vector tomography quantifying hemodynamics in veins >5 mm deep in hands/arms.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed vs corpus/snippet)*
- **Authors / Year / Venue:** Rubinoff et al., 2023, *Communications Medicine* (Nature), s43856-023-00288-8. Re-seen via snippet this run. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — depth-resolved retinal arterial AND venous sO₂; adaptively removes vessel-specific spectral contaminants (≤2.5% repeatability across 125 vessels in 18 participants; agreement within ~2.1% of pulse oximetry; healthy arterial/venous ≈95%/72%).
- **Novelty:** Removes spectral contaminants that previously limited human vis-OCT venous reliability.
- **Integration insight:** Most mature vessel-resolved *venous* optical oximetry in humans; its decoloring strategy is conceptually transferable to PA (cf. §2.2).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Relevance:** **7/10** — pixel-wise retinal sO₂ (arteries + veins) via dynamic multiple-scattering contrast.
- **Novelty:** Turns a confound (multiple scattering) into oximetric signal; finer spatial resolution than vessel-averaged methods.
- **Integration insight:** Pushes vis-OCT toward capillary/venule-level venous mapping — complements §2.4.

**Also standing in corpus (Topic 2, unchanged):** Lee 2026 FD-PAM — Frequency-Domain Photoacoustic Microscopy (Lee, Eom, Wang, *Photoacoustics* 2026, 10.1016/j.pacs.2026.100834; **out-of-scope — general sO₂-imaging method, not vein-specific**); Hybrid-Net / DL quantitative-sPA fluence-free segmentation + oxygenation (arXiv:2512.15394; PubMed 41990476 / PMC13122505, *Ultrasonics* 2026); SPOI-AE self-supervised spectroscopic-PA inversion (arXiv:2602.16357, Feb 2026); multiple-illumination learned spectral decoloring (arXiv:2102.11201) + human radial artery–vein application (arXiv:2202.01482) + 3D vascular sO₂ learning (arXiv:2005.01089) + LSD-qPAI (arXiv:1902.05839) + O-Net (arXiv:1911.01935); distribution-informed wavelength-flexible data-driven PA oximetry (arXiv:2403.14863); PA transesophageal echocardiography (PA-TEE) continuous SvO₂ in swine (SPIE 9689:96892U, 2016 — minimally invasive, true-SvO₂ target); handheld optoacoustic sensor for local arterial/venous vascular oxygenation (Optics Letters 45(24), 2020); acousto-optic + microbubble deep-vessel oxygenation feasibility (Springer chapter, 10.1007/978-1-4614-1566-4_41); snapshot NIR-HSI + DL blood-sO₂ estimation (J. Biomed. Opt. 31(12):126001 / PMC13823062, 2026 — general sO₂, feasibility); multispectral dynamic blood-oxygen pseudo-color mapping (PubMed 41985484, *Biomed. Phys. Eng. Express* 2026 — relative, general sO₂); sulfate/blood-mimicking-dye PA calibration phantoms (arXiv:2512.01458); LED-based PA oxygen-saturation imaging (Sensors 2021, 10.3390/s21010283 / PMC7795655); Panula et al. discrete-optical-semiconductor microvascular StO₂ (*Biosensors and Bioelectronics* 294:118163, 2026 — StO₂, microvascular, not central venous); SFDI vascular-occlusion-test tissue-hemoglobin-dynamics (PubMed 41824643, *J. Vascular Research* 63(4):255, Karger — StO₂); Frontiers in Photonics 2026 diffuse-optics editorial (10.3389/fphot.2026.1842429 — review); multi-modal DOSI resolving pulsatile hemodynamics for SvO₂/OEF (Lam et al., *J. Biomed. Opt.* 26(8):085002, 2021); hybrid TRS+DCS OEF×flow oxygen-metabolism monitoring (JoVE 66062, 2024); hybrid NIRS-DOS microvascular OEF/reactive-hyperemia in critical care (Yaqub 2024); hybrid diffuse-optics OEF for RBC-transfusion brain/muscle effects (medRxiv 2024.02.13.24302577); FetalSenseM V2 wearable multi-wavelength NIRS placental oximetry (arXiv:2610.06091); diffusion-corrected Beer-Lambert vis-OCT (dcBLL, 10.1007/s11517-026-03563-7); DGFT vis-OCT (Opt. Lett. 50(4):1061 / PMC13029094); ULM+PA planar-matrix-array 3D perfusion+oxygenation (arXiv:2608.19823, Davenet et al., Aug 2026 — in vitro, 60–95% sO₂ at 5 wavelengths); 3D-PAULM (bioRxiv/npj 2026); SPIE 2026 whole-blood diffuse-reflectance HSI algorithm comparison (10.1117/12.3081303); Next-Generation Flap Monitoring HSI systematic review/meta-analysis (Thieme *Arch. Plast. Surg.*, 10.1055/a-2660-4344 / PMC12858309, Jan 2026 — THI/NIR-PI differentiate venous congestion from arterial occlusion; tissue StO₂/THI); HSI free-flap diagnostic-accuracy study (THI ≥53% predicts venous congestion; higher sensitivity than clinical exam within first 24 h); HSI kidney-malperfusion/venous-congestion porcine model (MDPI Electronics 14(17):3439, 2025); porcine gracilis-flap HSI arterial-vs-venous malperfusion (10.1007/s10006-026-01684-9, PubMed 43193691); oral-cavity free-flap HSI feasibility (Felicio-Briegel, *Lasers Surg. Med.* 2024); *Current Treatment Options in Cardiovascular Medicine* 2026 PA/US vascular-phenotyping review (10.1007/s11936-026-01162-1 — review, out of scope); AIUM 2026 point-of-care PA deep-tissue oxygenation abstract (10.1002/jum.18_70556); PA muscle-oxygenation biomarker in sickle-cell mice (Morin et al., 10.1007/s11307-026-02095-8); fRSOM single-capillary mesoscopy (10.1038/s41377-025-02103-6 / PMC12764958); UTMB superior-sagittal-sinus cerebral-venous optoacoustic monitor (BOE 2012); 2020 PNAS vis-OCT capillary oximetry (10.1073/pnas.1918546117); wireless implantable NIRS StO₂ probe for flaps/grafts (*Nature Communications* 2022, s41467-022-30594-z); wearable textile multi-wavelength NIRS StO₂ sensor (U. Bern spinoff, conference). *(Context/standing leads; none vein-specific-new this run.)*

---

## Cross-topic synthesis

1. **A quiet, network-restricted run with no new in-scope item — the eighth in a row.** The session reached WebSearch but no publisher host (`WebFetch` to both `arxiv.org` and `pubmed.ncbi.nlm.nih.gov` returned `ENOTFOUND`; the proxy README confirms a hard egress allow-list block, not a fixable TLS/proxy issue), so **nothing could be re-fetched or independently metadata-verified** — identical to 2026-12-18, 12-21, 12-22, 12-23, 12-24, 12-25 and 12-28. Every relevant hit today was already logged. Treat this as an honest low-volume stretch, not a scanning gap. (Fix for verification: allow the scholarly hosts in the caveat.)

2. **Topic 1 remains genuinely sparse.** The true-venous frontier is still the same handful of jugular/sternal/NIRS efforts (§1.1–§1.5), none regulatory-cleared for continuous use, most with wide limits of agreement vs the PA-catheter reference. Commercial wearables remain arterial-SpO₂ only; there is no cleared continuous non-invasive SvO₂/ScvO₂ product (Noninvasix's *Livox* holds only an FDA breakthrough-device designation). The clinical-validation pipeline is now several registered trials deep (CANVOS ACTRN12625000866404, NCT06004466, NCT04624009, NCT04778150, NCT01788956) but none has posted results.

3. **The methodological divide holds.** Surface **tissue** StO₂ (HSI, bulk NIRS, SFDI, muscle PA, Panula-style discrete-LED microvascular sensing, snapshot/multispectral imagers) responds to venous events but cannot isolate venous blood. **Vessel-resolved** modalities therefore carry the venous-specific burden: PA of the IJV (§2.1) and vis-OCT retinal oximetry (§2.4/§2.5) remain the only methods demonstrating true intravascular venous sO₂ in humans; PA-TEE adds a minimally-invasive esophageal route to true mixed-venous SvO₂ in large animals.

4. **Convergent anatomical targets stay the most actionable opportunity.** Topic 1's strongest device (§1.1 continuous IJV SvO₂, CANVOS trial), the US+optical IJV device (§1.4, NCT06004466), and Topic 2's anchor (§2.1 PA of the IJV) all share the internal jugular vein — making cross-modality human validation unusually tractable. The recurring US+optical pairing (NCT06004466; the PA+US systems of §2.1) suggests anatomical co-registration is becoming the field's default architecture.

5. **Fluence/spectral-coloring correction remains the shared enabler — and an equity issue.** APM+'s arterial-prior fluence calibration (§2.2) and ADS-vis-OCT's spectral-contaminant removal (§2.4) solve the same problem in two modalities; progress on either transfers conceptually and is the main lever for turning qualitative venous contrast into quantitative SvO₂. APM+'s own stated accuracy gap for darker skin tones is a reminder that fluence-correction methods must be validated across skin pigmentation before clinical translation. The DOSI pulsatile-hemodynamics route (Lam et al.) remains the one diffuse-optics path that explicitly separates SvO₂/OEF from SaO₂ — venous specificity can also come from temporal (pulsatile) rather than spatial resolution.

---

*Generated 2026-12-29. No new in-scope items surfaced this run; all ranked entries are standing corpus anchors re-confirmed via WebSearch snippets and on-disk corpus files, with honest relevance scores. Metadata is snippet-verified only (WebFetch to scholarly hosts blocked by session network policy — `arxiv.org` and `pubmed.ncbi.nlm.nih.gov` both returned `getaddrinfo ENOTFOUND`; `/root/.ccr/README.md` confirms a hard egress allow-list block with no client-side workaround, and advises stopping after repeated identical failures). Corpus de-duplication was performed against on-disk prior scan files (grep-verified) and is reliable.*
