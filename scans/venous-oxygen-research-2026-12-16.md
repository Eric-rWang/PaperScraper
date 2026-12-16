# Venous Blood Oxygen — Non-Invasive Optical Monitoring: Daily Research Scan
**Date (UTC):** 2026-12-16
**Agent:** PaperScraper daily literature scan
**Topics:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (PA/PACT, NIRS, DOI/DOT, hyperspectral, vis-OCT, SFDI).

---

## Executive summary / honesty statement

- **No new-to-corpus item cleared the dedup check this run (previous scan 2026-12-15).** Across ~11 searches (several extended) spanning non-invasive venous SvO₂/ScvO₂ optical sensing, photoacoustic jugular oximetry, the newest arXiv PA preprints, vis-OCT retinal venous oximetry, NIRS/wearable ScvO₂ clinical validation, diffuse-optics / SFDI venous saturation, hyperspectral venous congestion, Biomedical Optics Express PA oximetry, and deep-learning fluence-correction PA, **every identifier surfaced was already in corpus.** The Topic-1 and Topic-2 ranked fives therefore carry forward, re-confirmed via independent search-index snippets. No padding with arterial-only SpO₂ work.
- **Context:** The prior run (2026-12-15) was a productive day that added 5 new items (De Gruyter EJV optical probe, DL spectroscopic PA segmentation, FDA blood-mimicking dye phantoms, diffusion-corrected vis-OCT, sulfate phantoms) plus a new journal version of the sternal-PPG line. A one-day window (Dec 15 → Dec 16) yielding zero new venous-specific items is the expected baseline for this low-volume niche, not a scan failure — as repeatedly logged, genuinely novel non-invasive **venous** oxygen work appears at a rate of roughly one new-to-corpus item every few days.
- **One metadata discrepancy noted (no new paper):** A search snippet for the already-in-corpus Hill et al. De Gruyter EJV paper (cdbme-2024-2072) reported an estimated venous saturation of **93.2 % [IQR 91.1–93.9 %]** "agreeing with 92–95 % peripheral ranges," whereas prior scans logged ~70–72 % for the external-jugular SvO₂ target. This is almost certainly a different quantity in the paper (a peripheral/arterial comparison figure vs. the venous estimate), not a new result; the paper itself remains in corpus. Flagged here only for corpus hygiene — the publisher page could not be opened to resolve it (see verification note).

**Verification note:** Page-level `WebFetch` was egress-blocked this run — **`arxiv.org` returned `getaddrinfo ENOTFOUND`** on a direct list-page fetch, and prior runs recorded the same for `pubmed.ncbi.nlm.nih.gov`, `link.springer.com`, `doi.org`, ScienceDirect, De Gruyter and Optica. All metadata below and the dedup checks were therefore verified against **WebSearch result snippets only**, not by loading source pages. To enable direct page confirmation on future runs, **`arxiv.org`, `pubmed.ncbi.nlm.nih.gov`, `opg.optica.org`, `link.springer.com`, `doi.org`, `sciencedirect.com` and `degruyterbrill.com` should be allow-listed in the session's network settings.**

---

# Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

Ranked by relevance to a **true, named-vein, non-invasive venous saturation** target. **No new-to-corpus item this run** — the ranked five carry forward, re-confirmed via snippet.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed this run)*
- **Authors:** IEEE EMBC 2025 author group (flexible IJV sensor-array team).
- **Year / Venue:** 2025 · **IEEE EMBC 2025** proceedings (doc 11254941); PubMed 41335695; DOI 10.1109/EMBC58623.2025.11254941.
- **Link:** https://doi.org/10.1109/embc58623.2025.11254941 · https://pubmed.ncbi.nlm.nih.gov/41335695/
- **Relevance:** **9.5/10.** True non-invasive venous saturation at a named deep vein (IJV), continuous, with an oxygen-extraction readout.
- **Novelty:** Flexible sensor array reads IJV pulsations to estimate venous saturation and the oxygen-extraction ratio non-invasively; tested in 6 healthy adults. Authors note larger validation and direct blood-gas comparison remain required.
- **Integration insights:** The surface-sensor counterpart of the §2.1 photoacoustic IJV imaging line. The shared unsolved step across the jugular program is separating venous from arterial/tissue signal at depth; this device attacks it with pulsation gating rather than spectral/acoustic vessel resolution. The yardstick against which optical (Topic-2) venous methods are judged.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced — first logged 2026-12-15; re-confirmed this run)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty (Canterbury / Chase–Pretty group).
- **Year / Venue:** 2024 · *Current Directions in Biomedical Engineering* (De Gruyter); DOI 10.1515/cdbme-2024-2072.
- **Link / DOI:** https://doi.org/10.1515/cdbme-2024-2072
- **Relevance:** **8.5/10.** Pulse-oximeter-like optical probe aimed at continuous SvO₂ at the external jugular vein (EJV) — a genuine venous target.
- **Novelty:** Proof-of-concept (3 subjects) that optically identifies the EJV waveform and returns an SvO₂ estimate. ⚠ A fresh snippet this run quoted "93.2 % [IQR 91.1–93.9 %]" for an estimated saturation; prior scans logged ~70–72 % for the venous target — likely two different quantities in the paper (peripheral/arterial comparison vs. venous estimate), unresolved because the De Gruyter page is unreachable.
- **Integration insights:** The explicit **optical (not photoacoustic) jugular-vein** entry in the corpus, from the same lineage as the peripheral arterio-venous-compliance method (§1.5) and a likely methodological precursor to the EMBC-2025 IJV flagship (§1.1) — evidence of one coherent program converging on the jugular as the most accessible deep venous site for non-invasive optics.

