# ovasm

**Assemble plant mitochondrial and chloroplast genomes from sequencing reads — and get the evidence, not just one sequence.**

[English](Home) | [简体中文](zh-Home)

ovasm is one small program. You give it whole-genome reads (HiFi, ONT, CLR or Illumina); it picks out the organelle
reads, builds an assembly graph, counts the reads that support every junction, and unfolds representative molecules.
It says so when the reads cannot tell the structures apart. It ships with a land-plant seed library, so no reference
file is needed. It is part of [OrganelleVerse](https://github.com/forageseed/organelleverse).

![ovasm workflow](https://raw.githubusercontent.com/forageseed/ovasm/main/docs/workflow.svg)

## Start here

| I want to... | Page |
|---|---|
| install it on Linux, macOS or Windows and put it on my `PATH` | [Installation](Installation) |
| assemble my first genome | [Quick start](Quick-start) |
| understand every output file | [Outputs](Outputs) |
| know which seeds it uses, or use my own | [Seed library](Seed-library) |
| assemble without any reference | [Seed-free mode](Seed-free-mode) |
| see how it compares with Oatk, HiMT and PMAT | [Benchmarks](Benchmarks) |
| fix a problem | [FAQ](FAQ) |

## In one minute

```bash
git clone https://github.com/forageseed/ovasm.git && cd ovasm
cargo install --path .
ovasm run --reads sample.hifi.fastq.gz --organelle both --out out/ --threads 8
```

Read `out/mitochondrion/summary.json` and `out/plastid/summary.json` before you trust a result.
