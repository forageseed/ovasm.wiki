# Species Pangenome & Short-Read Cohorts

[English](Pangenome) | [简体中文](zh-Pangenome)

`ovasm pan` merges multi-sample organelle assembly graphs without breaking sample paths (`pan merge`), reconstructs individual accessions from Illumina WGS short reads using Empirical Bayes + Poisson fragment-span falsification (`pan reconstruct`), and aggregates hundreds to thousands of samples into population graphs and VCFs (`pan cohort`).

## 1. Build a Species Pan-Graph (`pan merge`)

Prepare a tab-separated file `panel_samples.tsv` mapping each sample name to either an `ovasm run` directory or a specific `organelle.gfa` file:

```text
ACC_001	assemblies/ACC_001
ACC_002	assemblies/ACC_002
```

Merge both organelles at once (`pan/pan.mitochondrion.gfa` and `pan/pan.plastid.gfa`), or one organelle explicitly:

```sh
ovasm pan merge -s panel_samples.tsv -G all -o pan

# Single organelle directly from GFA list:
ovasm pan merge -s mt_gfas.tsv -o pan/pan.mitochondrion.gfa
```

OVASM also supports importing external PGGB/minigraph graphs via `ovasm pan import` / `ovasm pan build`.

## 2. Reconstruct One Individual from Short Reads (`pan reconstruct`)

`pan reconstruct` takes paired Illumina WGS reads against both mitochondrial and plastid reference pan-graphs, separating strictly read-decided assemblies (`<organelle>.reads.fasta`) from panel-assisted assemblies (`<organelle>.fasta`):

```sh
ovasm pan reconstruct \
  --reads wgs_R1.fq.gz --reads wgs_R2.fq.gz \
  --reference mitochondrion=pan/pan.mitochondrion.gfa \
  --reference plastid=pan/pan.plastid.gfa \
  --sample ACC_001 --threads 8 --out recon/ACC_001
```

Key flags:
- `--reads`: WGS paired-end reads (or `--target-reads` to reuse already-recruited reads).
- `--target-depth <FLOAT>`: optional cap on kept bases / reference graph bases.
- `--no-frontier`: skip the WGS k-mer frontier walk for novel accession sequences absent from the panel.
- `--frontier-memory-gib <INT>`: k-mer count table budget for frontier walks (power of 2, default `4` GiB).

## 3. Synthesize a Cohort (`pan cohort`)

Prepare `cohort_samples.tsv` (`sample<TAB>recon_dir`), then synthesize population matrices, VCFs, and junction frequencies:

```sh
ovasm pan cohort --samples cohort_samples.tsv --out cohort_out
```

Outputs under `cohort_out/<organelle>/`: `cohort.gfa` (unbridged panel priors cut), `presence.tsv`, `presence.calls.tsv`, `genotypes.tsv`, `genotypes.vcf`, `junctions.tsv`, `nearest.tsv`, plus top-level `cohort.json`.
