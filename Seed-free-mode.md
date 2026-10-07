# Seed-free mode

[English](Seed-free-mode) | [简体中文](zh-Seed-free-mode)

By default ovasm recruits organelle reads with seeds (the built-in [library](Seed-library) or your own). **Seed-free
mode** needs no seeds at all. Use it when the library has nothing close to your species and you have no suitable
reference, or as a cross-check of the seeded result. It needs **HiFi** reads from a whole-genome library.

## How it works

Organelle genomes are sequenced far deeper than the nuclear genome (a nuclear peak of 10–20x against hundreds or
thousands of x for the organelles), so organelle reads can be told apart by depth. Three steps, none of which needs a
reference sequence:

1. **Find by depth** (`ovasm discover`). A sample of the reads is sketched into k-mers and the nuclear depth peak is
   estimated. Reads whose k-mers are far deeper (three times the nuclear peak) are collected and split into **depth
   clusters**; each cluster is one candidate organelle genome.
2. **Say which organelle each cluster is** (`ovasm panel`). The reads of a cluster are matched against a panel of
   conserved mitochondrial and plastid proteins. The cluster is called `mitochondrion`, `plastid`, `mixed` or `none` by
   how many genes of each kind it encodes.
3. **Remove nuclear leftovers** (`ovasm components`). High-copy nuclear sequence can be as deep as an organelle and ride
   along in a cluster. After assembly each connected part of the graph is kept or dropped by its length, depth and
   conserved genes; `components.json` records every decision and the reason.

## Run it

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --recruit discover --out out/ --threads 8
```

`--recruit` has three values:

| Value | Reads come from | Use when |
|---|---|---|
| `seeds` (default) | the seeds: the built-in library or your `--seeds` | the library or your reference is close to the species |
| `discover` | depth clusters called as the target organelle | there is nothing close to use as a seed |
| `both` | seed reads plus the depth clusters called as the target (each read once) | you want a cross-check, or the seeds recruit too little |

To look at each stage yourself:

```bash
ovasm discover --reads sample.hifi.fastq.gz --out discover --threads 8
ovasm panel --reads discover/cluster1.fastq --reads discover/cluster2.fastq --out-json discover/identify.json
ovasm components --gfa assembly.gfa --organelle mitochondrion --out assembly.filtered.gfa --out-json components.json
```

## Read the output before you trust it

| File | What to check |
|---|---|
| `discover/discover.json` | every cluster: number of reads, estimated depth, file |
| `discover/identify.json` | the call for every cluster and the gene counts behind it. A `mixed` cluster cannot be used as it is; a small `none` cluster is usually noise |
| `components.json` | which graph parts were kept or dropped, and why |
| `summary.json` | `k_accepted`, `decisive`, molecule lengths |

What the log looks like (simulated reads: a 368 kb mitochondrion at 40x, a 154 kb plastid at 150x and random "nuclear"
sequence at 8x, so it only shows the shape of the output):

```
sketch: ... nuclear peak 7x, organelle threshold 21x (sketch depth)
cluster1: ~215x (1930 reads) ... mitochondrion 1 genes, plastid 62 genes  -> plastid
cluster2:  ~83x (58 reads)   ... mitochondrion 4 genes, plastid 1 genes   -> none
cluster3:  ~41x (1168 reads) ... mitochondrion 34 genes, plastid 4 genes  -> mitochondrion
run: 1 cluster(s) hold the mitochondrion: 1168 reads
run: 1 cluster(s) hold the plastid: 1930 reads
```

## A real example: *Arabidopsis thaliana* Col-0 (HiFi, 11 GB)

`discover` sampled 3.0 Gbp; the nuclear peak was 17x and the organelle threshold 51x. Two clusters:

| Cluster | Reads | Depth | `panel` call |
|---|---|---|---|
| `cluster1` | 197,073 | ~28,000x | plastid (64 plastid genes, 14 mitochondrial) |
| `cluster2` | 19,934 | ~810x | mitochondrion (35 mitochondrial genes, 14 plastid) |

Assembling `cluster2` gave one 367,808 bp circle, as good as the seeded result (99.986% of the gold-standard 101-mers
were found in it, 99.973% the other way round). Cost: `discover` took 22 minutes on a busy server and peaked at
**6.9 GB** of memory (the most of any step: fine on a 12 GB laptop, but do not run it next to other big jobs); `panel`
took 2.5 minutes and 267 MB; assembly took seconds.

## When it fails

1. **The organelle does not stand out.** Low organelle depth, or a nuclear genome rich in high-copy repeats, leaves no
   cluster whose reads encode the conserved proteins. ovasm stops with an error that says so, for example
   `ovasm found no depth cluster whose reads encode the conserved mitochondrion proteins`. Give seeds instead.
2. **Both organelles at the same depth** fall into one cluster, called `mixed`. It cannot be used directly; use seeds.
3. **Nuclear high-copy sequence gets in.** The component filter removes most of it, but its thresholds were set on data
   whose truth we knew and have not been blind-tested. A real small circle that has no conserved genes and sits below half
   the reference depth is dropped too, so look at `components.json`.
4. **It is not more reliable than seeds.** In our cross-species tests the seed-free route passed no more genomes than the
   seeded one. Prefer a close reference when you have one.
5. HiFi only: not for ONT, CLR or Illumina reads.
