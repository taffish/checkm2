taf-checkm2 1.1.0-r1

CheckM2 1.1.0 runtime for estimating microbial genome-bin completeness and
contamination with machine-learning models. The production DIAMOND database is
not bundled and must be prepared separately.

Important database note:
  CheckM2 1.1.0 requires the CheckM2 DIAMOND database v3 from Zenodo
  10.5281/zenodo.14897628. This database is not backward-compatible with
  CheckM2 versions below 1.1.0. Prefer passing the database explicitly with
  --database_path for reproducible TAFFISH runs.

Usage:
  taf-checkm2 -- --help
  taf-checkm2 checkm2 --help
  taf-checkm2 checkm2 predict --input BINS --output-directory OUT --database_path DB.dmnd
  taf-checkm2 checkm2 database --download --path DBROOT --no_write_json_db
  taf-checkm2 checkm2 testrun --database_path DB.dmnd

Wrapper options:
  taf-checkm2 --help       Show this TAFFISH help.
  taf-checkm2 --version    Show TAFFISH package metadata.
  taf-checkm2 -- --help    Show upstream CheckM2 help.
  taf-checkm2 --compile    Print the generated runner shell.

Default upstream command:
  checkm2

Command mode:
  Use explicit command mode for CheckM2 subcommands:
    taf-checkm2 checkm2 predict ...
    taf-checkm2 checkm2 database ...
    taf-checkm2 checkm2 testrun ...

  Avoid writing taf-checkm2 predict ... directly, because predict is a
  CheckM2 subcommand, not a standalone executable in the container.

Prepare a database:
  mkdir -p checkm2-db
  taf-checkm2 checkm2 database --download \
    --path "$PWD/checkm2-db" \
    --no_write_json_db

Predict quality for genome bins:
  taf-checkm2 checkm2 predict \
    --input bins/ \
    --output-directory checkm2-out \
    --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
    --threads 8

Selected input files:
  taf-checkm2 checkm2 predict \
    --input bin1.fna bin2.fna bin3.fasta.gz \
    --output-directory checkm2-out \
    --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
    --threads 8

Upstream testrun after preparing the database:
  taf-checkm2 checkm2 testrun \
    --database_path "$PWD/checkm2-db/CheckM2_database/uniref100.KO.1.dmnd" \
    --threads 4

Common options:
  --input, -i              Folder or list of FASTA/FASTA.GZ bins.
  --output-directory, -o   Output directory; use --force to overwrite.
  --database_path PATH     Compatible CheckM2 DIAMOND database file.
  --threads, -t N          Number of CPU threads.
  --lowmem                 Reduce DIAMOND memory use.
  --genes                  Treat inputs as predicted protein FASTA.
  --resume                 Reuse existing Prodigal and DIAMOND outputs.

Packaged commands:
  checkm2, diamond, prodigal, python, python3, bash, gzip, tar

Platform:
  Native container build: linux/amd64 only. CheckM2 1.1.0 depends on
  TensorFlow 2.17, which was not available for linux/arm64 in the tested
  conda channels. Docker/Podman on arm64 hosts will use amd64 emulation via
  the runtime args embedded in this app.

Outputs:
  quality_report.tsv       Completeness and contamination summary.
  checkm2.log              Run log in the output directory.
  protein_files/ and diamond_output/ contain intermediates unless removed.

Boundaries:
  The production CheckM2 DIAMOND database, input bins, binning workflow,
  taxonomy, CheckM1, GTDB-Tk, QUAST, and downstream QC summaries are not
  bundled. Database download requires network access and persistent storage.
  Smoke tests are offline and validate the runtime, dependencies, internal
  models, bundled testrun files, and missing-database boundary; they do not
  run a production CheckM2 prediction without a real database.

Upstream:
  Homepage: https://github.com/chklovski/CheckM2
  Database: https://zenodo.org/record/14897628
  License: GPL-3.0 upstream; TAFFISH app files are Apache-2.0.
  Citation: Chklovski et al. 2023, Nature Methods.
