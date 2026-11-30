# Deep Learning Super-Resolution for MRI in Low- and Middle-Income Countries: A Scoping Review

Reproducible analysis code, public evidence tables, and publication figures for our scoping review of deep-learning MRI super-resolution and enhancement studies (2020–2025).

## Summary

| Metric | Value |
|---|---|
| Included studies (final corpus) | **45** (24 strict SR-primary; 183 screened, 48 scored by 11 authors) |
| Top architecture / application | CNN (**22/45**) · Brain MRI (**22/45**) |
| Reported PSNR / SSIM medians | **34.71 dB** (n = 18) · **0.9045** (n = 18); **9/20** paired/reference-eligible |
| LMIC Relevance Level 5 | **23/45 (51.1%)** (21 LMIC coauthorship [1 corroborated LMIC data], 2 portable HIC, 0 LMIC data alone) |
| Translational Readiness (TR) | Mean **1.20/5** (median 1): Low-Field 3/45, Open Science 4/45, Clinical Eval 19/45, Hardware 0/45, Data Diversity 28/45 |
| Inter-rater agreement (48 records, 11 authors) | **Fleiss' kappa**: 0.505 (LMIC), 0.223 (TR); linear/quadratic **weighted multi-rater kappa**: 0.528/0.544 (LMIC), 0.393/0.559 (TR); **ICC**(2,1)/ICC(2,k): 0.553/0.932 (LMIC), 0.570/0.936 (TR) |
| LMIC–TR association (n = 45) | Spearman ρ = −0.258 (permutation p = 0.0874; 95% CI [−0.542, 0.046]) |

## Quick Reproduction

Requires **Python ≥ 3.11**.

```bash
pip install -r requirements-reproducible-review.txt
python scripts/figures/generate_all_figures.py
python scripts/analysis/verify_reproducibility.py
pytest -q
```

On Windows, the complete pipeline (analysis promotion, tables, figures, manifest verification, and tests) also runs via:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/analysis/run_full_reproducibility_pipeline.ps1
```

> **Privacy:** Individual author rating sheets remain private and are excluded from this repository. Public outputs are strictly **aggregate-only** (pinned in `data/public_release_manifest.json`). Full methodology and provenance notes live in [`docs/`](docs/).

## Main Figures

<table>
  <tr>
    <td align="center" width="50%">
      <a href="figures/main/png/fig1_year_distribution.png"><img src="figures/main/png/fig1_year_distribution.png" alt="Figure 1: Publication trends 2020–2025" width="100%"/></a><br/>
      <b>Figure 1.</b> Publication trends (2020–2025) · <a href="figures/main/pdf/fig1_year_distribution.pdf">PDF</a>
    </td>
    <td align="center" width="50%">
      <a href="figures/main/png/fig2_architecture_distribution.png"><img src="figures/main/png/fig2_architecture_distribution.png" alt="Figure 2: AI architecture distribution" width="100%"/></a><br/>
      <b>Figure 2.</b> AI architecture distribution · <a href="figures/main/pdf/fig2_architecture_distribution.pdf">PDF</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="figures/main/png/fig3_performance_comparison.png"><img src="figures/main/png/fig3_performance_comparison.png" alt="Figure 3: PSNR and SSIM performance comparison" width="100%"/></a><br/>
      <b>Figure 3.</b> Reported PSNR and SSIM metrics · <a href="figures/main/pdf/fig3_performance_comparison.pdf">PDF</a>
    </td>
    <td align="center" width="50%">
      <a href="figures/main/png/fig4_lmic_translational_gap.png"><img src="figures/main/png/fig4_lmic_translational_gap.png" alt="Figure 4: LMIC relevance and translational gap" width="100%"/></a><br/>
      <b>Figure 4.</b> LMIC relevance &amp; translational readiness · <a href="figures/main/pdf/fig4_lmic_translational_gap.pdf">PDF</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <a href="figures/main/png/fig5_field_strength_application.png"><img src="figures/main/png/fig5_field_strength_application.png" alt="Figure 5: Field strength by application area" width="100%"/></a><br/>
      <b>Figure 5.</b> Application area by field strength &amp; LMIC score · <a href="figures/main/pdf/fig5_field_strength_application.pdf">PDF</a>
    </td>
    <td align="center" width="50%">
      <a href="figures/main/png/fig6_translational_roadmap.png"><img src="figures/main/png/fig6_translational_roadmap.png" alt="Figure 6: Translational roadmap" width="100%"/></a><br/>
      <b>Figure 6.</b> Translational roadmap for LMIC deployment · <a href="figures/main/pdf/fig6_translational_roadmap.pdf">PDF</a>
    </td>
  </tr>
</table>

## Supplementary Figures

<table>
  <tr>
    <td align="center" width="33%">
      <a href="figures/supplementary/png/figS1_temporal_trends.png"><img src="figures/supplementary/png/figS1_temporal_trends.png" alt="Supplementary Figure 1: Temporal trends" width="100%"/></a><br/>
      <b>Supp. Fig. 1.</b> Temporal trends (2020–2025) · <a href="figures/supplementary/pdf/figS1_temporal_trends.pdf">PDF</a>
    </td>
    <td align="center" width="33%">
      <a href="figures/supplementary/png/figS2_prisma_flow.png"><img src="figures/supplementary/png/figS2_prisma_flow.png" alt="Supplementary Figure 2: Study-selection flow" width="100%"/></a><br/>
      <b>Supp. Fig. 2.</b> Study-selection flow (PRISMA-ScR) · <a href="figures/supplementary/pdf/figS2_prisma_flow.pdf">PDF</a>
    </td>
    <td align="center" width="33%">
      <a href="figures/supplementary/png/figS3_reviewer_score_distributions.png"><img src="figures/supplementary/png/figS3_reviewer_score_distributions.png" alt="Supplementary Figure 3: Aggregate reviewer score distributions" width="100%"/></a><br/>
      <b>Supp. Fig. 3.</b> Aggregate reviewer score distributions (n = 48) · <a href="figures/supplementary/pdf/figS3_reviewer_score_distributions.pdf">PDF</a>
    </td>
  </tr>
</table>

## Repository Structure

- [`data/`](data/): Anonymized 45-study corpus, 48-record scoring order, evidence tables, and SHA-256 manifest.
- [`scripts/`](scripts/): Analysis, statistical, table, and figure generation scripts.
- [`tables/`](tables/): Reconciled descriptive, sensitivity, and reliability summary CSVs.
- [`figures/`](figures/): Publication-ready main (`main/`) and supplementary (`supplementary/`) PNG and PDF figures.
- [`tests/`](tests/): Automated reproducibility, privacy, and figure-layout verification suite.
- [`docs/`](docs/): Detailed statistical methods and Level 5 audit documentation.
