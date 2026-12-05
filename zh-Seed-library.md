# 内置种子库

[English](Seed-library) | [简体中文](zh-Seed-library)

**内置种子都是直接编译进程序的吗？是的。** OVASM 在编译期通过 Rust `include_bytes!` / `include_str!` 将全部内置核酸种子、三界保守蛋白面板、`.ovseed` 多界标记包、NCBI 细胞器遗传密码表和核 rDNA 过滤库完整打包进可执行文件，运行时**无需联网下载任何参考库**。

## 编译内置清单（`v1.2.1`）

| 谱系 / 资源 | 内置内容 | 源码内置路径 |
|---|---|---|
| 陆生植物 `landplants`（`-x plant` / `0`） | **16 个植物线粒体**（7.0 Mb）+ **44 个植物叶绿体**（6.4 Mb） | `seeddb/landplants.{mitochondrion,plastid}.fasta` |
| 后生动物 `metazoa`（`-x animal` / `1`） | **32 个动物线粒体**（海绵至脊椎动物）+ **551 个核心蛋白**（密码表 5） | `seeddb/metazoa.mitochondrion.fasta`、`data/metazoa_mito_proteins.faa` |
| 真菌 `fungi`（`-x fungi` / `2`） | **19 个真菌线粒体**（芽枝霉至担子菌）+ **696 个核心蛋白**（密码表 4） | `seeddb/fungi.mitochondrion.fasta`、`data/fungi_mito_proteins.faa` |
| 植物蛋白面板 | 植物线粒体/叶绿体保守蛋白面板 | `data/organelle_proteins.faa` |
| 全真核 `.ovseed` 标记包 | 覆盖 8 大真核类群与细菌竞争诱饵的统一标记包 | `seeddb/full-eukaryota.ovseed` |
| 核 rDNA 与密码表 | 高拷贝核 rDNA 排杂参考 + NCBI 遗传密码表 | `data/nuclear_rdna.fa`、`data/ncbi-organelle-genetic-codes.tsv` |

此外，在 HiFi 全基因组模式下，OVASM 默认还会先执行**样本自提取蛋白播种（`-P`）**，仅当某个细胞器未检出独立深度蛋白簇时再回退到上述内置核酸种子。

## 使用自定义种子（`-S` / `--seeds`）

指定 `-S` / `--seeds` 仅替换对应细胞器的内置种子，另一个细胞器仍保留内置种子参与竞争防污染：

```sh
# HiFi / short / auto：分别传入线粒体与叶绿体种子
ovasm run hifi -i sample.hifi.fq.gz -G all -S mt=mt_relative.fa -S pt=pt_relative.fa -o out/

# 单目标可直接传 FASTA 路径
ovasm run hifi -i sample.hifi.fq.gz -G pt -S my_plastid_seed.fa -o pt_out/

# ONT / Hybrid 需使用长参数 --seeds
ovasm run ont --reads sample.ont.fq.gz --organelle both \
  --seeds mitochondrion=mt.fa --seeds plastid=pt.fa --out ont_out/
```

多个文件可重复写 `-S` / `--seeds`。在 `run auto` 中传入 `-S` 会直接采用你的种子并跳过自动谱系推断。
