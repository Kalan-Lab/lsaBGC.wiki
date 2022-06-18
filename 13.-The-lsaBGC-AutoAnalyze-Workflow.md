# About the `lsaBGC-AutoAnalyze.py` Workflow

`lsaBGC-AutoAnalyze.py` is a workflow which automatically runs `lsaBGC-See.py`, `lsaBGC-PopGene.py`, `lsaBGC-Divergence.py`, and optionally `lsaBGC-DiscoVary.py` for all GCFs of interest, producing a few consolidated result files and visualizations at the end as well.

### Required Inputs:

* `-l` / `--input_listing` : Path to tab delimited file listing: (1) sample name (2) path to Prokka Genbank and (3) path to Prokka predicted proteome. This file is produced by lsaBGC-Process.py. E.g. the `Sample_Annotation_Files.txt` file produced by `lsaBGC-AutoExpansion.py`.
* `-g` / `--gcf_listing_dir` : Directory with GCF listing files. E.g. the `Updated_GCF_Listings/` directory produced by `lsaBGC-AutoExpansion.py`.
* `-m` / `--orthofinder_matrix` : OrthoFinder homolog group by sample matrix. E.g. the `Orthogroups.expanded.tsv` file produced by `lsaBGC-AutoExpansion.py`.
* `-o` / `--output_directory` : The path to the output/workspace directory.

### Order of Operations:

For each GCF, run:
> 1. `lsaBGC-See.py` 
> 2. `lsaBGC-PopGene.py`
> 3. `lsaBGC-Divergence.py`
> 4. `lsaBGC-DiscoVary` (Optional)

At the end, the wrapper will additionally generate consolidated reports (for all GCFs) of `lsaBGC-PopGene.py` and `lsaBGC-Divergence.py` results and create overview visualizations.

### Consolidated reports and visualizations:

* `GCF_Homolog_Group_Information.txt` : A consolidation of the individual `Homolog_Group_Information.txt` reports for all GCFs.
* `GCF_Divergences.txt` : A consolidation of the individual `Relative_Divergence_Report.txt` reports for all GCFs.
* `Consensus_Sequence_Similarity_of_Homolog_Groups.pdf` : A phylogenetic heatmap visual showing which samples have which GCFs and homolog groups. The shading of the heatmap cells corresponds to the similarity of the homolog group sequence(s) of a particular sample to the consensus sequence of the homolog group across all sample sequences. Columns/homolog groups which are shaded darker are more conserved across the lineage/taxa whereas columns with variable shading across the phylogeny indicate the homolog group sequence is divergent for different clades.
![](https://github.com/Kalan-Lab/lsaBGC/blob/main/docs/images/Consensus_Sequence_Similarity_of_Homolog_Groups.png)

* `GCF_Conservation_and_PopStats_Views.pdf` : A two-page PDF which gives quick overviews of the GCF gene structure using lsaBGC's unique algorithm for determining consensus order/direction of homolog groups. The coloring of the genes corresponds to the Tajima's D statistic (page 1) or median Beta-RD statistic (page 2).
![](https://github.com/Kalan-Lab/lsaBGC/blob/main/docs/images/GCF_Conservation_and_PopStats_Views.png)

* `GCF_Divergence.pdf` : A boxplot depiction of the raw Beta-RD statistics for each GCF.
![](https://github.com/Kalan-Lab/lsaBGC/blob/main/docs/images/GCF_Divergence.png)

## Usage:

```
usage: lsaBGC-AutoAnalyze.py [-h] -o OUTPUT_DIRECTORY [-l INPUT_LISTING] -g GCF_LISTING_DIR -m ORTHOFINDER_MATRIX [-k SAMPLE_SET] [-s SPECIES_PHYLOGENY] [-w GENOME_WIDE_DISTANCES] [-r]
                             [-p POPULATIONS] [-i DISCOVARY_INPUT_LISTING] [-n DISCOVARY_ANALYSIS_NAME] [-c CORES]

        Program: lsaBGC-AutoAnalyze.py
        Author: Rauf Salamzade
        Affiliation: Kalan Lab, UW Madison, Department of Medical Microbiology and Immunology

        Wrapper program to automate running lsaBGC analytical programs for each GCF.

        Iteratively runs lsaBGC-See.py, lsaBGC-PopGene.py, lsaBGC-Divergence.py, and optionally lsaBGC-DiscoVary.py for
        each GCF in a GCF listings directory, produced by lsaBGC-Ready, lsaBGC-Cluster, or lsaBGC-AutoExpansion.py.


optional arguments:
  -h, --help            show this help message and exit
  -o OUTPUT_DIRECTORY, --output_directory OUTPUT_DIRECTORY
                        Parent output/workspace directory.
  -l INPUT_LISTING, --input_listing INPUT_LISTING
                        Path to tab delimited file listing: (1) sample name (2) path to Prokka Genbank and (3) path to Prokka predicted proteome. This file is produced by lsaBGC-Process.py.
  -g GCF_LISTING_DIR, --gcf_listing_dir GCF_LISTING_DIR
                        Directory with GCF listing files.
  -m ORTHOFINDER_MATRIX, --orthofinder_matrix ORTHOFINDER_MATRIX
                        OrthoFinder homolog group by sample matrix.
  -k SAMPLE_SET, --sample_set SAMPLE_SET
                        Sample set to keep in analysis. Should be file with one sample id per line.
  -s SPECIES_PHYLOGENY, --species_phylogeny SPECIES_PHYLOGENY
                        Path to species phylogeny. If not provided a FastANI based neighborjoining tree will be constructed and used.
  -w GENOME_WIDE_DISTANCES, --genome_wide_distances GENOME_WIDE_DISTANCES
                        Path to file listing genome-wide distances between genomes/samples. This is the Genome-Wide_Estimates.txt file produced by the computeGenomeWideEstimates.py script
  -r, --aai             AAI was used to compute genome wise distances instead of ANI. E.g. if CompareM was used.
  -p POPULATIONS, --populations POPULATIONS
                        Path to user defined populations/groupings file. Tab delimited with 2 columns: (1) sample name and (2) group identifier.
  -i DISCOVARY_INPUT_LISTING, --discovary_input_listing DISCOVARY_INPUT_LISTING
                        Sequencing readsets for DiscoVary analysis. Tab delimited file listing: (1) sample name, (2) forward readset, (3) reverse readset for metagenomic/isolate sequencing data.
  -n DISCOVARY_ANALYSIS_NAME, --discovary_analysis_name DISCOVARY_ANALYSIS_NAME
                        Identifier/name for DiscoVary. Not providing this parameter will avoid running lsaBGC-DiscoVary step.
  -c CORES, --cores CORES
                        Total number of cores to use.
```