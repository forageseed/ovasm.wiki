# 快速上手

[English](Quick-start) | [简体中文](zh-Quick-start)

先安装 ovasm（[安装](zh-Installation)），并确认 `ovasm --version` 能用。

## 1. 用 HiFi 数据同时组装两个细胞器

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --out out/ --threads 8
```

- `--reads` 接受 FASTQ 或 FASTA，可以是 gzip 压缩的；有多个文件就重复写。
- `--organelle` 可以是 `mitochondrion`、`plastid` 或 `both`。`both` 只读一遍原始数据，把两个细胞器分别组装到
  `out/mitochondrion/` 和 `out/plastid/`；只拼一个细胞器时，文件直接写进 `out/`。
- 不需要 `--seeds`：ovasm 会用内置的[种子库](zh-Seed-library)，并把用到的种子写到 `out/seeds/`。

日志最后每个细胞器一行，比如：

```
[ovasm] run: mitochondrion: 1 representative molecules; supported links 8/8; decisive=true
[ovasm] run: plastid: 1 representative molecules; supported links 4/4; decisive=false
```

## 2. 用之前先检查结果

打开每个细胞器文件夹里的 `summary.json`：

| 字段 | 说明 |
|---|---|
| `k_accepted` | `true`：所选 k 下的图能被分子解释。`false`：没有哪个 k 够好，保留的是最接近的一次，请谨慎对待结果 |
| `decisive` | `true`：reads 能确定唯一的结构。`false`：有多种结构同样符合 reads（植物线粒体很常见，不是错误） |
| `lengths`、`circular` | 每个分子的长度，以及是否闭合成环 |
| `links` | 图里的连接数 |

`molecules.fasta` 是代表分子。每个文件的详细说明见[输出文件](zh-Outputs)。

## 3. 其他类型的数据

```bash
# Illumina：稠密图，k 由读长决定。每个 reads 文件都用 --reads 给出。
ovasm run --reads r1.fastq.gz --reads r2.fastq.gz --read-type sr --organelle both --out out/

# 已经属于该细胞器的 reads（比如来自 `ovasm recruit`）
ovasm run --reads organelle.fastq --read-set target --organelle mitochondrion --out out/
```

含噪长读长（ONT、CLR）要先用 `ovasm correct` 纠错，见 `ovasm correct --help`。

## 4. 用自己的种子

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both \
  --seeds mitochondrion=mt_reference.fasta --seeds plastid=pt_reference.fasta --out out/
```

近缘物种的基因组比远缘的能招到更多 reads。没给的那个细胞器仍然用内置库。详见[种子库](zh-Seed-library)；
完全不用种子见[无种子模式](zh-Seed-free-mode)。

## 5. 连接点有多可靠？（`--mode standard`）

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --mode standard --out out/
```

`standard` 还会对招募到的 reads 做降采样重复组装，并报告每个连接点被多少比例的重复复现
（`summary.json`、`replicates/junctions.tsv`）。它需要约 60 倍的细胞器深度；不够时会退回 `fast` 并说明。

## 6. 把多个样本合并成泛基因组图

给每次运行一个样本名，再合并它们的 OV-GFA 图：

```bash
ovasm run --reads a.fastq.gz --organelle mitochondrion --sample sampleA --out runA/
ovasm run --reads b.fastq.gz --organelle mitochondrion --sample sampleB --out runB/
ovasm pan --gfa runA/organelle.gfa --gfa runB/organelle.gfa --out pan.gfa --out-json pan.json
```

样本多的时候，把路径写进文件，一行一个，用 `--gfa-list paths.txt`。
