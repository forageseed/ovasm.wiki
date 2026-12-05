# 物种泛图与短读段群体重建

[English](Pangenome) | [简体中文](zh-Pangenome)

`ovasm pan` 支持多品系细胞器组装图无损合并（`pan merge`）、基于经验贝叶斯与泊松片段跨度证伪的 Illumina 短读段个体重建（`pan reconstruct`）以及千样本级别群体遗传汇总（`pan cohort`）。

## 1. 构建物种细胞器泛图（`pan merge`）

准备两列制表符分隔表 `panel_samples.tsv`（样本名与 `ovasm run` 目录或 `organelle.gfa` 路径）：

```text
ACC_001	assemblies/ACC_001
ACC_002	assemblies/ACC_002
```

一条命令同时合并双细胞器泛图，或单独指定单细胞器合并：

```sh
ovasm pan merge -s panel_samples.tsv -G all -o pan

# 仅合并线粒体 GFA 列表：
ovasm pan merge -s mt_gfas.tsv -o pan/pan.mitochondrion.gfa
```

亦支持通过 `ovasm pan import` 与 `ovasm pan build` 导入外部 PGGB/minigraph 泛图。

## 2. 二代短读段个体重建（`pan reconstruct`）

同时传入线粒体与叶绿体泛图，严格分流输出仅由读段决定的序列（`<organelle>.reads.fasta`）与面板辅助序列（`<organelle>.fasta`）：

```sh
ovasm pan reconstruct \
  --reads wgs_R1.fq.gz --reads wgs_R2.fq.gz \
  --reference mitochondrion=pan/pan.mitochondrion.gfa \
  --reference plastid=pan/pan.plastid.gfa \
  --sample ACC_001 --threads 8 --out recon/ACC_001
```

常用参数：
- `--reads`：全基因组双端短读段（或用 `--target-reads` 复用已招募读段）；
- `--target-depth`：可选招募深度上限系数；
- `--no-frontier`：跳过样本特有非面板区段的 WGS k-mer 边界拓展；
- `--frontier-memory-gib`：边界拓展 k-mer 计数表内存上限（2 的幂，默认 `4` GiB）。

## 3. 群体汇总（`pan cohort`）

准备 `cohort_samples.tsv`（`样本名<TAB>重建输出目录`）：

```sh
ovasm pan cohort --samples cohort_samples.tsv --out cohort_out
```

结果在 `cohort_out/<organelle>/` 下输出：`cohort.gfa`、`presence.tsv`、`presence.calls.tsv`、`genotypes.tsv`、`genotypes.vcf`、`junctions.tsv`、`nearest.tsv` 及顶层 `cohort.json`。
