# Benchmarks

[English](Benchmarks) | [简体中文](zh-Benchmarks)

![ovasm compared with Oatk, HiMT and PMAT](https://raw.githubusercontent.com/forageseed/ovasm/main/docs/benchmark.svg)

All numbers were measured by us. Please read [the limits](#limits) before drawing conclusions: ovasm is **not** shown to be
better across species.

## 1. *Arabidopsis thaliana* Col-0 mitochondrion

One HiFi data set (ERR6210723, 11 GB). Truth: the NC_037304 graph with 8 junctions and 4 branch points; the linear sequence
is compared with NC_037304. Two ways of giving the reads to the other tools: **full** (what a user does) and **150x**
(the reads ovasm recruited, downsampled to 150x, 5,134 reads).

| Tool | Reads | Junctions (strict / tolerant) | Branch points (strict / tolerant) | Linear sequence against NC_037304 | Pieces | Time |
|---|---|---|---|---|---|---|
| **ovasm** | full, recruited inside | 7/8 / 8/8 | 3/4 / 4/4 | one closed circle, 367,808 bp, 100% covered, 100% identical | 1 | about 195 s (recruitment 193 s, the rest 2 s) |
| Oatk | full | 8/8 / 8/8 | 4/4 / 4/4 | 98.97% covered, 99.9997% identical | 4 | 1,861 s (assembly alone 680 s) |
| HiMT | full | 6/8 / 7/8 | 3/4 / 3/4 | 99.82% covered, 99.990% identical | 15 | 5,905 s (assembly alone 3,839 s) |
| Oatk | 150x | 8/8 / 8/8 | 4/4 / 4/4 | 100% covered, 99.9997% identical | 3 | 42 s + 200 s recruitment |
| HiMT | 150x | 8/8 / 8/8 | 4/4 / 4/4 | 99.996% covered, 99.995% identical | 14 | 84 s + 200 s recruitment |

- Oatk has a full score on junctions with both inputs; HiMT drops to 6/8 on the full data. ovasm's missing junction is a
  convention about which side an overlap belongs to.
- Only ovasm returned one complete, base-exact closed circle. With full reads Oatk's graph had 92 segments (about 100 kb
  of redundancy); on the recruited 150x reads it had 6.
- **Recruitment helps the other tools too**: HiMT went from 6/8 to 8/8 junctions, and Oatk's graph from 92 segments to
  6; their times fell from 31–98 minutes to 4–5 minutes.
- The mitochondrial seed was Col-0's own reference. That makes recruitment easy; it changes which reads are recruited,
  not how the graph is built.

## 2. 63 *Arabidopsis thaliana* chloroplast genomes

The cohort of Zou et al. 2025: 80 accessions, of which 63 had reads we could download (the other 17 are not in the table
and are not failures). Each tool ran once per accession. "Truth" is the cohort's own published chloroplast assembly,
**not an independent gold standard**; this was a post-hoc comparison. Metrics: a single circle, length against the
published sequence, k-mer containment of the graph, time, peak memory.

| Tool | Ran | Success | Single circle | Exact length | Within 10 bp | Graph contains published | Published contains graph | Median time | Median peak memory |
|---|---|---|---|---|---|---|---|---|---|
| **ovasm** | 63 | 63 | 63 | 61 | 63 | 0.99829 | 1.00000 | 2 s | 58 MB |
| Oatk | 63 | 63 | 63 | 56 | 63 | 1.00000 | 1.00000 | 87 s | 1,093 MB |
| HiMT | 63 | 0 | – | – | – | – | – | 30 s | 297 MB |
| PMAT | 63 | 62 | 58 | 11 | 58 | 0.99690 | 1.00000 | 154 s | 1,129 MB |

- **HiMT** is a mitochondrial assembler: all 63 runs ended with "no plastid path 1" because it did not produce the
  chloroplast output we asked for. That says nothing about its accuracy, and its time and memory are not comparable.
- ovasm first had 2 failures (zero molecules at k = 1001: the graph lacked one stretch). Trying a smaller k fixes both; this
  rule is now built into `ovasm run`. Two ovasm genomes differ from the published length by 1 bp; Oatk has 7 such genomes.
- PMAT gave the exact length for only 11 genomes; the others differ by a few bp or more.

## 3. Blind tests on new species (ovasm only)

Each round: species chosen by a rule that was written down before any reads were fetched; protocol, seeds, version and
thresholds frozen and committed before ovasm ran; the first 200,000 HiFi reads of one run per species; the
mitochondrion and the chloroplast of each species count as one task each. A task passes only if **all** thresholds
hold: alignment identity at least 0.9999, reference coverage at least 0.999, unique circular 101-mers at least 0.999 in
both directions, total length within 0.1%, no unresolved component. The truth is the published assembly.

| Round | Species | Strict pass | Content identical |
|---|---|---|---|
| 1 | 3 | 2/6 | |
| 2 | 6 | 3/12 | |
| 3 | 6 | 6/12 | 8/12 |
| 4 | 6 | 8/12 | 8/12 |
| 5 | 6 | 7/12 | |

The other tools were not scored under these thresholds, so these rounds are not a head-to-head comparison. Fixes made
after looking at a round raise the replays of earlier rounds (round 1 4/6, round 2 5/12, round 3 7/12, round 4 10/12),
but a replay is not a blind test. What goes wrong, from the failed tasks: the seeds do not reach a distant species
(too few reads recruited); a graph with a missing stretch gives no molecule; a mitochondrion in many chromosomes is
split; a plastid may lack one copy of the inverted repeat when few reads span it.

## 4. Time and memory of ovasm

Eight threads. The times were measured on a busy shared server, so read them as upper bounds.

| Data | Step | Time | Peak memory |
|---|---|---|---|
| Col-0 HiFi (11 GB gzip) | recruitment down to 150x | 5.7 min | 229 MB |
| | graph, evidence, unfolding | under 1 s | under 170 MB |
| | seed-free `discover` | 22 min | 6.9 GB |
| | `panel` | 2.5 min | 267 MB |
| Nipponbare ONT (77 GB gzip) | recruitment | 26.6 min | 117 MB |
| | self-correction | 60 s | 1.06 GB |
| Nipponbare Illumina (13.4 GB gzip) | recruitment with corrected long reads as seeds | 8.1 min | 750 MB |
| | hybrid correction | 117 s | 2.34 GB |
| | dense graph at k = 127 | 30 s | 1.1 GB |
| 63 chloroplast cohort, recruited reads | graph to unfolding, median | 2 s | 58 MB |

## 5. Platforms

| | ovasm | Oatk | HiMT | PMAT |
|---|---|---|---|---|
| How it is installed | one program built with Rust | conda environment | conda environment | container |
| Where we ran it | Linux and Windows | Linux | Linux | Linux |

On Windows ovasm builds in 93 s (17 MB), its 141 tests pass, and a full run on example reads takes 5 s. macOS has not
been tested.

## Limits

- **Not shown to be better across species** (section 3); the two head-to-head comparisons use data we had already seen.
- The Col-0 seed was Col-0's own genome; the chloroplast "truth" is the cohort's own assembly.
- HiMT's chloroplast result is a mismatch of outputs, not of quality.
- Times are upper bounds from a busy server; memory figures are peak resident memory.
