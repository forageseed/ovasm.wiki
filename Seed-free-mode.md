# Seed-free & protein self-seeding modes

[English](Seed-free-mode) | [简体中文](zh-Seed-free-mode)

When no close relative's nucleotide genome is in the [compiled-in seed library](Seed-library), OVASM can seed recruitment directly from the sample's own HiFi reads using conserved six-frame BLOSUM62 protein anchors and read-depth clustering.

## 1. Default Protein Self-Seeding (`-P` / `--protein-seeds`)

Enabled by default on `ovasm run hifi` whole-genome libraries across all lineages (`landplants`, `metazoa`, `fungi`, and custom lineages):

1. Samples k-mer depth sketches to locate the nuclear depth gate.
2. Collects high-depth / organelle-like reads and extracts conserved organelle protein hits against the lineage protein panel (`data/organelle_proteins.faa`, `metazoa_mito_proteins.faa`, or `fungi_mito_proteins.faa`) under a reversed-sequence false-positive control.
3. Writes verified sample-native seeds into `<out>/protein-seeds/` and runs competitive gated recruitment; falls back to the `-x` compiled-in seeds only for organelles that lacked a confident cluster.

Disable with `--no-protein-seeds` to seed strictly from `--seeds` or the `-x` nucleotide library.

## 2. Full Seed-Free Discovery (`--recruit discover | both`)

For species far outside built-in nucleotide seeds (or as an independent reference-free control), switch `--recruit`:

```sh
ovasm run hifi -i sample.hifi.fq.gz -G all --recruit discover -t 16 -o out_discover/
```

| Value | Recruitment source | When to use |
|---|---|---|
| `seeds` (default, paired with `-P`) | Sample protein seeds + compiled-in `--seeds` | Everyday runs |
| `discover` | Depth clusters (`find discover`) classified by conserved proteins (`find classify`) | Divergent taxa without reference seeds |
| `both` | Union of seed-recruited reads and discovered organelle depth clusters | Cross-validation or ultra-fragmented mitogenomes |

Individual stages are also directly inspectable:

```sh
ovasm find discover --reads sample.hifi.fq.gz --out discover --threads 16
ovasm find classify --reads discover/cluster_*.fastq --out classify.json
```
