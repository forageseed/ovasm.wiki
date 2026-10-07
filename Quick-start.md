# Quick start

[English](Quick-start) | [简体中文](zh-Quick-start)

Install ovasm first ([Installation](Installation)). Then check that `ovasm --version` works.

## 1. Assemble both organelles from HiFi reads

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --out out/ --threads 8
```

- `--reads` takes FASTQ or FASTA, optionally gzipped. Repeat it for several files.
- `--organelle` is `mitochondrion`, `plastid` or `both`. `both` reads the raw data once and assembles each organelle
  into its own folder, `out/mitochondrion/` and `out/plastid/`. For a single organelle the files go straight into `out/`.
- No `--seeds` are needed: ovasm uses its built-in [seed library](Seed-library) and writes the seeds it used to
  `out/seeds/`.

The log ends with one line per organelle, for example:

```
[ovasm] run: mitochondrion: 1 representative molecules; supported links 8/8; decisive=true
[ovasm] run: plastid: 1 representative molecules; supported links 4/4; decisive=false
```

## 2. Check the result before you use it

Open `summary.json` in each organelle folder:

| Field | What it tells you |
|---|---|
| `k_accepted` | `true`: the graph at the chosen k is explained by the molecules. `false`: no k was good enough; the closest attempt was kept, so treat the result with care |
| `decisive` | `true`: the reads single out one structure. `false`: several structures fit the reads equally well (common for plant mitochondria; not an error) |
| `lengths`, `circular` | length of each molecule and whether it closes into a circle |
| `links` | number of links in the graph |

`molecules.fasta` is the representative molecule. Details of every file: [Outputs](Outputs).

## 3. Other read types

```bash
# Illumina reads: a dense graph, k comes from the read length. Give every read file with --reads.
ovasm run --reads r1.fastq.gz --reads r2.fastq.gz --read-type sr --organelle both --out out/

# reads that already belong to the organelle (for example from `ovasm recruit`)
ovasm run --reads organelle.fastq --read-set target --organelle mitochondrion --out out/
```

Noisy long reads (ONT, CLR) are first corrected with `ovasm correct`; see `ovasm correct --help`.

## 4. Use your own seeds

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both \
  --seeds mitochondrion=mt_reference.fasta --seeds plastid=pt_reference.fasta --out out/
```

A close relative's genome recruits more reads than a distant one. Whatever organelle you leave out is still seeded
from the library. More in [Seed library](Seed-library); with no seeds at all see [Seed-free mode](Seed-free-mode).

## 5. How sure are the junctions? (`--mode standard`)

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --mode standard --out out/
```

`standard` also assembles downsampled replicates of the recruited reads and reports, for every junction, the share of
replicates that reproduce it (`summary.json`, `replicates/junctions.tsv`). It needs about 60x of organelle depth;
below that it falls back to `fast` and says so.

## 6. Merge several samples into a pangenome graph

Give each run its own sample name, then merge the OV-GFA graphs:

```bash
ovasm run --reads a.fastq.gz --organelle mitochondrion --sample sampleA --out runA/
ovasm run --reads b.fastq.gz --organelle mitochondrion --sample sampleB --out runB/
ovasm pan --gfa runA/organelle.gfa --gfa runB/organelle.gfa --out pan.gfa --out-json pan.json
```

For many samples put the paths in a file, one per line, and use `--gfa-list paths.txt`.
