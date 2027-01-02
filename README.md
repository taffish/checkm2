# CheckM2

CheckM2 estimates the completeness and contamination of microbial genome bins.

CheckM2 is developed by the [CheckM2 project](https://github.com/chklovski/CheckM2). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `checkm2` · `1.1.0-r1`

📖 **Usage guide** — See how to install and use this version on [TAFFISH Hub](https://taffish.github.io/en/apps/checkm2/1.1.0-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/checkm2) and [GHCR](https://github.com/taffish/checkm2/pkgs/container/checkm2).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

CheckM2 1.1.0 provides `checkm2` for genome quality estimates. The required CheckM2 DIAMOND database v3 is separate, and the built-in database downloader needs network access.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`.

```sh
taf update
taf install checkm2 1.1.0-r1
```

## Data and Databases

<details>
<summary>Database Boundary</summary>

Real CheckM2 prediction requires a compatible CheckM2 DIAMOND database. The
database is large, versioned scientific data and belongs in a persistent
project or site directory, not inside the TAFFISH runtime image.

CheckM2 `1.1.0` uses the DIAMOND database version 3 from Zenodo DOI
`10.5281/zenodo.14897628`. Upstream states that the models and database for
`1.1.0` are not backward-compatible with CheckM2 versions below `1.1.0`.

Prepare a database in a persistent host directory:

```sh
mkdir -p checkm2-db
taf-checkm2 checkm2 database --download \
  --path "$PWD/checkm2-db" \
  --no_write_json_db
```

The expected database file is normally:

```text
checkm2-db/CheckM2_database/uniref100.KO.1.dmnd
```

`--no_write_json_db` is recommended for TAFFISH because it avoids writing a
database path into the package installation directory inside the container.
For reproducible runs, pass the database explicitly to `predict` or `testrun`
with `--database_path`.

</details>

## Quick Start

Run in a directory containing `bin1.fna`, `bin2.fna` and `bin3.fasta.gz`. The compatible version 3 DIAMOND database must already exist at `checkm2-db/CheckM2_database/uniref100.KO.1.dmnd`.

```sh
taf-checkm2-v1.1.0-r1 checkm2 predict  --input bin1.fna bin2.fna bin3.fasta.gz  --output-directory checkm2-out  --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd"  --threads 8
```

Read `checkm2-out/quality_report.tsv` for the completeness and contamination estimates and `checkm2-out/checkm2.log` for diagnostics.

## Usage

### Common Usage

Predict genome-bin quality from a directory of bins:

```sh
taf-checkm2 checkm2 predict \
  --input bins/ \
  --output-directory checkm2-out \
  --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
  --threads 8
```

Predict selected files:

```sh
taf-checkm2 checkm2 predict \
  --input bin1.fna bin2.fna bin3.fasta.gz \
  --output-directory checkm2-out \
  --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
  --threads 8
```

Run the upstream testrun after preparing the database:

```sh
taf-checkm2 checkm2 testrun \
  --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
  --threads 4
```

Use predicted proteins instead of nucleotide bins:

```sh
taf-checkm2 checkm2 predict \
  --input proteins/ \
  --genes \
  --extension .faa \
  --output-directory checkm2-protein-out \
  --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
  --threads 8
```

### Wrapper and Command Mode

`taf-checkm2 --help` shows the TAFFISH help in `docs/help.md`.

Use `--` for option-leading upstream calls:

```sh
taf-checkm2 -- --help
taf-checkm2 -- --version
```

Use explicit command mode for CheckM2 subcommands:

```sh
taf-checkm2 checkm2 predict --help
taf-checkm2 checkm2 database --help
taf-checkm2 checkm2 testrun --help
```

Do not write `taf-checkm2 predict ...` directly. With TAFFISH command mode,
`predict` would be treated as a container executable, while CheckM2 expects
`predict` to be a subcommand of `checkm2`.

### TAFFISH help

```sh
taf-checkm2-v1.1.0-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/checkm2/1.1.0-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Outputs

The main output is:

- `quality_report.tsv`: completeness and contamination summary
- `checkm2.log`: run log
- `protein_files/`: Prodigal protein calls, unless removed
- `diamond_output/`: DIAMOND annotation outputs, unless removed

Use `--force` if you want CheckM2 to overwrite a non-empty output directory.
Use `--lowmem` to reduce DIAMOND memory use at the cost of runtime.

## Technical Details

Release: [v1.1.0-r1](https://github.com/taffish/checkm2/tree/v1.1.0-r1) · [Package manifest](https://github.com/taffish/checkm2/blob/abbf8b898821188f3ecf9226e727e1980953106f/taffish.toml) · Image: `ghcr.io/taffish/checkm2:1.1.0-r1`

<details>
<summary>Package overview</summary>

`taf-checkm2` packages CheckM2 `1.1.0`, a machine-learning tool for estimating
microbial genome-bin completeness and contamination. It is useful for MAGs,
SAGs, and isolate genomes after assembly/binning.

This image packages the CheckM2 runtime, models, bundled upstream testrun
genomes, DIAMOND, Prodigal, TensorFlow, LightGBM, scikit-learn, NumPy, SciPy,
Pandas, and Python. It intentionally does **not** bundle the production
CheckM2 DIAMOND reference database.

</details>

<details>
<summary>Package Identity</summary>

- name: `checkm2`
- command: `taf-checkm2`
- TAFFISH version: `1.1.0-r1`
- kind: `tool`
- container: `ghcr.io/taffish/checkm2:1.1.0-r1`
- native platform: `linux/amd64`
- upstream: CheckM2 `1.1.0`
- upstream runtime version: `checkm2 --version` prints `1.1.0`

</details>

<details>
<summary>Installation notes and alternatives</summary>

```sh
taf install checkm2
```

Then run:

```sh
taf-checkm2 --help
taf-checkm2 -- --help
taf-checkm2 checkm2 --help
```

</details>

<details>
<summary>Container Contents</summary>

The image includes:

- CheckM2 `1.1.0`
- Python `3.12`
- DIAMOND `2.1.11`
- Prodigal `2.6.3`
- TensorFlow `2.17`
- LightGBM, scikit-learn, NumPy, SciPy, Pandas
- CheckM2 upstream models, metadata, checksum files, and testrun genomes
- upstream README, changelog, and GPL-3.0 license text under `/opt/checkm2`

</details>

<details>
<summary>Platform</summary>

This app is native `linux/amd64` only. During packaging, the same conda
environment could be solved on `linux/amd64`, but `tensorflow=2.17` was not
available for `linux/arm64` in the tested conda channels.

The `src/main.taf` wrapper embeds Docker/Podman `--platform linux/amd64` runtime
args so arm64 hosts can run the image through amd64 emulation when Docker or
Podman supports it. This is not native arm64 support. Apptainer availability
depends on the local site/runtime support for the amd64 image.

</details>

<details>
<summary>Boundaries</summary>

This app is a CheckM2 runtime, not a genome binning workflow. It does not run
assembly, binning, CheckM1, GTDB-Tk, QUAST, taxonomic classification, coverage
calculation, or downstream reporting.

The production DIAMOND database is not bundled. Database download requires
network access and persistent storage. Offline prediction requires that the
database has already been prepared and provided with `--database_path`.

Smoke tests are intentionally offline. They check the runtime version,
subcommand help, Python dependencies, compatible database-version metadata,
bundled testrun checksums, DIAMOND and Prodigal versions, and the
missing-database boundary. They do not validate biological prediction accuracy
on a production database.

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-3.0.

### Upstream and Citation

- upstream repository: https://github.com/chklovski/CheckM2
- upstream release: https://github.com/chklovski/CheckM2/releases/tag/1.1.0
- current database record: https://zenodo.org/record/14897628
- publication: Chklovski et al. 2023, Nature Methods
- DOI: `10.1038/s41592-023-01940-w`
- PMID: `37500759`

The TAFFISH app files are Apache-2.0. Upstream CheckM2 is GPL-3.0; the upstream
license text is preserved in the container.

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
