# Outputs

[English](Outputs) | [简体中文](zh-Outputs)

`ovasm run --out out/` writes one folder per organelle (`out/mitochondrion/`, `out/plastid/`), or writes straight into
`out/` when you ask for one organelle. Next to them: `out/summary.json` (the whole run), `out/seeds/` (the seeds
that were used, with their manifest) and `out/recruit/` (the recruited reads and the recruitment report).

## Per organelle

| File | Content |
|---|---|
| `assembly.gfa` | The assembly graph in GFA. Segments (`S` lines) carry the depth (`dp:f`); links (`L` lines) carry the overlap |
| `assembly.json` | Summary of the graph, written next to `assembly.gfa` |
| `evidence.json` | For every link, how many reads support it; at every branch, the share of reads that take the minor path; which segments are repeats and how reads pair across them |
| `molecules.fasta` | The representative molecule(s), unfolded along read-supported paths. The header holds `circular=true/false`, `length` and the `path` of segments, for example `>linear circular=true length=367808 path=u0+,u5-,u1-,...` |
| `linearization.json` | How the representative was chosen and whether the reads can single it out (`decisive`) |
| `organelle.gfa`, `organelle.json` | The same graph in the unified OV-GFA format: blunt links, segments named `sample.segment`, PanSN paths. This is what `ovasm pan` merges |
| `summary.json` | The run in one file, see below |
| `molecules.partial.fasta` | Only when there are partial paths: read-connected paths that no molecule explains (`complete=false`). They are **not molecules** and are not counted as such |
| `assembly.filtered.gfa`, `components.json` | Only with `--recruit discover` or `both`: the graph without the parts that are not the target organelle, and why each part was kept or dropped |

## `summary.json`

| Field | Meaning |
|---|---|
| `backend` | `ovasm` |
| `k`, `k_accepted`, `k_tried` | the k used; whether it was accepted (the molecules explain at least half of the graph); every k that was tried, with the molecules and the share explained |
| `lengths`, `circular` | molecule lengths in bp; whether each is a circle |
| `links` | number of links in the graph |
| `decisive` | whether the reads single out one structure |
| `elapsed_seconds` | time of this stage |
| `files` | the paths of the files above |

## Reading the result

- `circular=true` and one molecule of about the expected length is the usual good case.
- `decisive=false` is normal for plant mitochondria: the reads fit several arrangements of the repeats. The
  representative is one of them; `evidence.json` shows which junctions are well supported.
- `k_accepted=false` means no k gave molecules that explain half the graph. Look at `k_tried`, and consider a closer
  seed (`--seeds`) or more data.
- Several molecules for a genome you expect to be one circle usually means a gap in the recruited reads, not a real
  split.