### 1.3 — Near-Infrared Spectroscopy for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed this run)*
- **Year / Venue:** 2026 · *Journal of Clinical Monitoring and Computing* (Springer); DOI 10.1007/s10877-026-01477-1; PubMed 42606675.
- **Link / DOI:** https://link.springer.com/article/10.1007/s10877-026-01477-1
- **Relevance:** **7.5/10.** Jugular/cerebral NIRS vs mixed venous saturation (SvO₂) in 25 adults during off-pump CABG.
- **Novelty:** After one-point calibration, calibrated cerebral oximetry over the IJV tracked SvO₂ with bias 0.8 % (LoA −7.8 to 9.4 %); jugular NIRS bias 2.0 % (LoA −14.9 to 18.9 %); accuracy varied with IJV depth (best ~1.38 cm). The calibration requirement means the method is not fully non-invasive.
- **Integration insights:** Clinical-grade evidence that NIRS can track SvO₂ intra-operatively — supports the surrogate-monitoring use case and lands in the "useful for trending, not yet absolute" regime that motivates the Topic-2 vessel-resolving program.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed this run)*
- **Year / Venue:** *J. Cardiothorac. Vasc. Anesth.* line; Mespere LifeSciences VO100. Corpus id S1053-0770(23)00782-6. Registered validation: NCT04624009 (jugular NIRS SjvO₂ vs ScvO₂, ICU); also NCT04778150 (liver transplantation).
- **Relevance:** **7/10.** Commercial transcutaneous jugular-NIRS device explicitly targeting non-invasive ScvO₂.
- **Novelty / status:** Places a NIRS optode over the IJV to estimate central venous saturation; validation trials against sampled ScvO₂ continue. The lowest-barrier commercially available route to the §1.1/§2.1 endpoint.
- **Integration insights:** The deployed-hardware baseline research devices must beat on accuracy; its known limits (anatomy dependence, tissue-signal contamination) are the same ones §2.1–§2.2 attack with vessel resolution and fluence correction.

### 1.5 — Proof-of-Concept Non-Invasive Estimation of Peripheral Venous Oxygen Saturation (arterio-venous compliance pulse-modulation) *(previously surfaced — foundational method ancestor; re-confirmed this run)*
- **Year / Venue:** 2017 · *BioMedical Engineering OnLine* 16:60; DOI 10.1186/s12938-017-0351-x; PMC5437414.
- **Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5437414/
- **Relevance:** **6.5/10.** Peripheral venous sO₂ via induced venous pulsation; method ancestor of the e-tattoo / cuff-modulation wearables.
- **Novelty:** Exploits the arterial-vs-venous compliance difference to make venous blood pulsatile, then reads the induced PPG for a regional venous-sO₂ calibration (8 volunteers; SpvO₂ ≈ 3.1 ± 4.2 % below arterial; r² = 0.95 between modulation ratio and measured SvO₂).
- **Integration insights:** The physical principle underneath the §1.1 IJV pulsation sensor and the UT-Austin arterial+venous e-tattoo line — induce or isolate a venous-specific pulsatile signal, then apply dual-wavelength oximetry.

