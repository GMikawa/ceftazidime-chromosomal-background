# Reproducibility guide

The analysis notebooks were developed in Google Colab and use the following project root:

`/content/drive/MyDrive/Genome_MIC_AMR_Emergence/`

## Software environment

Install the Python dependencies listed in `requirements.txt`.

Some notebooks also install or download external command-line tools when required:

- Notebook 03: MAFFT and NCBI Datasets CLI
- Notebook 04: NCBI Datasets CLI and Parsnp 2.1.5

## Large reproducibility data

Large derived inputs are archived on Zenodo:

**DOI: 10.5281/zenodo.22072004**

After downloading and extracting the Zenodo archive, place the following four ZIP files in:

`Genome_MIC_AMR_Emergence/01_Raw_Data/`

- `16B_optimised_full_gene_model3_interaction_outputs.zip`
- `25_model_c_pathogen_kernel_candidate_components.zip`
- `15B_full_gene_genomic_antibiotic_kernels_outputs.zip`
- `24_targeted_amr_sequence_kernel_candidates_outputs.zip`

## Notebook 10 SNP-state checkpoints

The Zenodo archive also contains 34 SNP-state checkpoint files:

`04_snp_states_0001.npz` through `04_snp_states_0034.npz`

Place all 34 files in:

`Genome_MIC_AMR_Emergence/04_Population_Structure/Notebook04/checkpoints/snp_states/`

These files are required by Notebook 10 to reconstruct the multiallelic genome-wide relatedness sensitivity analysis.

## Notebook 09 EcoCyc/RegulonDB dependency

Notebook 09 requires two externally prepared operon-annotation files derived from EcoCyc v27.0 / RegulonDB 12.0:

- `EcoCyc_v27.0_operon_gene_map.tsv`
- `EcoCyc_v27.0_operon_metadata.json`

Place both files in:

`Genome_MIC_AMR_Emergence/01_Raw_Data/RegulonDB/`

These derived annotation files are not redistributed with this repository or the Zenodo archive. They should be reconstructed from the corresponding EcoCyc/RegulonDB source data.

Notebook 09 validates that the metadata identifies EcoCyc v27.0 and downloads the full EcoCyc v27.0 MG1655 gene annotation when the local gene XML file is absent.

## Processed GitHub data

The `data/` directory contains selected processed outputs that can be used to reproduce the downstream analyses without repeating all earlier computational stages.

Place the files as follows under `Genome_MIC_AMR_Emergence/`.

### Notebook 01 output

`02_Data_Preparation/Notebook01/`

- `01_model_c_observed_mic_cohort.csv`

### Notebook 02 outputs

`02_Data_Preparation/Notebook02/`

- `02_ceftazidime_analysis_cohort.csv`
- `02_ceftazidime_candidate_acquired_beta_lactamase_presence.csv.gz`
- `02_ceftazidime_chromosomal_sequences.csv.gz`

### Notebook 03 outputs

`02_Data_Preparation/Notebook03/`

- `03_ceftazidime_pathogen_index.csv`
- `03_chromosomal_coding_and_upstream_variable_position_index.csv`
- `03_chromosomal_coding_and_upstream_variable_state_matrix.npz`
- `03_nucleotide_state_dictionary.json`

### Notebook 04 outputs

`04_Population_Structure/Notebook04/`

- `04_candidate_core_snp_positions.csv.gz`
- `04_core_snp_genotype_matrix.npz`
- `04_core_snp_metadata.csv.gz`
- `04_genome_partition_manifest.csv`
- `04_genome_wide_relatedness_matrix.npz`
- `04_population_structure_qc_summary.csv`

For complete reconstruction from the earliest stage, run Notebooks 01–04 sequentially using the Zenodo inputs instead.

## Notebook 06 result files

The selected Notebook 06 outputs provided in the GitHub `results/` directory should be placed under:

`Genome_MIC_AMR_Emergence/05_Association_Analysis/Notebook06/`

using these three subfolders:

### `blaTEM-1/`

- `06_blaTEM-1_only_pathogen_cohort.csv`
- `06_blaTEM-1_only_REML_variance_components.csv`
- `06_blaTEM-1_only_relatedness_permutation_summary.csv`

### `blaCTX-M-15/`

- `06_blaCTX-M-15_only_pathogen_cohort.csv`
- `06_blaCTX-M-15_only_REML_variance_components.csv`
- `06_blaCTX-M-15_only_relatedness_permutation_summary.csv`

### `blaCMY-2/`

- `06_blaCMY-2_only_pathogen_cohort.csv`
- `06_blaCMY-2_only_REML_variance_components.csv`
- `06_blaCMY-2_only_relatedness_permutation_summary.csv`

These files are sufficient for Notebook 11 to regenerate manuscript Figure 2 without rerunning Notebook 06.

## Notebook execution order

For complete reconstruction, run the notebooks in numerical order:

1. Notebook 01 — audit and construct the MIC cohort
2. Notebook 02 — construct the ceftazidime genomic cohort
3. Notebook 03 — reconstruct chromosomal coding and upstream positions
4. Notebook 04 — construct genome-wide relatedness
5. Notebook 05 — targeted chromosomal association analysis
6. Notebook 06 — acquired β-lactamase-specific chromosomal-background analysis
7. Notebook 07 — blaTEM-1-only genome-wide individual SNP analysis
8. Notebook 08 — blaTEM-1-only genome-wide gene-region analysis
9. Notebook 09 — blaTEM-1-only within-operon joint SNP analysis
10. Notebook 10 — multiallelic genome-wide relatedness sensitivity analysis
11. Notebook 11 — manuscript figure generation
  
