# Parameters

[English](Parameters) | [简体中文](zh-Parameters)

> Run `ovasm <module> <subcommand> -h` for everyday options or `--help` for every advanced flag. Note that `run auto`, `run hifi`, and `run short` use short flags (`-i`, `-G`, `-o`), whereas `run ont` and `run hybrid` require `--reads` (or `--long` + `--short`), `--organelle`, and `--out`.

## Core Assembly Flags (`run`)

| Flag | Commands | Description & Default |
|---|---|---|
| `-i, --reads <FILE>...` | `auto`, `hifi`, `short` (`--reads` on `ont`) | Input FASTQ/FASTA (plain, `.gz`, `.bgz`) or BAM/uBAM; repeat or space-separate multiple files |
| `--long`, `--short` | `auto`, `hybrid` | Long reads and paired short reads for hybrid assembly |
| `-o, --out <DIR>` | all (`--out` on `ont`/`hybrid`) | Output directory for `result.json`, `summary.json`, and organelle subdirectories |
| `-G, --organelle <TARGET>` | all (`--organelle` on `ont`/`hybrid`) | Target organelle: `mitochondrion` (`mt`, default on `hifi`/`short`), `plastid` (`pt`), or `both` (`all`) |
| `-x, --lineage <LINEAGE>` | all | Embedded seed & protein lineage (`landplants`/`0`, `metazoa`/`1`, `fungi`/`2`, `chlorophyta`, `rhodophyta`, `stramenopiles`, `alveolata`, `amoebozoa_other`; `auto` default on `run auto`, `landplants` otherwise) |
| `-S, --seeds <SPEC>` | all (`--seeds` on `ont`/`hybrid`) | Seed FASTA as `mt=PATH` / `pt=PATH` (or bare `PATH`); overrides compiled-in seeds for that organelle |
| `-t, --threads <N>` | all (`-T` alias on `hifi`/`short`) | Thread count (default: all logical CPUs) |
| `-g, --genome-size <SIZE>` | `hifi`, `short` | Collapsed nuclear genome size (`k`/`m`/`g`, e.g. `1.26g`) to guide the depth gate |
| `--nuclear-depth <FLOAT>` | `hifi`, `short` | Override nuclear depth peak for repeat-rich or polyploid genomes |
| `-P, --protein-seeds` / `--no-protein-seeds` | `hifi` | Sample-native protein self-seeding first (default on HiFi WGS; falls back to `-x` seeds) |
| `--read-set <MODE>` | `auto`, `hifi`, `short`, `ont`, `hybrid` | `whole-genome` (recruit first, default) or `target` (already enriched organelle reads) |
| `--mode <MODE>` | all | `fast` (default) or `standard` (adds downsampled replicates for junction reproducibility rates) |
| `--resolve-pooled-haplotypes` | `hifi`, `short`, `ont`, `hybrid` | Resolve coherent haplotypes in pooled/heteroplasmic phase blocks from original long reads |
| `-p, --sample <NAME>` | all | Sample identifier recorded in GFA segments and PanSN paths (`sample`) |
| `--keep-intermediates` | `hifi`, `short` | Keep large recruitment intermediates (`numt_candidates.fastq`, pass pools); cleaned automatically by default after `complete`/`partial` |
| `--json` | `hifi`, `short` | Print `result.json` summary to stdout upon completion |

## Caching & ONT Flags

| Flag | Commands | Description |
|---|---|---|
| `--ram-cache-gb <GiB>` | `hifi` | Hold replay sequences and qualities in up to `<GiB>` RAM instead of on disk (`0` default = disk replay when ≥20 GB headroom exists) |
| `--no-recruit-cache` | `hifi`, `short` | Disable read caching and stream directly from raw files |
| `--placeholder-qualities` | `hifi` | Omit original qualities during sequence replay (`*` qualities) to reduce disk/memory footprint |
| `--keep-recruit-qualities` | `hifi` | Preserve original FASTQ quality strings in recruited outputs (default behavior when disk budget allows) |
| `--chemistry <CHEM>` / `--r10` | `ont`, `hybrid` | ONT EC scheme: `auto` (R10 phased overlap EC on R10 FASTQ; `k=17,25` dBG on R9/CLR), `r10`, or `legacy` |
| `--recruit-rounds <N>` | `ont`, `hybrid` | Maximum ONT recruitment rounds (default `2`, or `5` for CLR) |
| `--recruit-max-bases <BYTES>` | `hifi`, `ont`, `hybrid` | Per-organelle cap on recruited bases held for assembly/correction |

## Methylation & `.ovseed` Flags

| Flag | Commands | Description |
|---|---|---|
| `--methylation` | `hifi`, `ont`, `hybrid` | Decode BAM `MM`/`ML` tags during recruitment, emit `methylation.{bed,json}`, and annotate GFA segments |
| `--methylation-bam <BAM>...` | `hifi`, `ont`, `hybrid` | Supply matching `modBAM`(s) when `--reads` are FASTQ/FASTA |
| `--max-read-methylation <FLOAT>` | `hifi`, `ont`, `hybrid` | Drop reads above this CpG `5mC` fraction (`0.0..=1.0`, e.g. `0.40`) to remove hypermethylated NUMTs/NUPTs |
| `--no-methylation` | `auto` | Skip automatic modification profiling on `modBAM` inputs |
| `--ovseed <FILE>` | `auto`, `hifi`, `ont`, `hybrid`, `short` | Supply an explicit `.ovseed` pack (otherwise uses compiled-in `full-eukaryota.ovseed`) |
| `--ovseed-compete-kingdoms` | `hifi`, `ont`, `hybrid`, `short` | Filter candidates by competition across eukaryotic kingdoms and the bacterial decoy panel |

## Pangenome Flags (`pan`)

See [Pangenome](Pangenome) for full workflows covering `pan merge`, `pan reconstruct`, and `pan cohort`.
