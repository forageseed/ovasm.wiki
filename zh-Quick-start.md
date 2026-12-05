# 快速上手

[English](Quick-start) | [简体中文](zh-Quick-start)

## 1. 全自动识别入口（`run auto`）

不确定文库平台或宿主谱系时，优先使用 `run auto`。它会采样有界前缀识别测序技术、`modBAM` 标签与真核类群后自动路由：

```sh
ovasm run auto -i sample.fastq.gz -G all -t 16 -o result

# 长短读段混合样本
ovasm run auto --long sample.ont.fq.gz --short r1.fq.gz r2.fq.gz -G all -t 16 -o hybrid_out
```

决策依据和实际调度参数保存在 `result/auto-dispatch.json`。

## 2. PacBio HiFi 组装（`run hifi`）

```sh
# 陆生植物：一次招募同时组装线粒体与叶绿体（默认 -x landplants）
ovasm run hifi -i reads.hifi.fq.gz -G all -t 16 -o plant_out

# 动物线粒体（-G 默认为 mitochondrion；兼容 -x 1）
ovasm run hifi -i reads.hifi.fq.gz -x animal -t 16 -o animal_mt

# 真菌线粒体（-x fungi 或 -x 2）
ovasm run hifi -i reads.hifi.fq.gz -x fungi -t 16 -o fungi_mt

# 藻类、原生生物或指定自有参考种子
ovasm run hifi -i reads.hifi.fq.gz -G all -S mt=algae_mt.fa -S pt=algae_pt.fa -t 16 -o algae_out

# 混池或异质性长读段单倍型分相
ovasm run hifi -i pooled.hifi.fq.gz -G pt --resolve-pooled-haplotypes -t 16 -o pooled_pt
```

> 提示：对于 >50 GB 的大型 HiFi 文库，使用 `bgzip` 压缩可读入多线程并行解压；普通单成员 `.gz` 首轮仍受单流解压速率限制。

## 3. ONT、长短混合与 Illumina 短读段

```sh
# ONT R10.4 Simplex / R9 / CLR（--chemistry auto 对 R10 FASTQ 自动启用相位重叠纠错）
ovasm run ont --reads sample.ont.fq.gz --organelle both --threads 16 --out ont_out

# ONT 长读段 + Illumina 双端短读段混合组装
ovasm run hybrid --long sample.ont.fq.gz --short r1.fq.gz --short r2.fq.gz \
  --organelle both --threads 16 --out hybrid_out

# Illumina 双端短读段
ovasm run short -i r1.fq.gz r2.fq.gz -G all -t 16 -o short_out
```

## 4. 下一步阅读

- [参数手册](zh-Parameters)：所有参数含义、短/长选项差异与内存磁盘缓存控制。
- [输出文件](zh-Outputs)：`result.json`、`molecules.fasta`、`organelle.gfa` 与中间文件清理规则。
- [甲基化与 NUMT 过滤](zh-Methylation) 与 [物种泛图](zh-Pangenome)。
