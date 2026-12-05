# FAQ

[English](FAQ) | [简体中文](zh-FAQ)

## Are the built-in seed databases compiled into the executable?

**Yes.** All plant, animal, and fungal seed FASTA libraries, conserved protein panels (`data/*.faa`), NCBI genetic codes, nuclear rDNA filters, and `seeddb/full-eukaryota.ovseed` are embedded inside `ovasm` at compile time (`include_bytes!`/`include_str!`). You do not need to download any external seed files—though you can supply `-S` / `--seeds` to replace built-in seeds for custom species.

## How can I run OVASM fastest on huge (>50 GB) HiFi datasets?

1. **Compress inputs with `bgzip` instead of plain `gzip`:** `ovasm` decompresses BGZF streams in parallel across worker threads (with CRC/block verification), whereas plain single-stream `.gz` files saturate one CPU core on the first pass.
2. **Leave ≥20 GB free disk headroom above input/replay size:** OVASM automatically caches packed 2-bit sequences and lossless quality blocks on disk so final output generation requires zero extra raw `.fq.gz` passes.

## Which reads can I use?

- **Automatic detection:** `ovasm run auto -i <reads> -o <out>` infers HiFi, ONT, hybrid, Illumina short reads, and `modBAM` tags automatically.
- **Explicit modes:** `run hifi` (FASTQ/FASTA/BAM/uBAM), `run ont` (R10/R9/CLR), `run hybrid` (ONT/CLR + Illumina), `run short` (Illumina paired-end).
- Already-enriched organelle reads go in with `--read-set target`.

## What does `decisive=false` mean?

Plant mitogenomes commonly coexist in multiple repeat-mediated isoforms, and reads often support more than one arrangement equally well. OVASM emits a representative layout in `molecules.fasta`, keeps all read-supported connections in `organelle.gfa`, and records per-junction read counts in `evidence.json`.

## Why did large intermediate files disappear after a `complete` / `partial` run?

To save tens of GB of disk space, OVASM removes tracked temporary recruitment pools (`recruit/numt_candidates.fastq`, `recruit/source_candidates/`, per-pass scratch) after finishing `complete` or `partial` and records them under `intermediates_removed` in `summary.json`. `recruit/<organelle>.fastq` and all final FASTA/GFA/JSON reports always remain. Pass `--keep-intermediates` to retain everything (`failed` and `no_molecule` runs keep everything automatically).

## `k_accepted` is `false`. What should I do?

No `k` in the `1001 → 101` ladder yielded molecules explaining at least half of the graph, so OVASM kept the closest attempt. Try supplying a closer seed with `-S`, inspecting `assembly.gfa` / `organelle.unresolved.gfa` in Bandage, or running `--recruit both` / `--recover-mito-paths`.
