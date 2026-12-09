# BioChemProject
Test repo to hold files for the ongoing project.
# Disease genes in the human brain: a false-positive check

**Question.** Are the genes linked to a disease (Parkinson's disease here) unusually active in particular regions of the human brain, compared with random gene sets? And how often does this kind of test raise a false alarm?

**Status.** Work in progress by a second-year BSMS student (IISER Tirupati). Results are preliminary: one disease, one atlas, one random seed.

## What the analysis does

1. **Brain data.** Allen Human Brain Atlas microarray data (6 donors), processed with [abagen](https://github.com/rmarkello/abagen) onto the Desikan-Killiany atlas (83 regions, 15,633 genes after probe filtering, left-right mirroring on).
2. **Disease genes.** The top 100 genes for Parkinson's disease (MONDO_0005180) from the Open Targets Platform, ranked by overall association score. 87 of the 100 are present in the brain table.
3. **Test.** Each gene is z-scored across regions. For each region, the mean z-score of the disease genes is compared with 10,000 random gene sets of the same size (one-sided, +1-corrected p-values), then Benjamini-Hochberg FDR across the 83 regions.
4. **False-positive check.** The full pipeline, including the FDR step, is run on fake "diseases" (lists of 100 genes). We record how often at least one region comes out significant (q < 0.05). A fair test should give about 5%.
5. **Fairer baselines.** The same check is repeated with random gene sets matched to the list: drawn from a brain-expressed pool, matched by expression level (10 bands), or matched by co-expression module (k-means, k = 30).

## Main results so far

False-positive rate with the standard random-gene baseline (1,000 fake lists per pool):

| Fake disease pool | Lists with at least one significant region |
|---|---|
| A. Random genes (control) | 3.0% |
| B. Brain-expressed genes (top half by expression level) | 22.1% |
| C. Co-expressed module genes | 100% (33.2 of 83 regions significant on average) |

Regions significant (q < 0.05) for the real Parkinson's list, by baseline:

| Baseline | Regions significant |
|---|---|
| All genes (standard) | 34 |
| Brain-expressed pool | 10 |
| Level-matched | 18 |
| Module-matched | 0 |

With matched baselines the false-positive rate for brain-expressed fake lists returns to about 5%. Level matching does not fix co-expressed fake lists (still 100%); module matching brings both kinds to about 5%, partly by construction.

**Interpretation.** The standard random-gene baseline is too lenient for brain-relevant gene lists, and the Parkinson's result against it looks like generic co-expression structure. No region survives the module-matched baseline, which may be too strict if a disease's genes genuinely concentrate in a few modules.

The deep-brain regions (caudate, putamen, thalamus and others) scored below the average region for the Parkinson's list. The test is one-sided, so this means "not enriched", not "depleted". Possible reasons, not confirmed: the substantia nigra is not a separate region in this atlas, and some striatum-related genes (for example ADORA2A, DRD3, DRD5) were removed by abagen's filter.

## Files

| Path | What it is |
|---|---|
| `notebook/brain_project_colab.ipynb` | The full analysis as a Google Colab notebook, with outputs |
| `data/OT-MONDO_0005180-associated-targets-....tsv` | Open Targets Parkinson's gene table used as input |
| `results/results.csv` | Parkinson's result by region (standard baseline) |
| `results/calibration_results.csv` | False-positive rates for the three fake-disease pools |
| `results/calibration_per_list.csv` | Result for every fake list |
| `results/calibration_settings.json` | Settings and seed |
| `results/matched_null_results.csv`, `matched_null_summary.csv` | Parkinson's result under each matched baseline |
| `results/calibration_matched_results.csv` | False-positive rates for the matched baselines |
| `figures/` | Result figures |

The 24 MB regions-by-genes table is not stored here. The notebook rebuilds it (about 30 minutes).

## How to reproduce

1. Open the notebook in Google Colab (File, Upload notebook).
2. Set `USE_FAKE = False` in Section 0 and run the cells in order. Run the compatibility patch cell after installing (abagen 0.1.3 needs small fixes for current pandas and NumPy).
3. Upload the Open Targets TSV when asked in Section 3.
4. Sections 6 and 7 contain the false-positive checks. Section 7 can take 10 to 25 minutes.

Settings are at the top of each section; all random seeds are fixed. Colab sessions reset when idle, so download output files as they are created.

## Limitations

- One disease, one atlas (83 regions), and a single seed per analysis.
- "Brain-expressed" is defined as the top half of genes by average expression level, because every gene in the table has already passed abagen's intensity filter. Other definitions could change the numbers.
- Modules come from k-means on the same expression data; other k or clustering methods were not tried.
- Fake lists have 100 genes, whereas the real list has 87.
- The Allen donors are mostly left-hemisphere; right-hemisphere regions rely on mirroring.
- Open Targets' overall score includes some expression-based evidence, so mild circularity is possible.

## Data and software

- Allen Human Brain Atlas (Allen Institute for Brain Science).
- abagen toolbox (Markello et al.).
- Open Targets Platform.
- Related work on false positives in gene-category enrichment of brain expression data: Fulcher et al., 2021, Nature Communications.

## Author

Amogha Kalidasu, IISER Tirupati.
