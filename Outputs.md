# Outputs

[English](Outputs) | [简体中文](zh-Outputs)

Every `ovasm run` writes a top-level `<out>/result.json` (schema `ovasm.result.v1`) and `<out>/summary.json`. Under `-G all` / `--organelle both`, organelle assemblies live under `<out>/mitochondrion/` and `<out>/plastid/`.

## Top-Level Files

| File | Description |
|---|---|
| `result.json` | Machine-readable run summary: `status` (`complete`, `partial`, `no_molecule`, `failed`), molecule counts/lengths/circularity, output paths, warnings, wall time, and peak RSS |
| `summary.json` | Full provenance: `k` ladder attempts, `k_accepted`, nuclear depth gate values, `intermediates_removed`, and runtime metrics |
| `auto-dispatch.json` | Created by `ovasm run auto`: detected chemistry, `.ovseed` lineage scores, modBAM status, and dispatched CLI arguments |

## Per-Organelle Files

| File | Description |
|---|---|
| `molecules.fasta` | Representative linearized/circularized sequences (circular land-plant plastids standardized to `LSC-IRb-SSC-IRa`) |
| `organelle.gfa` | Unified OV-GFA v1 assembly graph preserving read-supported alternative conformations, copy-number depths (`dp:f:`), and optional methylation tags (`MC:f:`, `MP:i:`, `MD:f:`, `MA:f:`) |
| `organelle.unresolved.gfa` | Present when unplaced repeat or low-depth candidate segments remain separated from the main graph |
| `evidence.json` | Spanning-read support and paired traversal counts for every link in `organelle.gfa` |
| `assessment.json` | Self-assessment: circularity, gene-set inventory, `decisive` flag, and graph complexity |
| `recruit/<organelle>.fastq` | Retained final recruited organelle reads |
| `methylation.bed` | Per-site `CG`, `CHG`, `CHH` 5mC and `6mA` bedMethyl summary (when `--methylation` is enabled) |
| `reads.methylation.tsv` | Per-read CpG methylation statistics and NUMT/NUPT filter decisions |
| `methylation.json` | Organelle methylation totals and adaptive filter cutoff details |

## Automatic Cleanup of Large Intermediates

When a run finishes with `complete` or `partial`, OVASM deletes large recruitment scratch files it created during that run (`recruit/numt_candidates.fastq`, `recruit/source_candidates/` pools, and per-pass intermediates — often tens of GB on big HiFi libraries) and lists removed paths in `summary.json` under `intermediates_removed`. Final `recruit/<organelle>.fastq`, all FASTA/GFA/JSON reports, and any pre-existing unrelated folders stay untouched. Pass `--keep-intermediates` to retain everything (`failed` and `no_molecule` runs always keep intermediates for inspection).
