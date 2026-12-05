# Quick start

[English](Quick-start) | [简体中文](zh-Quick-start)

## 1. Automatic Dispatch (`run auto`)

Let OVASM detect the sequencing platform (`hifi`, `ont`, `hybrid`, `short`), BAM `MM`/`ML` modification tags, and eukaryotic lineage automatically from a bounded input prefix:

```sh
ovasm run auto -i sample.fastq.gz -G all -t 16 -o result

# Hybrid long + short input
ovasm run auto --long sample.ont.fq.gz --short r1.fq.gz r2.fq.gz -G all -t 16 -o hybrid_out
```

Inspect `result/auto-dispatch.json` to see the inferred platform, `.ovseed` scores, and exact dispatched command.

## 2. PacBio HiFi (`run hifi`)

```sh
# Land plants: mitochondrion + plastid in one pass (default -x landplants)
ovasm run hifi -i reads.hifi.fq.gz -G all -t 16 -o plant_out

# Animal mitochondrion (-G defaults to mitochondrion; -x 1 also works)
ovasm run hifi -i reads.hifi.fq.gz -x animal -t 16 -o animal_mt

# Fungal mitochondrion (-x fungi or -x 2)
ovasm run hifi -i reads.hifi.fq.gz -x fungi -t 16 -o fungi_mt

# Algae or custom organelle seeds
ovasm run hifi -i reads.hifi.fq.gz -G all -S mt=algae_mt.fa -S pt=algae_pt.fa -t 16 -o algae_out

# Pooled / heteroplasmic sample haplotype phasing
ovasm run hifi -i pooled.hifi.fq.gz -G pt --resolve-pooled-haplotypes -t 16 -o pooled_pt
```

> Tip: For huge HiFi libraries (>50 GB), compressing reads with `bgzip` enables multi-threaded BGZF decompression in `ovasm` (`run hifi`).

## 3. ONT, Hybrid & Illumina Short Reads

```sh
# ONT R10.4 Simplex / R9 / CLR (--chemistry auto enables phased overlap EC on R10 FASTQ)
ovasm run ont --reads sample.ont.fq.gz --organelle both --threads 16 --out ont_out

# Hybrid ONT + Illumina paired-end
ovasm run hybrid --long sample.ont.fq.gz --short r1.fq.gz --short r2.fq.gz \
  --organelle both --threads 16 --out hybrid_out

# Illumina paired-end short reads
ovasm run short -i r1.fq.gz r2.fq.gz -G all -t 16 -o short_out
```

## 4. Next Steps

- Check [Parameters](Parameters) for every flag (including `-g` genome size, `--nuclear-depth`, `--ram-cache-gb`, `--mode standard`).
- Check [Outputs](Outputs) for `result.json`, `molecules.fasta`, `organelle.gfa`, and cleanup behavior.
- See [Methylation](Methylation) for native `modBAM` runs and [Pangenome](Pangenome) for `pan merge` / `reconstruct` / `cohort`.
