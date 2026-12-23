# Major revision — 23 December 2026

This directory documents the additional analysis for:

**Chromosomal Background Association with Ceftazidime MIC in *Escherichia coli* with *blaTEM-1***

The original repository contents remain unchanged, apart from a link to this directory in the root README and a new .gitignore. All original matrix and cohort files used in the revision match the retained original inputs byte for byte. The numerical results below were generated during the revision; no new model or hypothesis test was introduced for this repository update.

## Directory structure

- 01_Notebooks/ — seven revision notebooks, with source paths adapted for an unpacked repository and saved notebook execution outputs cleared.
- 02_Results/ — the original saved numerical results and simulation statistics from Revision Notebooks 02–07; the BioProject membership table excludes an unused project-centre field.
- data/PDG000000004.6171.amr.metadata.tsv — a compact, three-column extract of the original NCBI Pathogen Detection metadata snapshot, matching the 176 TEM-1-only cohort records by BioSample and assembly accession. Only BioSample, assembly and BioProject accessions are retained. The full metadata snapshot is not redistributed.
- supplementary/ — the exact additional publication tables (Online Resources 10–13).

## Run the revision notebooks

1. Clone or download and extract the **complete repository**. Keep its original data/ and results/ directories alongside the revision/ directory.
2. Install the Python packages in the root requirements.txt (NumPy, pandas and SciPy are sufficient for the statistical revision). Use a Python 3 Jupyter environment.
3. Open the notebooks under revision/01_Notebooks/ and run them in order. They automatically discover the repository by searching the working directory and its parents. If running elsewhere, set SOURCE to the location of the extracted repository.
4. Notebook 06 automatically reads the supplied accession mapping in revision/data/. Only the three accession columns are used, with exact BioSample–assembly matching and a check of the 147-isolate BioProject subset.
5. Generated CSV files are saved to revision/02_Results/. Input matrices and original results are read-only. Running all simulations takes time; results from the completed analysis are already included.

| Notebook | Purpose |
| --- | --- |
| NB01 | Diagnostic of original matrix scaling |
| NB02 | Group-specific normalisation preserving fitted covariance |
| NB03 | Omnibus restricted likelihood-ratio test; 9,999 parametric bootstrap replicates (seed 20261223) |
| NB04 | Two focused pairwise tests; 9,999 replicates per test (seeds 20261224 and 20261225); Holm adjustment |
| NB05 | Approximate marginal 95% profile-likelihood intervals |
| NB06 | Restriction to the largest BioProject (PRJNA1297298); 9,999 permutations (seed 20261223) |
| NB07 | MIC-blind SNP-distance de-replication (threshold five shared SNPs; selection seed 20261223); permutation tests and omnibus bootstrap |

## Additional supplementary tables

- ESM_10: acquired β-lactamase candidate panel and original screening summary, extracted from the original presence matrix and saved Notebook 05 output.
- ESM_11: original and effective matrix scales, variance components, variance fractions and approximate marginal confidence intervals.
- ESM_12: omnibus restricted likelihood-ratio test and two focused pairwise comparisons, simulation uncertainty and Holm-adjusted pairwise p-values.
- ESM_13: BioProject-restricted and clonal de-replication sensitivity analyses, including the omnibus comparison for the de-replicated groups.

The central comparison concerns normalised chromosomal-similarity variance fractions, not differences in absolute chromosomal variance or causal effects of chromosomal mutations. The study remains exploratory.

For the original analysis and separately archived large data files, see the root [reproducibility guide](../REPRODUCIBILITY.md). No raw genome assemblies, personal collector information, or licensed operon-annotation files are added by this update.
