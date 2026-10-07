# FAQ

[English](FAQ) | [简体中文](zh-FAQ)

## Do I need a reference genome?

No. ovasm has a built-in [seed library](Seed-library) and uses it when you give no `--seeds`. A close relative's genome
usually recruits more reads, so give one when you have it. With nothing close at all, try
[seed-free mode](Seed-free-mode).

## Which reads can I use?

Whole-genome reads: PacBio HiFi (the default), ONT and CLR (corrected first with `ovasm correct`), and Illumina
(`--read-type sr`). Seed-free mode is HiFi only. Reads that already belong to one organelle go in with
`--read-set target`.

## What does `decisive=false` mean? Is something wrong?

No. Plant mitochondria usually exist in several arrangements at once, and the reads often fit more than one equally
well. ovasm gives you one representative and says so. `evidence.json` shows how well each junction is supported.

## `k_accepted` is `false`. What now?

No k produced molecules that explain at least half of the graph, so ovasm kept the closest attempt. Treat the result
with care: try a closer seed (`--seeds`), check `k_tried` in `summary.json`, or look at the graph in `assembly.gfa`
(for example with Bandage).

## I got several molecules, but the genome should be one circle.

Usually a gap in the recruited reads: the seeds were too distant, or the depth is too low. Try a closer seed or
`--recruit both`. `molecules.partial.fasta` (if present) holds read-connected paths that no molecule explains; they are
not molecules.

## ovasm stopped with "fewer than 100 kb recruited".

Very few reads matched the seeds. The species is probably too far from the library: give a close relative with
`--seeds`, or try `--recruit discover` / `--recruit both`.

## Does it work on Windows and macOS?

It builds and runs on Windows (tested). macOS has not been tested; the Rust build is the standard one, so it should
work, but we cannot promise it. See [Installation](Installation).

## How much memory and time does it need?

For HiFi data a run takes minutes after one pass over the raw reads and uses a few hundred MB. The heavy steps are
seed-free `discover` (6.9 GB on an 11 GB data set) and hybrid correction of ONT reads (2.3 GB). Details:
[Benchmarks](Benchmarks).

## Can I use it from Python?

Through [OrganelleVerse](https://github.com/forageseed/organelleverse):
`ov.assembly.assemble(data, organelle="mitochondrion", method="ovasm")`. Put `ovasm` on your `PATH` or set
`ORG_VERSE_OVASM_BIN` ([Installation](Installation)).

## Is it better than Oatk or HiMT?

We have not shown that across species. On the two comparisons we ran with the same scoring (the Col-0 mitochondrion and
63 chloroplast genomes) ovasm returned the complete circle, was faster, and used less memory; Oatk found one more
junction on Col-0 (8/8 against 7/8), and both succeeded on all 63 chloroplasts. Those use data we had already seen, and in
the blind tests on new species ovasm passed 8 and 7 of 12 tasks in the last two rounds, with no head-to-head scoring of
the other tools. See [Benchmarks](Benchmarks) and treat results on a new species as something to check.

## How do I cite it?

There is no paper yet. Please cite the repository and the version (`ovasm --version`).
