# 无种子模式

[English](Seed-free-mode) | [简体中文](zh-Seed-free-mode)

默认情况下，ovasm 用种子（内置[种子库](zh-Seed-library)或你自己的）来招募细胞器 reads。**无种子模式**完全不需要种子。
当库里没有和你的物种接近的基因组、你又没有合适的参考时用它，或者拿它来交叉验证有种子的结果。
它需要来自全基因组文库的 **HiFi** 数据。

## 原理

细胞器基因组的测序深度远高于核基因组（核的深度峰在 10–20 倍，细胞器是几百到几万倍），所以可以只靠深度把细胞器 reads
分出来。三步，都不需要参考序列：

1. **按深度找**（`ovasm discover`）。对 reads 抽样建 k-mer 草图，估计核基因组的深度峰，把 k-mer 深度远高于它
   （核峰的三倍）的 reads 收集起来，按深度分成**深度簇**；每个簇是一个候选的细胞器基因组。
2. **判断每个簇是哪个细胞器**（`ovasm panel`）。把簇里的 reads 和一组保守的线粒体、叶绿体蛋白比对，
   按它编码了多少种基因，把簇判为 `mitochondrion`、`plastid`、`mixed` 或 `none`。
3. **去掉核序列**（`ovasm components`）。核里的高拷贝序列可能和细胞器一样深，会混进簇里。组装之后，图里每个连通部分按长度、
   深度和保守基因决定留下还是删掉；`components.json` 记录每个决定和原因。

## 运行

```bash
ovasm run --reads sample.hifi.fastq.gz --organelle both --recruit discover --out out/ --threads 8
```

`--recruit` 有三个取值：

| 取值 | reads 来自 | 什么时候用 |
|---|---|---|
| `seeds`（默认） | 种子：内置库或你的 `--seeds` | 库或你的参考和这个物种比较近 |
| `discover` | 被判为目标细胞器的深度簇 | 没有任何接近的序列可以当种子 |
| `both` | 种子招来的 reads 加上被判为目标的深度簇（每条 read 只算一次） | 想交叉验证，或种子招到的太少 |

想自己查看每个阶段：

```bash
ovasm discover --reads sample.hifi.fastq.gz --out discover --threads 8
ovasm panel --reads discover/cluster1.fastq --reads discover/cluster2.fastq --out-json discover/identify.json
ovasm components --gfa assembly.gfa --organelle mitochondrion --out assembly.filtered.gfa --out-json components.json
```

## 用之前先看输出

| 文件 | 看什么 |
|---|---|
| `discover/discover.json` | 每个簇的 reads 数、估计深度、文件 |
| `discover/identify.json` | 每个簇的判定和背后的基因计数。`mixed` 的簇不能直接用；很小的 `none` 簇通常是噪声 |
| `components.json` | 图的哪些部分被留下或删掉，以及原因 |
| `summary.json` | `k_accepted`、`decisive`、分子长度 |

日志长什么样（模拟 reads：368 kb 的线粒体 40 倍、154 kb 的叶绿体 150 倍、再加 8 倍的随机“核”序列，所以只用来展示输出的样子）：

```
sketch: ... nuclear peak 7x, organelle threshold 21x (sketch depth)
cluster1: ~215x (1930 reads) ... mitochondrion 1 genes, plastid 62 genes  -> plastid
cluster2:  ~83x (58 reads)   ... mitochondrion 4 genes, plastid 1 genes   -> none
cluster3:  ~41x (1168 reads) ... mitochondrion 34 genes, plastid 4 genes  -> mitochondrion
run: 1 cluster(s) hold the mitochondrion: 1168 reads
run: 1 cluster(s) hold the plastid: 1930 reads
```

## 一个真实例子：拟南芥 Col-0（HiFi，11 GB）

`discover` 取样 3.0 Gbp；核基因组深度峰 17 倍，细胞器阈值 51 倍。找到两个簇：

| 簇 | reads | 深度 | `panel` 的判断 |
|---|---|---|---|
| `cluster1` | 197,073 | 约 28,000 倍 | plastid（64 个叶绿体基因，14 个线粒体基因） |
| `cluster2` | 19,934 | 约 810 倍 | mitochondrion（35 个线粒体基因，14 个叶绿体基因） |

组装 `cluster2` 得到一个 367,808 bp 的环，和有种子的结果同一水平（金标准的 101-mer 有 99.986% 在结果里，
反过来是 99.973%）。代价：`discover` 在繁忙的服务器上用了 22 分钟，**峰值内存 6.9 GB**（所有步骤里最多：
12 GB 的笔记本放得下，但不要和别的大任务同时跑）；`panel` 用了 2.5 分钟、267 MB；组装只要几秒。

## 什么时候会失败

1. **细胞器不够突出。** 细胞器深度低，或者核基因组里高拷贝重复序列很多，就找不到 reads 编码保守蛋白的簇。
   ovasm 会报错并说明，比如 `ovasm found no depth cluster whose reads encode the conserved mitochondrion proteins`。
   这时改用种子。
2. **两个细胞器深度相同**会落进同一个簇，判为 `mixed`，不能直接用；请用种子。
3. **核高拷贝序列混进来。** 分量过滤能去掉大部分，但它的阈值是在已知真值的数据上定的，没有经过盲测。
   没有保守基因、深度又低于参考一半的真小环也会被删，所以请看 `components.json`。
4. **它并不比种子更可靠。** 在我们的跨物种测试里，无种子路线通过的基因组不比有种子的多。有近缘参考时请优先用种子。
5. 只支持 HiFi：不支持 ONT、CLR 和 Illumina。