> **Standing leads carried forward — Topic 1 (NOT ranked):**
> - **TOUCAN-1 combined-arteriovenous non-invasive IJV oximetry** (NCT06072755, Univ. Wisconsin–Madison) — completed observational trial (20 enrolled, 2024) using a finger probe + neck probe over the IJV to estimate IJV saturation and whole-body VO₂ vs sampled jugular blood. ⚠ registry entry, no posted results. ~6.5/10.
> - **IJV/EJV optical-sensing registry siblings** — NCT06004466 (NTU, ultrasound-guided plethysmographic IJV saturation device, ~100 patients incl. heart failure); ACTRN12625000866404 (Australian ICU trial validating a non-invasive optical sensor over IJV/femoral vein vs blood-gas). Registry/feasibility stage, no new results this run.
> - **Sternal PPG for mixed venous SvO₂** — 2026 · *Med. Biol. Eng. Comput.*; DOI 10.1007/s11517-026-03648-3 (journal version of the proof-of-concept first logged 2026-09-08). Non-vessel-resolved trend method. ~5.5/10.
> - **Correlation between cerebral NIRS + Hoffman index and central venous saturation in pediatric CHD surgery** — *World J. Pediatr. Congenit. Heart Surg.* (SAGE), PubMed 41384916. Multisite-NIRS Hoffman index correlated with SvO₂ r ≈ 0.72 vs 0.55 for cerebral NIRS alone (41 patients). Tissue-StO₂ surrogate. ~6.5/10.
> - **Multi-Optical Sensing for SvO₂/Hematocrit in extracorporeal circulation tubing** — 2026 · *Optics Express* 34(23):44351; DOI 10.1364/OE.615247. In-line/ECC, not in-vivo; transferable drift-correction method. ~6/10.
> - **Capnodynamic non-invasive mixed-venous SvO₂** (NCT06632197) — non-optical, in corpus.

---

# Topic 2 — Optical imaging techniques for non-invasively obtaining venous blood oxygen

Ranked by relevance to **venous** (not arterial) oxygenation; vessel-agnostic technique included when directly transferable to venous, with the reason stated. **No new-to-corpus item this run** — the ranked five carry forward, re-confirmed via snippet.

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — the Topic-2 anchor; re-confirmed this run)*
- **Authors:** Garcia-Uribe et al. (Caltech, Wang lab).
- **Year / Venue:** 2023 · preprint **arXiv:2303.10775** (Caltech authors-library record 5jp3j-jnz35).
- **Link:** https://arxiv.org/abs/2303.10775 · https://authors.library.caltech.edu/records/5jp3j-jnz35
- **Relevance:** **9.5/10.** Direct, vessel-resolved, non-invasive venous saturation at a named deep vein.
- **Novelty:** Dual-wavelength PA + ultrasound images the IJV in 7 healthy volunteers; cohort-average sijvO₂ ≈ 72 ± 7 % (carotid ≈ 96 % in the same subject), real-time, non-invasive.
- **Integration insights:** The canonical demonstration that photoacoustics can reach a named deep vein non-invasively in humans — the vessel-resolving counterpart of §1.1's surface device, and still the Topic-2 gold anchor.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed this run)*
- **Authors:** Sastry et al. (Caltech, Wang lab).
- **Year / Venue:** 2026 (received 5 Jan 2026; accepted 8 Jun 2026) · *Advanced Science* (Wiley); DOI 10.1002/advs.76366 (e76366); PubMed 42397001; PMC13334587.
- **Link:** https://doi.org/10.1002/advs.76366 · https://coilab.caltech.edu/documents/34878/Sastry-2026-AdvancedScience.pdf
- **Relevance:** **9/10.** In-vivo human venous sO₂ with an explicit fluence-correction strategy.
- **Novelty:** Uses the known high oxygenation of arterial blood as an in-situ fluence reference (APM+) to correct deep-tissue PA oximetry. In 8 volunteers at the radial artery–vein pair: APM+ median venous sO₂ **72.3 %** vs conventional linear-unmixing ~84 %; phantom true-70 % recovered as 69.2 % (APM+) vs 98.5 % (linear); median estimation error 2.9 % vs 9.8 %.
- **Integration insights:** The leading 2026 true-venous photoacoustic result; its fluence-via-artery strategy directly informs how to make venous unmixing quantitative at depth, and is the concrete illustration of the field's central spectral-coloring bottleneck.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed this run)*
- **Year / Venue:** Human PACT in-vessel flow + oxygenation; *Biomedical Optics Express* 15(5):2741; corpus id PMC11161372.
- **Link:** https://opg.optica.org/boe/fulltext.cfm?uri=boe-15-5-2741
- **Relevance:** **7.5/10.** Per-vessel oxygenation + flow in human vessels.
- **Integration insights:** Co-registered per-vessel flow + sO₂ is exactly the data an O₂-extraction / CMRO₂ estimate needs — the measurement substrate for turning a venous saturation into a venous-return / metabolic readout.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed this run)*
- **Authors:** Rubinoff et al.
- **Year / Venue:** 2023 · *Communications Medicine*; s43856-023-00288-8; PMC10126115.
- **Link:** https://www.nature.com/articles/s43856-023-00288-8
- **Relevance:** **7/10.** Reference vis-OCT venous-oximetry method (retinal veins).
- **Novelty:** Adaptive spectral-contamination removal gives repeatable arterial/venous sO₂ across vessel diameters in 18 volunteers (125 vessels; repeatability ≤ 2.5 %; venous ≈ 72 %, arterial ≈ 95 %).
- **Integration insights:** The vis-OCT venous-oximetry reference; the diffusion-corrected and dynamic-multiple-scattering vis-OCT lines (carried below) are its direct methods descendants pushing toward pixel-wise venous maps.

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed this run)*
- **Year / Venue:** 2026 · *Optics & Laser Technology* 204:116070; DOI 10.1016/j.optlastec.2026.116070; ScienceDirect pii S0030399226014210.
- **Link / DOI:** https://doi.org/10.1016/j.optlastec.2026.116070
- **Relevance:** **6.5/10.** Pixel-wise retinal venous/arterial sO₂.
- **Integration insights:** Moves vis-OCT from vessel-averaged to pixel-resolved venous readout; the scattering-aware light-transport insight is physically transferable to other optical venous-oximetry models (incl. photoacoustic unmixing).

