# 常见问题

[English](FAQ) | [简体中文](zh-FAQ)

## 需要参考基因组吗？

不需要。ovasm 有内置的[种子库](zh-Seed-library)，没给 `--seeds` 时就用它。近缘物种的基因组通常能招到更多 reads，
有的话就给一个。完全没有接近的序列时，可以试试[无种子模式](zh-Seed-free-mode)。

## 可以用哪些 reads？

全基因组测序数据：PacBio HiFi（默认）、ONT 和 CLR（先用 `ovasm correct` 纠错）、Illumina（`--read-type sr`）。
无种子模式只支持 HiFi。已经属于某个细胞器的 reads 用 `--read-set target` 输入。

## `decisive=false` 是什么意思？有问题吗？

没问题。植物线粒体常常同时以多种排列存在，reads 往往同样符合不止一种。ovasm 给你一个代表，并且明说。
`evidence.json` 能看出每个连接点支持得有多好。

## `k_accepted` 是 `false`，怎么办？

没有哪个 k 的分子能解释至少一半的图，所以 ovasm 保留了最接近的一次。请谨慎对待结果：试试更近的种子（`--seeds`），
看 `summary.json` 里的 `k_tried`，或者看 `assembly.gfa` 里的图（比如用 Bandage）。

## 得到了好几个分子，但这个基因组应该是一个环。

通常是招到的 reads 里有缺口：种子太远，或者深度太低。试试更近的种子或 `--recruit both`。
`molecules.partial.fasta`（如果有）里是 reads 连起来、但没有分子能解释的路径；它们不是分子。

## ovasm 停下来，提示招到的少于 100 kb。

匹配上种子的 reads 很少。这个物种大概离库太远：用 `--seeds` 给一个近缘物种，或者试试 `--recruit discover` / `--recruit both`。

## 能在 Windows 和 macOS 上用吗？

Windows 上能编译能运行（已测试）。macOS 没测过；Rust 的编译是标准的，应该能用，但我们不能保证。见[安装](zh-Installation)。

## 要多少内存和时间？

HiFi 数据在对原始 reads 扫一遍之后只要几分钟，用几百 MB 内存。最费资源的步骤是无种子的 `discover`
（11 GB 的数据上 6.9 GB）和 ONT 的混合纠错（2.3 GB）。详情见[测评](zh-Benchmarks)。

## 能在 Python 里用吗？

通过 [OrganelleVerse](https://github.com/forageseed/organelleverse)：
`ov.assembly.assemble(data, organelle="mitochondrion", method="ovasm")`。把 `ovasm` 放进 `PATH`，
或者设置 `ORG_VERSE_OVASM_BIN`（[安装](zh-Installation)）。

## 它比 Oatk 或 HiMT 好吗？

跨物种上我们没有证明过。在我们用同一套打分做的两个比较里（Col-0 线粒体和 63 个叶绿体基因组），ovasm 给出了完整的环、更快、
内存更少；Oatk 在 Col-0 上多找到一个连接点（8/8 对 7/8），两者在 63 个叶绿体上都全部成功。这些用的都是我们已经看过的数据；
在新物种的盲测里，ovasm 最后两轮分别通过 12 个任务中的 8 个和 7 个，其他工具没有被正面打分。
见[测评](zh-Benchmarks)，并把新物种上的结果当作需要核对的东西。

## 怎么引用？

目前没有论文。请引用这个仓库和版本号（`ovasm --version`）。
