# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This repository documents the bioinformatics workflows used in a stent biofilm microbiome manuscript. It contains two shell-script workflow files — not a runnable application — serving as a reproducibility record for the analysis pipelines.

## Repository Contents

- `qiime_scripts` — QIIME-based 16S rRNA bacterial community analysis pipeline (barcode extraction → paired-end joining → demultiplexing → de novo OTU picking → sample collapse)
- `pipits_brocc` — Fungal ITS sequencing pipeline using PIPITS (read joining, ITS extraction, OTU clustering via UNITE) followed by BROCC for taxonomic assignment, plus MUSCLE alignment and FastTree phylogenetics

## Key Conventions

These files are **workflow documentation**, not executable scripts. Commands use placeholder paths in ALL_CAPS (e.g., `ILLUMINA_DEMULTIPLEXED_FASTQ`, `MAPPING_FILE.txt`, `LOCAL_BLAST_DB`) that must be substituted with real paths before running.

External tool dependencies:
- `qiime_scripts`: QIIME 1.x (Python 2), `extract_barcodes.py`, `join_paired_ends.py`, `split_libraries_fastq.py`, `pick_de_novo_otus.py`, `collapse_samples.py`
- `pipits_brocc`: PIPITS (`pipits_getreadpairslist`, `pipits_prep`, `pipits_funits`, `pipits_process`), BROCC (`brocc.py`), MUSCLE, FastTree, BLAST+ (`blastn`)

There are no build steps, package managers, or test suites. Changes to these files are edits to the documented workflow commands and their inline comments.
