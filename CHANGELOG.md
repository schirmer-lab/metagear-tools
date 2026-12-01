# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).
Versions are date-based (`YY.MM`, or `YY.MM.N` for a fix within the same month) and are released
in lockstep with [metagear-pipeline](https://github.com/schirmer-lab/metagear-pipeline): the two
share a version number because the wrapper mirrors the pipeline's workflow and parameter definitions.

## [Unreleased]

## [26.12] - 2026-12-01

Paired with pipeline 26.12, which changes no workflow or parameter definition, so the commands and their options are as in 26.11.

### Changed

- `install.sh` falls back to pipeline 26.12 instead of 26.11 when the GitHub API cannot be reached to look up the latest release.

## [26.11] - 2026-11-10

Paired with pipeline 26.11.

### Added

- `easy_map`: map reads against a catalog the caller supplies, with `--input`, `--catalog` and `--catalog_label`. `--catalog_index` points at a bwa index built earlier from the same catalog so the pipeline skips its own index build.
- `qc` takes `--assay dna|rna`. `qc_dna` and `qc_rna` stay as aliases, so existing commands keep working.
- When `qc` is called without `--assay`, the assay is worked out from the reads: `lib/detect_assay.py` measures how concentrated the library is across the top ten sequences. A reading that falls between the two thresholds stops the run and asks rather than guessing.
- `lib/check_mapping_resources.py` sizes the abundance processes for one node from the peak_rss recorded in earlier runs' execution traces, projecting to a new catalog size and library count.
- Developer documentation under `docs/`: architecture, contributing, development guide, release guide and troubleshooting. These pages documented this repository but had stayed behind in the platform repo when the CLI was split out.
- `--reuse-outputs` now auto-discovers a previous run's viral detection output, and the gene catalog's abundance tables (`representative_genes_tpm`, `representative_genes_rpkm`, `representative_genes_count`) for the `virus` workflow, matching the pipeline's new skip-if-set paths.

### Changed

- `metagear --help` groups the workflows rather than listing them flat, and carries the QC parameters.
- `resources.yaml` accepts a memory expression for a process whose memory tracks its input, instead of requiring a flat number.
- The empty Setup section is gone from the help.
- `.gitignore` covers local scratch directories, Python bytecode, and the log files the TSM backup client writes into whatever directory it runs in.

### Fixed

- The assay thresholds were re-measured under the settings that actually ship, then recalibrated on the whole DNA batch. Twelve hand-picked samples put the DNA ceiling at 0.069%; all twenty put it at 0.590%, so a real sample had been landing in the dead zone and stopping a run.
- `lib/build_resources_config.sh` kept only the text before the first comma in a quoted field, reading the rest as further keys.
- The JSON parser choice is no longer inherited from the environment. An exported `JSON_PARSER` skipped the availability fallback, leaving jq's implementations live on a machine without jq.
- `lib/__pycache__/detect_assay.cpython-311.pyc` is no longer tracked; it had been committed by accident and shipped in the install archive.

## [26.09] - 2026-09-01

Paired with pipeline 26.09. Adopts date-based versioning; the jump from 1.0.1 is a change of scheme,
not 25 major versions.

### Added
- `metagear cluster` — brings a HyperQueue cluster up or down across the machines listed in
  `nodes.conf`, with `up`/`ensure`/`down`/`status`/`restart`/`jobs`/`scratch`/`db`/`sweep`. The server
  runs beside the Nextflow head process and workers attach from every node; nothing needs root.
  `METAGEAR_MODE=cluster` spreads a run over it, `single` (the default) keeps it on one machine.
- `cluster/mirror-dbs.sh` to replicate the reference databases to each node's local scratch, and
  `templates/cluster-nodes.conf` as the starting point for a site's node list.
- `metagear clean` reclaims a finished workspace's work directory via Nextflow's own `clean`, refusing
  while a run is still using it.
- `--reuse-from` names an earlier run's workspace to reuse outputs from, rather than only the current
  `--outdir`.
- Presets that run several workflows in order in one workspace, each reusing what the ones before it
  produced: `profiles`, `genomes`, `microbiome`.
- Support for the pipeline's new workflows in `workflow_definitions.json`: `virus`, `classification`,
  `mag`, `msp`, `structures`, and `genes` in place of `gene_analysis`.
- `metagear --version` (also `-version` / `version`) prints semver + install-time build number (YYMMDD), plus resolved utilities/pipeline paths so symlinked dev installs are obvious.
- `VERSION` file at the repo root holds the wrapper's semver.
- Install-time build stamp written to `$INSTALL_DIR/.build` on every install/re-install.
- Per-user resource overrides via `$INSTALL_DIR/resources.yaml`. `install.sh` seeds the file from `templates/resources.yaml` (skip-if-exists). `main.sh` regenerates `$INSTALL_DIR/resources.config` from it on every `metagear …` invocation, using the bash YAML generator at `lib/build_resources_config.sh`. Nextflow loads the regenerated config via `includeConfig` (per-key merging — coexists cleanly with the wrapper's existing block-level merge of `conf/metagear/*.config`).
- `--reuse-outputs` global flag: scans `--outdir` for outputs from prior runs (contigs, genes, gene/protein catalogs, abundance tables, protein annotations) and auto-injects the matching `--contigs_dir`/`--genes_dir`/`--representative_*` flags so the pipeline's existing skip-if-set logic kicks in. Mapping lives in `lib/reuse_outputs.json`; logic in `lib/auto_reuse.sh`. All-or-nothing per artifact (any sample's file missing → fall through to running fully). Explicit user-passed flags always win over auto-resolved ones. Loud logging of every match/skip on stderr.
- New `lib/build_resources_config.sh` — pure-bash 4+ generator that converts a restricted YAML schema (flow-style entries, `labels:` and `overrides:` sections) to a Nextflow config. Used both by `main.sh` (for per-user overrides) and by pipeline maintainers regenerating the pipeline's defaults from `conf/resources.yaml`.
- Fixed `merge_configuration.sh` to also recognize `withLabel:` blocks (previously only `withName:` was handled, causing label blocks in user configs to be silently dropped and prematurely close the `process { }` section).

### Changed

### Deprecated

### Removed

### Fixed

### Security

## [1.0.1] - 2025-08-20

### Added
- Automatic detection and installation of latest MetaGEAR Pipeline release
- Version specification support via `--pipeline` parameter (e.g., `--pipeline 1.0`)
- Validation of specified versions against GitHub releases
- Enhanced `--pipeline` parameter to accept both directory paths and version numbers

### Changed
- Now using MetaGEAR Pipeline v1.0 (previously v.0.1.1)
- Installation script now defaults to latest release instead of hardcoded version
- `--pipeline` parameter help text updated to reflect new dual functionality

### Deprecated

### Removed

### Fixed

### Security

## [1.0.0] - 2025-08-14

### Added
- Initial release of MetaGEAR Pipeline Wrapper
- Easy installation and setup tools for MetaGEAR Pipeline
- Command-line interface for launching Nextflow/NF-Core microbiome metagenomic workflows
- Quality control & trimming workflow launcher (FastQC, TrimGalore)
- Host- and contaminant-read removal workflow launcher (Kneaddata)
- Microbial Profiling workflow launcher (MetaPhlAn, HUMAnN)
- Database download functionality for Kneaddata, MetaPhlAn, HUMAnN
- Preview mode for workflow execution and script generation
- Automated installation script with environment detection
- Gene analysis workflow launcher
- Configuration management and default settings
- Comprehensive documentation and usage examples

### Changed
- Refactored JSON parser to use factory pattern for better maintainability
- Refactored workflow definitions for better maintainability
- Updated Jekyll configuration for documentation

### Fixed
- Documentation improvements and fixes
- Various bugfixes throughout development

[Unreleased]: https://github.com/schirmer-lab/metagear-tools/compare/26.12...HEAD
[26.12]: https://github.com/schirmer-lab/metagear-tools/releases/tag/26.12
[26.11]: https://github.com/schirmer-lab/metagear-tools/releases/tag/26.11
[26.09]: https://github.com/schirmer-lab/metagear-tools/releases/tag/26.09
[1.0.1]: https://github.com/schirmer-lab/metagear/releases/tag/v1.0.1
[1.0.0]: https://github.com/schirmer-lab/metagear/releases/tag/v1.0.0
