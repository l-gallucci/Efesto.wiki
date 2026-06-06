# MetalGenie-Evo Documentation

MetalGenie-Evo is a profile HMM annotation pipeline for iron-cycling and metal resistance
genes in genomes and metagenomes. It extends [FeGenie](https://github.com/Arkadiy-Garber/FeGenie)
with coordinate-aware operon clustering, a cluster confidence scoring system, an expanded
curated HMM library, and integration with external tools (UniOP, antiSMASH, Anvi'o).

---

## Contents

### Getting started
- [Installation](installation.md)
- [Usage — quick start](../README.md#usage)

### HMM library
- [HMM library overview](hmm_library.md) — categories, sources, model counts, registry format
- [Iron-sulfur assembly models](iron_sulfur_assembly.md) — SUF / ISC biology and HMM details
- [Library curation log](hmm_library_curation.md) — deduplication decisions, deprecation rationale
- [Biological rationale for new models](hmm_expansion_biological_rationale.md) — all new categories

### Pipeline logic
- [Operon rules](operon_rules.md) — rule engine, JSON schema, TonB/ExbBD energizer-guard
- [Cluster confidence scoring](cluster_confidence_scoring.md) — formula and all four components
- [AntiSMASH BGC integration](antismash_bgc.md) — siderophore BGC boost

### Outputs and integration
- [Output formats](output_formats.md) — all files, all columns
- [Anvi'o integration](anvio_integration.md) — functions import, gene-scores import
- [Visualisation](visualisation.md) — R heatmap script

### Development
- [Extending the HMM library](extending_the_library.md) — adding models, curation workflow
- [Publication plan](publication_plan.md) — manuscript roadmap

---

## Quick orientation

```
Input: FAA/FNA + GFF  →  hmmsearch  →  genomic clustering  →  operon rules
  →  confidence scoring  →  GFF3 + TSV + summary stats + optional Anvi'o TSVs
```

Key design decisions:
- **One hit per ORF** (highest bitscore wins across all HMMs).
- **Operon clustering** uses bp coordinates (GFF mode) or Prodigal ordinal index (fallback).
- **Confidence score** is multiplicative: `hmm_weight × co_occ_score × uniop_pair_score × bgc_boost`.
- **TonB-ExbBD** are energy-transducer proteins, not substrate-specific; a cluster of only
  Ton-motor proteins is dropped by the `SIDERO_TRANSPORT` rule (see [Operon rules](operon_rules.md)).
- **Zero-cutoff models** (MetHMMDB + 14 FeGenie siderophore models) use `--zero_cutoff_min_bitscore`
  as a bitscore floor instead of a calibrated threshold.

---

## Citing MetalGenie-Evo

If you use MetalGenie-Evo, cite all sources that apply to your run. See [README — Citations](../README.md#citations).
