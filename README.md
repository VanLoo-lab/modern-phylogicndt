# gritic-phylogicndt

This installer provides the GRITIC fork of [Broad’s PhylogicNDT](https://github.com/broadinstitute/PhylogicNDT). It can cluster mutations by cancer cell fraction and supply subclone estimates to [gritic-pipeline](https://github.com/VanLoo-lab/gritic-pipeline). Review the [licence and citation](#licence) before installing.

## Using gritic-pipeline

PyClone-VI is the pipeline’s default subclone caller. To use PhylogicNDT, install the [`phylogicndt` extra](https://github.com/VanLoo-lab/gritic-pipeline#install) in the environment used by the pipeline. That extra includes this package.

Enable `[variants.infer-subclones.phylogicndt]` in `analysis.toml`. To use its estimates for gain timing, also select `subclones-phylogicndt` in the input map for `[workflow.infer-cna-timing]`. The [caller selection guide](https://github.com/VanLoo-lab/gritic-pipeline/blob/main/docs/advanced-operations.md#choose-which-callers-feed-timing) shows how to run both callers or change just one branch.

## Install

For standalone use, activate an environment with Python 3.13 or newer. Building from source requires Git. From this repository checkout, run

```sh
python -m pip install .
```

Alternatively, install directly from GitHub.

```sh
python -m pip install 'git+https://github.com/VanLoo-lab/gritic-phylogicndt.git'
```

With uv, replace `python -m pip install` with `uv pip install`. A source build fetches the pinned Broad revision and applies the bundled patch. See the [build guide](docs/development.md) for offline installation, verification failures and packaging tests.

## Check the installation

Run the commands in a writable working directory. Standalone analyses write results and `phylogicndt.log` there.

```sh
gritic-phylogicndt --help
gritic-phylogicndt Cluster --help
```

The Python import is `gritic_phylogicndt`. The command `python -m gritic_phylogicndt Cluster --help` also works if the console script is outside your shell’s search path. See the [release notes](release-notes.md) for changes to input validation and clustering.

## Try a standalone clustering run

This small synthetic example checks that clustering works. Use a new, writable directory. Save these two tab-separated files next to each other.

**`input.tsv`** contains one row per SNV, with one-based positions, reference and alternate read counts, and local minor and major copy numbers. These are the columns the pipeline supplies to `calc_ccf`.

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
gritic-phylogicndt Cluster -i CASE -sif input.sif \
    --maf_input_type calc_ccf --seed 1 --n_iter 100
```

Open `CASE.cluster_ccfs.txt` for cluster-level cancer cell fractions and `CASE.mut_ccfs.txt` for mutation assignments. Six mutations and a short run are useful for checking file handling only. For an actual pipeline analysis, use the [pipeline’s caller settings](https://github.com/VanLoo-lab/gritic-pipeline/blob/main/docs/advanced-operations.md#phylogicndt). The pipeline sets its own cluster-count prior, filters inputs and prepares the GRITIC subclone table.

## Licence

The patch source distribution is available under the [MIT licence](LICENSE).

Broad’s licence covers the original PhylogicNDT source. As an end user, you may modify that source only for your own non-commercial research. Redistribution of PhylogicNDT or a modified copy requires prior written permission from Broad. Publications using its results must include appropriate attribution. [PhylogicNDT licence and citation](https://github.com/broadinstitute/PhylogicNDT/blob/e47fb0765d20892f4d19191cca0c407c21abd50b/LICENSE)
