# Seed library

[English](Seed-library) | [简体中文](zh-Seed-library)

**Are the built-in seeds compiled into `ovasm`?** Yes. Every built-in seed library, protein panel, NCBI organelle genetic-code table, nuclear rDNA decoy filter, and the unified `.ovseed` pack is embedded into the binary at compile time (`include_bytes!` / `include_str!`), so `ovasm` requires **zero external database downloads**.

## Compiled-In Resources (`v1.2.1`)

| Lineage / Resource | Compiled Contents | Embedded Source Path |
|---|---|---|
| `landplants` (`-x plant` / `0`) | **16 mitochondria** (7.0 Mb) + **44 plastids** (6.4 Mb) | `seeddb/landplants.{mitochondrion,plastid}.fasta` |
| `metazoa` (`-x animal` / `1`) | **32 RefSeq animal mitochondria** (sponge to vertebrate) + **551 core proteins** (code 5) | `seeddb/metazoa.mitochondrion.fasta`, `data/metazoa_mito_proteins.faa` |
| `fungi` (`-x fungi` / `2`) | **19 RefSeq fungal mitochondria** (*Blastocladiomycota* to *Basidiomycota*) + **696 core proteins** (code 4) | `seeddb/fungi.mitochondrion.fasta`, `data/fungi_mito_proteins.faa` |
| Plant protein panel | Core mitochondrial & plastid conserved proteins | `data/organelle_proteins.faa` |
| Multi-kingdom `.ovseed` | Unified eukaryotic organelle motifs, protein profiles & bacterial decoys | `seeddb/full-eukaryota.ovseed` |
| Nuclear rDNA & codes | Nuclear rDNA filter (`data/nuclear_rdna.fa`) + NCBI genetic codes | `data/ncbi-organelle-genetic-codes.tsv` |

On HiFi whole-genome libraries, OVASM also extracts **sample-native protein seeds** (`-P`, default) directly from the sample's reads before falling back to the compiled-in seed sequences for any organelle that lacked a called cluster.

## Using Custom Seeds (`-S` / `--seeds`)

Supplying `-S` / `--seeds` replaces the compiled-in seed library for the specified organelle only:

```sh
# HiFi / short / auto
ovasm run hifi -i sample.hifi.fq.gz -G all -S mt=mt_relative.fa -S pt=pt_relative.fa -o out/

# Single-organelle target with bare FASTA path
ovasm run hifi -i sample.hifi.fq.gz -G pt -S my_plastid_seed.fa -o pt_out/

# ONT / Hybrid (long flag --seeds)
ovasm run ont --reads sample.ont.fq.gz --organelle both \
  --seeds mitochondrion=mt.fa --seeds plastid=pt.fa --out ont_out/
```

Repeat `-S` / `--seeds` to supply multiple FASTA files. Passing `-S` on `run auto` bypasses `.ovseed` lineage inference and uses your seeds directly.