### Standing leads carried forward — Topic 2 (NOT ranked)

> - **⭐ DL spectroscopic PA segmentation + sO₂** — Shang, Jandhyala, Wu, Hoffer-Hawlik, Van Namen, O'Donnell, Luke (Dartmouth / Luke group). arXiv:2512.15394 (Dec 2025). Jointly segments vessels and regresses sO₂, aiming to reduce reliance on explicit fluence estimation; successor to O-Net (arXiv:1911.01935). Vessel-agnostic but transferable — a segmented vein's sO₂ is a direct output. ~7.5/10.
> - **Blood-mimicking dye phantoms for PA-oximetry accuracy** — Zhou, Wang, Wear, Pfefer, Jokerst, Vogt. 2026 · *Photoacoustics* 47:100795; DOI 10.1016/j.pacs.2026.100795. FDA-recognized Regulatory Science Tool; sO₂ 40–100 % (covers venous 60–80 % band). Metrology, not a new venous measurement. ~7/10.
> - **GenMC — Real-Time Generative Monte Carlo fluence surrogate for quantitative PA** — arXiv:2609.28261 (Sep 2026). In-vivo venous sO₂ ≈ 78.05 % vs non-physical uncorrected >100 %; 37 volunteers Fitzpatrick III–V with skin-tone-bias correction. ~7.5/10; candidate to re-enter the ranked five on journal publication.
> - **SPOI-AE** — self-supervised autoencoder for spectroscopic PA pixel unmixing with fluence correction. arXiv:2602.16357. ~6.5/10.
> - **DW-RSOM skin mesoscopy** — *Recording Skin Oxygenation by Dual-Wavelength Ultra-Wideband Optoacoustic Mesoscopy.* 2026 · *npj Imaging* 4(1):51; DOI 10.1038/s44303-026-00184-5; PMC13415847. Human in-vivo, explicitly resolves venule-compartment oxygenation during post-occlusive reactive hyperemia. ~7/10 — strongest venule-specific optoacoustic result in corpus.
> - **Diffusion-corrected Beer-Lambert vis-OCT for retinal vessels** — 2026 · *Med. Biol. Eng. Comput.*; DOI 10.1007/s11517-026-03563-7; PubMed 42008039. Pixel-wise arterial+venous retinal sO₂ via a diffusion-corrected transport model. ~7/10.
> - **Phantom / metrology:** sulfate phantoms for NIR PA whole-blood response at selected saturations (arXiv:2512.01458); anthropomorphic oximetry-validation phantoms (arXiv:2503.23161); snapshot NIR hyperspectral blood-sO₂ DL on phantoms (*J. Biomed. Opt.* 31(12):126001; PMC13823062).
> - **Hyperspectral venous congestion:** HSI flap-monitoring review (*Arch. Plast. Surg.* 53(1); 10.1055/a-2660-4344); HSI kidney-malperfusion/venous-congestion porcine model (MDPI *Electronics* 14(17):3439, 2025); free-flap HSI tissue-hemoglobin-index venous-congestion cutoff (2023). Tissue/congestion-level, not true SvO₂.
> - **Other anchors unchanged:** Lee et al. frequency-domain PA microscopy (*Photoacoustics* 2026, coilab 34594); Hybrid-Net DL-qPA (*Ultrasonics* 2026); SP-SFDI retinal venous oximetry (*Eye* 2025;39(16):2872); transmissive-detected HSI single-vessel mapping (*BME Frontiers* 6:0211); MOBILE broadband-PA microvascular probe (*Nat. Commun.* 2026, PMC12887067); discrete-optical-semiconductor microvascular StO₂ (*Biosensors & Bioelectronics* 294:118163); DOIT/UOT deep-tissue trial (NCT07754500); PA vector-tomography deep-vein hemodynamics (*Nat. Biomed. Eng.* 2023); 2020 PNAS vis-OCT capillary oximetry (10.1073/pnas.1918546117).

