# taf-autodock-vina

TAFFISH wrapper for [AutoDock Vina](https://github.com/ccsb-scripps/AutoDock-Vina),
a molecular docking engine for predicting protein-ligand binding modes and
affinities.

This repository packages AutoDock Vina as a TAFFISH tool app. It exposes
upstream `vina` through a versioned TAFFISH command while keeping `vina_split`
and common Python preparation utilities inside the same portable container
image.

## Installation

Install from the public TAFFISH Hub index:

```sh
taf update
taf install autodock-vina
```

Install the exact release:

```sh
taf install autodock-vina 1.2.7-r1
```

For local testing before the app is published to the public index:

```sh
taf install --from .
```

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

## Package

```text
name: autodock-vina
command: taf-autodock-vina
version: 1.2.7-r1
kind: tool
image: ghcr.io/taffish/autodock-vina:1.2.7-r1
```

## Container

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

## Upstream

- Project: AutoDock Vina
- Source: <https://github.com/ccsb-scripps/AutoDock-Vina>
- Documentation: <https://autodock-vina.readthedocs.io>
- Release page: <https://github.com/ccsb-scripps/AutoDock-Vina/releases>

## Maintainer Notes

Useful checks before publishing:

```sh
taf check
taf compile -- --help
taf compile vina --help
taf publish --release --dry-run
docker build --check -f docker/Dockerfile .
```

The repository wrapper files are licensed under Apache-2.0. AutoDock Vina and
the Python packages installed in the container are distributed under their own
upstream licenses.
