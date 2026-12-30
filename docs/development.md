# Offline installation and build verification

[Installation](../README.md#install) · [Release notes](../release-notes.md) · [Licence](../README.md#licence)

## Release numbering

Reserve `0.5.0` for the first external GRITIC Suite release. For each internal change, increment the `0.4.x` patch version by `0.0.1` (for example, `0.4.25` to `0.4.26`).

## How a source build works

The [build backend](../patch_backend.py) creates a source distribution containing the installer, its metadata and a binary patch. Building that archive does not require access to Broad’s repository.

Building the **wheel** requires Git and the upstream commit pinned in [`reconstruct.py`](../reconstruct.py). This step can run while pip or uv resolves dependencies. The installer checks the patch and upstream archive against their recorded SHA-256 digests, applies the patch with `pyxdelta` and verifies the reconstructed archive. Hatchling builds the wheel from the reconstructed source. The wheel carries the application’s own README, licence and project metadata.

## Install without fetching upstream

Use a local Git clone, ordinary or bare, containing commit `e47fb0765d20892f4d19191cca0c407c21abd50b`. A directory of extracted files lacks the Git objects needed to recreate the archive. From the installer checkout, replace the example path with an absolute path to the clone.

```sh
export MODERN_PHYLOGICNDT_UPSTREAM=/absolute/path/to/PhylogicNDT
git -C "$MODERN_PHYLOGICNDT_UPSTREAM" cat-file -e 'e47fb0765d20892f4d19191cca0c407c21abd50b^{commit}'
python -m pip install .
```

The variable controls only where the upstream source comes from. For a fully offline installation, make the [build and runtime dependencies](../pyproject.toml) and `pyxdelta>=0.3.0,<0.4` available locally, for example through a local wheel directory and pip’s `--no-index --find-links` options. Installing an already built wheel skips Git and the patch step.

| Symptom | Check |
| --- | --- |
| Git cannot find the pinned commit | Verify the absolute path and the `cat-file` command above. A shallow clone may lack the commit. |
| SHA-256 mismatch | Check that the backend, reconstruction script and patch are all from the same installer revision. Obtain a clean copy if needed. Keep the verification enabled. |
| Build dependency unavailable | Check the Python version and availability of Hatchling and `pyxdelta` in the build environment. |
| Command unavailable after installation | Activate the environment used for installation and run `python -m modern_phylogicndt Cluster --help`. |

## Verify a source archive

Use the installer checkout with a Python 3.13 or newer environment active and a pip version supporting `--group`. The `packaging-tests` group supplies the tools for building and testing the installer. The following commands build one candidate in a fresh temporary directory and test that exact file.

```sh
python -m pip install --group packaging-tests
candidate_dir=$(mktemp -d)
python -m build --no-isolation --sdist --outdir "$candidate_dir"
python -m pytest -q tests --patch-sdist "$candidate_dir"/*.tar.gz
```

The tests compare a rebuild with the candidate byte for byte, check source metadata and build the application wheel. They compare its package files, licence and metadata with an independent reconstruction. The wheel test needs access to the pinned commit, so set the local clone variable above for offline tests. Record the installer commit and archive digest when checking the same candidate across machines.
