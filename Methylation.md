# Methylation & Epigenetic NUMT/NUPT Separation

[English](Methylation) | [简体中文](zh-Methylation)

OVASM includes a pure-Rust parallel BGZF/BAM and SAMtags §1.7 `MM`/`ML` decoder that profiles `CG`, `CHG`, `CHH` 5mC and `6mA` modifications directly from unaligned or aligned PacBio HiFi and ONT Dorado `modBAM`s, without `htslib` or re-reading the BAM file across recruitment and profiling passes.

## Integrated Assembly + Filtering

```sh
# 1. Auto-dispatch on modBAM (profiles & filters automatically unless --no-methylation)
ovasm run auto -i sample.hifi.mod.bam -G all -t 16 -o auto_meth

# 2. Explicit HiFi modBAM run with strict per-read CpG cutoff
ovasm run hifi -i sample.hifi.mod.bam -G all --methylation --max-read-methylation 0.40 -t 16 -o hifi_meth

# 3. ONT Dorado modBAM run
ovasm run ont --reads sample.ont.mod.bam --organelle both \
  --methylation --max-read-methylation 0.40 --threads 16 --out ont_meth

# 4. Pair FASTQ reads with modBAM modification tags
ovasm run hifi -i reads.hifi.fq.gz --methylation --methylation-bam reads.mod.bam -G all -t 16 -o paired_meth
```

## Standalone Profiling (`check methylation`)

Profile per-site and per-segment base modifications on an existing FASTA/GFA without reassembling:

```sh
ovasm check methylation \
  --target result/mitochondrion/molecules.fasta \
  --gfa result/mitochondrion/organelle.gfa \
  -b sample.mod.bam -x landplants -t 16 -o meth_out
```

Colinear circular-wrap 31-mer placement keeps 100% of CpG sites across inverted repeats and multi-copy mitochondrial repeats where linear `MAPQ` aligners drop coverage.

## Outputs

- `methylation.bed`: per-site `CG`, `CHG`, `CHH`, and `6mA` methylation tracks
- `reads.methylation.tsv`: per-read CpG methylation ratio, flanking overhang, and NUMT/NUPT admission decision
- `methylation.json`: organelle summary and adaptive threshold parameters
- Annotated `organelle.gfa`: `MC:f:`, `MP:i:`, `MD:f:`, `MA:f:` tags on segments
