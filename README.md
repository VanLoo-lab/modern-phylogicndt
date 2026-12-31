# modern-phylogicndt

Modern PhylogicNDT is a Python 3 fork of [Broad’s PhylogicNDT](https://github.com/broadinstitute/PhylogicNDT) for standalone clustering of mutations by cancer cell fraction. Review the [licence and citation](#licence) before installing.

[Install](#install) · [Try a run](#try-a-standalone-clustering-run) · [Use your own samples](#use-your-own-samples) · [Build offline](docs/development.md#install-without-fetching-upstream)

## Install

For standalone use, activate an environment with Python 3.13 or newer. Building from source requires Git. From this repository checkout, run

```sh
python -m pip install .
```

Alternatively, install directly from GitHub.

```sh
python -m pip install 'git+https://github.com/VanLoo-lab/modern-phylogicndt.git'
```

With uv, replace `python -m pip install` with `uv pip install`. A source build fetches the pinned Broad revision and applies the bundled patch. See the [build guide](docs/development.md) for offline installation, verification failures and packaging tests.

## Check the installation

Run the commands in a writable working directory. Standalone analyses write results and `phylogicndt.log` there.

```sh
modern-phylogicndt --version
modern-phylogicndt --help
modern-phylogicndt Cluster --help
```

The Python import is `modern_phylogicndt`. The command `python -m modern_phylogicndt Cluster --help` also works if the console script is outside your shell’s search path. See the [release notes](release-notes.md) for changes to input validation and clustering.

## Try a standalone clustering run

This small synthetic example checks that clustering works. Use a new, writable directory. Save these two tab-separated files next to each other.

**`input.tsv`** contains one row per SNV, with one-based positions, reference and alternate read counts, and local minor and major copy numbers for `calc_ccf`.

```text
Chromosome	Start_position	Reference_Allele	Tumor_Seq_Allele2	t_ref_count	t_alt_count	local_cn_a1	local_cn_a2
1	101	A	G	30	20	1	1
1	202	C	T	31	19	1	1
1	303	G	A	29	21	1	1
1	404	C	A	40	10	1	1
1	505	T	G	41	9	1	1
1	606	A	C	39	11	1	1
```

**`input.sif`** identifies the specimen. Leave `seg_fn` empty here because the mutation rows include copy numbers. The two consecutive tabs before `0.8` preserve that field. Purity is a fraction.

```text
sample_id	maf_fn	seg_fn	purity	timepoint
TUMOUR	input.tsv		0.8	0
```

Run the caller from the directory containing both files.

```sh
modern-phylogicndt Cluster -i CASE -sif input.sif \
    --maf_input_type calc_ccf --seed 1 --n_iter 100
```

Open `CASE.phylogic_report.html` in a browser. In `CASE.cluster_ccfs.txt`, inspect `postDP_ccf_mean` and the lower and upper interval bounds for each cluster. Use `Cluster_Assignment` in `CASE.mut_ccfs.txt` to find the mutations assigned to it. Six mutations and a short run are useful for checking file handling only.

The interactive report works offline as a single HTML file. It includes sample and mutation data, so treat it as patient data when sharing it. Pass `--no_html` to `Cluster` (including `Cluster -rb`), `BuildTree` or `CellPopulation` to skip the report and its pie plots. The analysis tables are still written. Existing reports are left untouched.

## Use your own samples

Use one `.sif` per patient. Add a row per specimen with a unique `sample_id`, a path to its mutation table, the optional segment path, purity and timepoint. Resolve relative paths from the directory where you run the command. Choose the input mode according to the mutation tables.

- **Read counts and allele copy numbers** use `--maf_input_type calc_ccf` as above. Supply `local_cn_a1` and `local_cn_a2` on every mutation row.
- **Precomputed CCF histograms** use the default input mode. Omit `--maf_input_type calc_ccf`. Include 101 bins from `ccf_0.00` to `ccf_1.00` in steps of 0.01. Each row needs finite, nonnegative probabilities that sum to one within rounding tolerance. Read counts are optional here.

Clustering requires at least two distinct eligible mutations after filtering and matching specimens. Identical rows count once. If duplicates disagree, check the input lines in the error. By default, a depth below 8 in any sample defers that mutation to post-clustering assignment.

Add `-rb` to run tree inference after clustering. Inspect `CASE_build_tree_posteriors.tsv` for the sampled trees and `CASE_cell_population_abundances.tsv` for population estimates. Use `modern-phylogicndt BuildTree --help` to work with existing clustering results.

## Licence

The patch source distribution is available under the [MIT licence](LICENSE).

Broad’s licence covers the original PhylogicNDT source. As an end user, you may modify that source only for your own non-commercial research. Redistribution of PhylogicNDT or a modified copy requires prior written permission from Broad. Publications using its results must include appropriate attribution. [PhylogicNDT licence and citation](https://github.com/broadinstitute/PhylogicNDT/blob/e47fb0765d20892f4d19191cca0c407c21abd50b/LICENSE)
