# AutoDock Vina

AutoDock Vina predicts how ligands bind to proteins and estimates their binding affinities.

AutoDock Vina is developed by the [AutoDock Vina project](https://github.com/ccsb-scripps/AutoDock-Vina). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `autodock-vina` · `1.2.7-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/autodock-vina/1.2.7-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/autodock-vina) and [GHCR](https://github.com/taffish/autodock-vina/pkgs/container/autodock-vina).

**[Installation](#installation) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

**AutoDock Vina 1.2.7** defaults to `vina`. Select another executable by name after the launcher.

- **Files** — `vina_split` splits a multi-model output.
- **Meeko scripts** — `mk_prepare_ligand.py`, `mk_prepare_receptor.py` and `mk_export.py` are separate programs.
- **Scripting** — `python` runs **Python 3.10.20** with the `vina` module.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install autodock-vina 1.2.7-r1
```

## Quick Start

The example assumes local `receptor.pdbqt` and `ligand.pdbqt` files and the search box shown below. Use a fresh `poses.pdbqt` path.

```sh
taf-autodock-vina-v1.2.7-r1 -- --receptor receptor.pdbqt --ligand ligand.pdbqt  --center_x 0 --center_y 0 --center_z 0  --size_x 20 --size_y 20 --size_z 20  --out poses.pdbqt
```

Check `poses.pdbqt` in the working directory for the reported poses.

## Usage

Show TAFFISH app help:

```sh
taf-autodock-vina --help
```

Run upstream AutoDock Vina:

```sh
taf-autodock-vina -- --help
taf-autodock-vina -- --receptor receptor.pdbqt --ligand ligand.pdbqt \
  --center_x 0 --center_y 0 --center_z 0 \
  --size_x 20 --size_y 20 --size_z 20 \
  --out poses.pdbqt
```

Run with a Vina configuration file:

```sh
taf-autodock-vina -- --config vina.conf --out out.pdbqt --log vina.log
```

The `--` separator passes following arguments to upstream `vina` instead of the
TAFFISH wrapper itself. This is useful for upstream options such as `--help`.

Because this is a command-mode TAFFISH tool, explicit commands can also be run
in the same container image:

```sh
taf-autodock-vina vina --help
taf-autodock-vina vina --config vina.conf --out out.pdbqt --log vina.log
taf-autodock-vina vina_split --input out.pdbqt
taf-autodock-vina mk_prepare_ligand.py -h
taf-autodock-vina mk_prepare_receptor.py -h
taf-autodock-vina mk_export.py -h
```

### TAFFISH help

```sh
taf-autodock-vina-v1.2.7-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/autodock-vina/1.2.7-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

Receptor and ligand files are usually in PDBQT format. The examples also save poses as PDBQT. Keep all paths in the working directory or on a mounted volume.

## Technical Details

Release: [v1.2.7-r1](https://github.com/taffish/autodock-vina/tree/v1.2.7-r1) · [Package manifest](https://github.com/taffish/autodock-vina/blob/9e538ee4f34957d08241604824687e4b74e2d4c6/taffish.toml) · Image: `ghcr.io/taffish/autodock-vina:1.2.7-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for [AutoDock Vina](https://github.com/ccsb-scripps/AutoDock-Vina),
a molecular docking engine for predicting protein-ligand binding modes and
affinities.

This repository packages AutoDock Vina as a TAFFISH tool app. It exposes
upstream `vina` through a versioned TAFFISH command while keeping `vina_split`
and common Python preparation utilities inside the same portable container
image.

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install autodock-vina
```

Install the exact release:

```sh
taf install autodock-vina 1.2.7-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>Package</summary>

```text
name: autodock-vina
command: taf-autodock-vina
version: 1.2.7-r1
kind: tool
image: ghcr.io/taffish/autodock-vina:1.2.7-r1
```

</details>

<details>
<summary>Container</summary>

The container image is built from `docker/Dockerfile` and downloads the official
upstream AutoDock Vina release binaries for each target architecture:

```text
vina
vina_split
```

It also installs the Python-based docking preparation environment recommended by
the upstream documentation:

```text
vina
numpy
scipy
rdkit
meeko
gemmi
prody
```

The Meeko command-line tools are expected to be available in the container:

```text
mk_prepare_ligand.py
mk_prepare_receptor.py
mk_export.py
```

The Docker build performs a small runtime check:

```text
vina --help
vina_split --help
mk_prepare_ligand.py -h
mk_prepare_receptor.py -h
mk_export.py -h
python -c "import vina, rdkit, meeko, gemmi, prody"
```

</details>

<details>
<summary>Maintainer Notes</summary>

Useful checks before publishing:

```sh
taf check
taf compile -- --help
taf compile vina --help
taf publish --release --dry-run
docker build --check -f docker/Dockerfile .
```

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

### Upstream

- Project: AutoDock Vina
- Source: <https://github.com/ccsb-scripps/AutoDock-Vina>
- Documentation: <https://autodock-vina.readthedocs.io>
- Release page: <https://github.com/ccsb-scripps/AutoDock-Vina/releases>

### Packaging and third-party terms

The repository wrapper files are licensed under Apache-2.0. AutoDock Vina and
the Python packages installed in the container are distributed under their own
upstream licenses.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
