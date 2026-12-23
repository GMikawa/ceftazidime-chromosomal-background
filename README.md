# Ceftazidime chromosomal background

Code and supporting materials for the study:

**Chromosomal Background Association with Ceftazidime MIC in *Escherichia coli* with blaTEM-1**

## External annotation dependency

Notebook 09 uses operon annotations derived from EcoCyc v27.0 / RegulonDB 12.0.

The derived operon annotation files are not redistributed in this repository. Users should obtain the corresponding EcoCyc/RegulonDB data from the original source and reconstruct the required operon-gene mapping before running Notebook 09.

## Reproducibility data

Large derived data files required for full reproducibility are archived separately on Zenodo.

Reserved DOI: **10.5281/zenodo.22072004**

The Zenodo archive contains:

- SNP-state checkpoint matrices used by Notebook 10;
- `15B_full_gene_genomic_antibiotic_kernels_outputs.zip`;
- `16B_optimised_full_gene_model3_interaction_outputs.zip`;
- `24_targeted_amr_sequence_kernel_candidates_outputs.zip`; and
- `25_model_c_pathogen_kernel_candidate_components.zip`.

Raw NCBI genome assemblies are not redistributed.

## Reproducibility

Detailed instructions for reconstructing the analysis environment, placing the GitHub and Zenodo data files, and running the notebooks are provided in [REPRODUCIBILITY.md](REPRODUCIBILITY.md).

## Major revision (23 December 2026)

The additional statistical analyses for the revised manuscript are documented in
[the revision reproducibility guide](revision/README.md). The original analysis notebooks,
processed inputs and results remain unchanged. The revision directory contains
the seven additional notebooks, saved numerical results, supplementary tables
and the minimal public BioProject accession mapping required for the sensitivity
analysis.
