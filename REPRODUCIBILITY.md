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
  
