# OVASM Wiki

**Evidence-stratified organelle genome assembly, base-modification profiling, and species pan-genome reconstruction across eukaryotes.**

[English](Home) | [简体中文](zh-Home)

OVASM ships as a single self-contained Rust executable with zero external runtime dependencies. **All built-in seed genomes, protein panels, `.ovseed` packs, and nuclear rDNA filters are compiled directly into the binary**, so it runs offline out of the box across Linux, macOS, Windows, Docker, Apptainer, and Conda environments.

![How OVASM works](https://raw.githubusercontent.com/forageseed/ovasm/main/docs/figures/fig1_ovasm_architecture.png)

## Navigation

| Topic | Page |
|---|---|
| Install via direct binary, Docker, Apptainer `.sif`, Conda, or source | [Installation](Installation) |
| Copy-paste recipes for `run auto`, HiFi, ONT, hybrid, Illumina, modBAM, and `pan` | [Quick start](Quick-start) |
| Verified CLI flags, lineage codes, caching, and module reference | [Parameters](Parameters) |
| Understand `result.json`, `molecules.fasta`, `organelle.gfa`, and `evidence.json` | [Outputs](Outputs) |
| Compiled-in plant/animal/fungal seed libraries, `.ovseed`, and custom `-S` | [Seed library](Seed-library) |
| Sample-native protein self-seeding (`-P`) and seed-free discovery | [Seed-free mode](Seed-free-mode) |
| Single-pass `modBAM` decoding and epigenetic NUMT/NUPT filtering | [Methylation](Methylation) |
| Merge `organelle.gfa` panels and reconstruct cohorts from short reads | [Pangenome](Pangenome) |
| Common questions (`decisive=false`, `k_accepted=false`, BGZF speed, cleanup) | [FAQ](FAQ) |
