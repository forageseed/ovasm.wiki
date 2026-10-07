# Seed library

[English](Seed-library) | [简体中文](zh-Seed-library)

ovasm finds the organelle reads in a whole-genome data set by matching them to **seed** genomes. A built-in library
of land-plant organelle genomes is compiled into the program, so `ovasm run` works without any reference file.

- **Version `v20261007`**: 16 mitochondrial genomes (7.0 Mb) and 44 plastid genomes (6.4 Mb), all complete RefSeq (or
  GenBank) records. The files are in the repository's `seeddb/` folder, with a `manifest.json` that lists every record.
- **What a run does with it.** An organelle without `--seeds` takes the library; the seeds are written to
  `<out>/seeds/` so the run records exactly what it used. Seeds you give for one organelle replace the library for that
  organelle only. Both organelles are always seeded (each then claims its own reads); `--single-seed` leaves the other one
  unseeded, which is not advised.
- **Arabidopsis thaliana is in the library** (NC_037304.1 and NC_000932.1). A run on Arabidopsis is therefore seeded with
  its own genome and is not a blind test. *Oryza sativa* and *Salvia miltiorrhiza* are still left out, so that runs on
  them stay independent.
- **Coverage is thin by design**: a handful of species per lineage. A distant species can recruit few reads (a
  mitochondrion of an unrepresented lineage may recruit almost nothing). Give a closer genome with `--seeds`, or use
  [seed-free mode](Seed-free-mode). There are no fern or lycophyte mitochondria in the library; ferns and lycophytes
  are present among the plastids.

## Use your own seeds

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both \
  --seeds mitochondrion=mt_close_relative.fasta --seeds plastid=pt_close_relative.fasta --out out/
```

Repeat `--seeds` to give several files. With `--organelle mitochondrion` or `plastid` a bare path seeds that organelle:
`--seeds mt.fasta`. A single close relative is better than the whole library for recruitment; when you use one, you can
also cap the depth with `--recruit-depth 150`. Leave it unset for the multi-species library.

## What is in the library

**Mitochondrion (16)**

| Accession | Species |
|---|---|
| NC_015099.1 | *Beta vulgaris* subsp. *maritima* |
| NC_008285.1 | *Brassica napus* |
| NC_010303.1 | *Cycas taitungensis* |
| NC_027976.1 | *Ginkgo biloba* |
| NC_020455.1 | *Glycine max* |
| NC_023337.1 | *Helianthus annuus* |
| NC_021152.1 | *Liriodendron tulipifera* |
| NC_037508.1 | *Marchantia polymorpha* subsp. *ruderalis* |
| NC_006581.1 | *Nicotiana tabacum* |
| NC_037468.1 | *Nymphaea colorata* |
| NC_007945.1 | *Physcomitrium patens* |
| NC_028096.1 | *Populus tremula* |
| NC_036024.1 | *Triticum aestivum* |
| NC_012119.1 | *Vitis vinifera* |
| NC_008332.1 | *Zea mays* subsp. *parviglumis* |
| NC_037304.1 | *Arabidopsis thaliana* |

**Plastid (44)**: *Alsophila spinulosa*, *Amborella trichopoda*, *Angiopteris evecta*, *Cedrus deodara*, *Citrus sinensis*,
*Cryptomeria japonica*, *Cucumis sativus*, *Cycas taitungensis*, *Daucus carota*, *Ephedra equisetina*, *Equisetum arvense*,
*Eucalyptus globulus*, *Ginkgo biloba*, *Glycine max*, *Gnetum parvifolium*, *Gossypium hirsutum*, *Helianthus annuus*,
*Hordeum vulgare*, *Huperzia lucidula*, *Isoetes flaccida*, *Lactuca sativa*, *Lygodium japonicum*, *Marchantia paleacea*,
*Medicago truncatula*, *Myriopteris lindheimeri*, *Nicotiana tabacum*, *Nymphaea alba*, *Ophioglossum californicum*,
*Panax ginseng*, *Physcomitrium patens*, *Pinus thunbergii*, *Populus trichocarpa*, *Prunus persica*, *Psilotum nudum*,
*Sorghum bicolor*, *Spinacia oleracea*, *Taxus mairei*, *Theobroma cacao*, *Triticum aestivum*, *Vitis vinifera*,
*Welwitschia mirabilis*, *Zamia furfuracea*, *Zea mays*, *Arabidopsis thaliana* (NC_000932.1). Accessions are in
`seeddb/manifest.json`.
