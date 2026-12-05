# 甲基化与 NUMT/NUPT 表观分离

[English](Methylation) | [简体中文](zh-Methylation)

OVASM 内置纯 Rust 并行 BGZF/BAM 与 SAMtags §1.7 `MM`/`ML` 标签解码器，直接从原生 PacBio HiFi 或 ONT Dorado `modBAM` 中计算 `CG`、`CHG`、`CHH` 5mC 与 `6mA` 修饰水平，并在招募与组装阶段剔除高甲基化的核插入片段（NUMT/NUPT）。招募与甲基化注释共享同一轮原生 BAM 缓存，无需对输入 BAM 重复解码。

## 在组装流程中启用甲基化过滤

```sh
# 1. 自动入口检测到 modBAM 时默认启用（可用 --no-methylation 关闭）
ovasm run auto -i sample.hifi.mod.bam -G all -t 16 -o auto_meth

# 2. HiFi modBAM 并显式设置 CpG 5mC 比例上限 0.40
ovasm run hifi -i sample.hifi.mod.bam -G all --methylation --max-read-methylation 0.40 -t 16 -o hifi_meth

# 3. ONT Dorado modBAM
ovasm run ont --reads sample.ont.mod.bam --organelle both \
  --methylation --max-read-methylation 0.40 --threads 16 --out ont_meth

# 4. FASTQ 主输入搭配独立 modBAM 文件
ovasm run hifi -i reads.hifi.fq.gz --methylation --methylation-bam reads.mod.bam -G all -t 16 -o paired_meth
```

## 对已有组装单独注释（`check methylation`）

```sh
ovasm check methylation \
  --target result/mitochondrion/molecules.fasta \
  --gfa result/mitochondrion/organelle.gfa \
  -b sample.mod.bam -x landplants -t 16 -o meth_out
```

对称保重复与环状边界回绕的 31-mer 共线定位可在叶绿体反向重复区（IR）和线粒体大重复区保留 100% 位点覆盖，避免线性比对器因 `MAPQ = 0` 丢失位点。

## 产物说明

- `methylation.bed`：逐位点 `CG`/`CHG`/`CHH` 5mC 与 `6mA` 修饰表
- `reads.methylation.tsv`：逐条读段 CpG 修饰比例、边界 overhang 与过滤判定记录
- `methylation.json`：细胞器整体修饰统计及自适应门控阈值
- 注释版 `organelle.gfa`：在片段行追加 `MC:f:`、`MP:i:`、`MD:f:`、`MA:f:` 标签