---

## Cross-topic synthesis

1. **A zero-new-item day is the expected baseline for this niche, not a gap.** This run confirms the repeatedly-logged volume statement: genuinely novel non-invasive **venous** oxygen work appears at roughly one new-to-corpus item every few days. The productive prior run (2026-12-15, five new items) was followed by a quiet one-day window — normal cadence. The PA / vis-OCT / NIRS anchors remain the state of the art and carry forward re-confirmed.

2. **The jugular remains the consolidating non-invasive venous site across both modalities.** Topic-1's EMBC-2025 IJV flagship (§1.1) and the De Gruyter EJV optical probe (§1.2), together with Topic-2's photoacoustic IJV anchor (§2.1), continue to converge on the neck veins as the most accessible deep venous target. The Canterbury (Chase/Pretty) group visibly spans the peripheral arterio-venous-compliance method and the jugular optical probe — a coherent program, not isolated one-offs.

3. **Fluence / light-transport correction stays the shared obstacle, attacked from three directions.** APM+ (§2.2) uses an arterial sO₂ prior; the DL spectroscopic PA and GenMC/SPOI-AE lines try to sidestep or learn fluence; and the diffusion-corrected / dynamic-scattering vis-OCT work replaces Beer-Lambert with scattering-aware transport. All target the same root cause of biased **venous** (low-saturation) readings, where fluence errors bite hardest — and the growing phantom/metrology stack (FDA dye phantoms, sulfate phantoms, anthropomorphic phantoms) is what will let these competing venous claims be compared on equal, regulatory-grade footing.

4. **Honest state of the field:** true non-invasive **absolute SvO₂** remains low-volume and early-stage. Most adjacent work is either (a) tissue-level StO₂ used as a surrogate (NIRS/thenar, Hoffman index r ≈ 0.55–0.72), (b) trend-rather-than-absolute monitoring (sternal PPG), or (c) technique/metrology advances not yet demonstrated on a named deep vein. The 2026 momentum is strongest in photoacoustic + vis-OCT fluence/scattering correction and in phantom standardization — both enabling rather than end-point results.

---

*Dedup basis: ≈420+ unique DOIs / arXiv IDs / PMC / PubMed / NCT / ACTRN / conference identifiers extracted from the prior `scans/` corpus (110 dated files through 2026-12-15). **Zero new-to-corpus identifiers cleared the dedup check this run.** Candidates explicitly checked and confirmed already-in-corpus or out of scope: 10.1109/embc58623.2025.11254941 (§1.1), 10.1515/cdbme-2024-2072 (§1.2), 10.1007/s10877-026-01477-1 (§1.3), arXiv:2303.10775 (§2.1), 10.1002/advs.76366 / PubMed 42397001 (§2.2), PMC11161372 (§2.3), s43856-023-00288-8 (§2.4), 10.1016/j.optlastec.2026.116070 (§2.5), arXiv:2512.15394 / arXiv:2602.16357 / arXiv:2609.28261 (PA DL/fluence standing leads), arXiv:2512.01458 / arXiv:2503.23161 / PMC13823062 (phantom/metrology), MDPI Electronics 14(17):3439 (HSI venous-congestion model), NCT06632197 (capnodynamic), NCT04624009 / NCT04778150 (VO100), NCT06004466 / NCT06072755 / ACTRN12625000866404 (IJV/EJV registry siblings), 10.1007/s11517-026-03648-3 (sternal PPG), PubMed 41384916 (pediatric NIRS/Hoffman). Page-level `WebFetch` verification was egress-blocked this run — `arxiv.org` returned `getaddrinfo ENOTFOUND`; all metadata is cross-referenced from search-index snippets only. **`arxiv.org`, `pubmed.ncbi.nlm.nih.gov`, `opg.optica.org`, `link.springer.com`, `doi.org`, `sciencedirect.com` and `degruyterbrill.com` should be allow-listed in the session's network settings for direct page confirmation on future runs.***
