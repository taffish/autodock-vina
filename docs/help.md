taf-autodock-vina 1.2.7-r1

TAFFISH wrapper for AutoDock Vina, a molecular docking engine for predicting
protein-ligand binding modes and affinities.

Usage:
  taf-autodock-vina [TAF-APP-OPTION]
  taf-autodock-vina [VINA-ARGS...]
  taf-autodock-vina -- [VINA-ARGS...]
  taf-autodock-vina vina [VINA-ARGS...]
  taf-autodock-vina <COMMAND> [COMMAND-ARGS...]

TAF app options:
  -h, --help       Show this help text
  -v, --version    Show package and command version
  --compile        Print generated shell code instead of running it
  --               Pass all following arguments to AutoDock Vina

Upstream help:
  taf-autodock-vina -- --help

Default AutoDock Vina examples:
  taf-autodock-vina -- --receptor receptor.pdbqt --ligand ligand.pdbqt \
    --center_x 0 --center_y 0 --center_z 0 \
    --size_x 20 --size_y 20 --size_z 20 \
    --out poses.pdbqt
  taf-autodock-vina -- --config vina.conf --out out.pdbqt --log vina.log

Explicit container command examples:
  taf-autodock-vina vina --help
  taf-autodock-vina vina --config vina.conf --out out.pdbqt --log vina.log
  taf-autodock-vina vina_split --input out.pdbqt
  taf-autodock-vina mk_prepare_ligand.py -h
  taf-autodock-vina mk_prepare_receptor.py -h
  taf-autodock-vina mk_export.py -h

Container commands:
  vina
  vina_split
  mk_prepare_ligand.py
  mk_prepare_receptor.py
  mk_export.py
  python

Notes:
  - This command runs AutoDock Vina inside the TAFFISH container image.
  - Use "--" before upstream options when an option may be handled by the
    TAFFISH wrapper itself, such as "--help".
  - When the first argument names a command available in the image, TAFFISH can
    run that command directly inside the same container.
  - Use explicit command mode for helper tools such as vina_split and Meeko
    scripts.
  - Input receptor and ligand files are usually expected in PDBQT format.
  - Meeko tools are commonly used to prepare or export docking inputs and
    outputs; check each script's own "-h" output for its accepted options.
  - Input and output paths should be accessible from the current working
    directory or from mounted user paths.
  - This image includes the upstream Vina binaries and the Python docking
    preparation environment recommended by the AutoDock Vina documentation.

Container:
  image: ghcr.io/taffish/autodock-vina:1.2.7-r1
  supported backends: apptainer, podman, docker

Upstream:
  project: AutoDock Vina
  source:  https://github.com/ccsb-scripps/AutoDock-Vina
  docs:    https://autodock-vina.readthedocs.io
