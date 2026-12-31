---
layout: post
title: "December 2026 Dataset Available: 432,176 Court Decisions, 116,092 Laws, 11,014,601 Citations"
categories: research
author: Open Legal Data
language: en
---

We just published a fresh snapshot of the [Open Legal Data](https://de.openlegaldata.io)
corpus to the Hugging Face Hub. The 2026-12-31 dump covers every
available record in the platform: **432,176 German court
decisions**, **116,092 laws** across
**7,178 law books**, and the
**11,014,601 citation edges** between them. All three
datasets are versioned per dump date and load directly with the 🤗
`datasets` library. Access is free and needs a Hugging Face account:
accept the conditions on the dataset page once, then sign in with
`hf auth login`.

This release replaces the May 2026 dump: each dataset now holds one
release, so the `dump-20260520` configs are no longer available.

## Datasets

| Dataset | Rows | Hub link |
| --- | --- | --- |
| Court decisions | 432,176 | [`openlegaldata/court-decisions-germany`](https://huggingface.co/datasets/openlegaldata/court-decisions-germany) |
| Laws            | 116,092  | [`openlegaldata/laws-germany`](https://huggingface.co/datasets/openlegaldata/laws-germany) |
| Citation graph  | 11,014,601  | [`openlegaldata/legal-citation-graph-germany`](https://huggingface.co/datasets/openlegaldata/legal-citation-graph-germany) |

Each dataset is published as the config `dump-20261231`,
the full snapshot. Laws and the citation graph also come as random samples
of 10,000 and 1,000 rows (`-10k`, `-1k`; seed=42, the 1k is a subset of
the 10k). The court decisions are published as the full snapshot only; a
random sample is two lines with the `datasets` library (see below).

## Loading the data

```python
from datasets import load_dataset

# Full court decisions corpus
cases = load_dataset(
    "openlegaldata/court-decisions-germany",
    name="dump-20261231",
    split="train",
)
print(cases[0]["markdown_content"][:200])

# 1,000 random decisions for exploration
sample = cases.shuffle(seed=42).select(range(1000))
```

Each court decision carries both the original HTML in `content` and a
clean Markdown rendering in `markdown_content`. Reference markers
extracted with [`legal-reference-extraction`](https://github.com/openlegaldata/legal-reference-extraction)
are attached as a JSON string in `reference_markers`. Laws follow the
same `content` + `markdown_content` convention; references are a flat
denormalised table of slug-based edges (no internal database IDs).

## What's in the data

### Court decisions (432,176)

By year:

| Year | Decisions |
| --- | --- |
| 2026 | 10,841 |
| 2025 | 20,041 |
| 2024 | 23,001 |
| 2023 | 24,381 |
| 2022 | 19,686 |
| 2021 | 15,796 |
| 2020 | 15,981 |
| 2019 | 14,767 |
| 2018 | 19,392 |
| 2017 | 22,119 |

By state:

| State | Decisions |
| --- | --- |
| Nordrhein-Westfalen | 169,204 |
| Bundesrepublik Deutschland | 59,304 |
| Hessen | 27,919 |
| Niedersachsen | 27,650 |
| Baden-Württemberg | 25,366 |

By level of appeal:

| Level of appeal | Decisions |
| --- | --- |
| Oberlandesgericht | 68,076 |
| Bundesgericht | 59,304 |
| Landgericht | 36,231 |
| Amtsgericht | 13,653 |

### Laws (116,092 sections across 7,178 books)

Largest law books by section count:

| Law book | Sections |
| --- | --- |
| BGB | 2,544 |
| ZPO | 1,092 |
| BinSchStrO 2012 | 718 |
| SGB 5 | 691 |
| HGB | 691 |
| StPO | 685 |
| StGB | 557 |
| FamFG | 529 |
| AO 1977 | 503 |
| SGB 6 | 501 |

### Citation graph (11,014,601)

By source side:

| Source side | Edges |
| --- | --- |
| Case | 10,607,965 |
| Law | 406,636 |

By target side:

| Target side | Edges |
| --- | --- |
| Law | 9,642,508 |
| Case | 1,372,093 |

Most-cited law books:

| Cited law book | Citations |
| --- | --- |
| VwGO | 973,862 |
| BGB | 964,097 |
| ZPO | 926,581 |
| GG | 453,464 |
| SGG | 281,383 |
| AufenthG 2004 | 271,879 |
| EStG | 248,275 |
| AsylVfG 1992 | 228,892 |
| BBauG | 208,217 |
| GKG 2004 | 200,509 |

## Usage ideas

- **Citation analysis** — the
  [`openlegaldata/legal-citation-graph-germany`](https://huggingface.co/datasets/openlegaldata/legal-citation-graph-germany)
  dataset is a slug-keyed edge list you can join straight back to the
  court-decision and laws datasets with pandas / DuckDB / Polars.
- **Legal text generation / retrieval** — `markdown_content` is clean
  enough to feed directly to tokenisers; a random sample of 1,000 decisions is
  enough for pipeline prototyping.
- **Court-by-court analyses** — every decision carries court metadata
  (`court.name`, `court.jurisdiction`, `court.level_of_appeal`, etc.)
  so you can filter or group without joins.

The older notebooks under
[`openlegaldata/oldp-notebooks`](https://github.com/openlegaldata/oldp-notebooks)
still work and show end-to-end examples of citation extraction,
litigation-value extraction, and n-gram modelling on the corpus.

## Licensing

In Germany, acts, statutory instruments, official decrees and official
notices, as well as decisions (including court decisions) and official
head notes of decisions do not enjoy copyright protection (UrhG § 5).
The collection and metadata are released under the
[Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/).

## Citation

If you use these datasets, please cite our
[research paper](https://arxiv.org/abs/2005.13342):

```bibtex
@inproceedings{ostendorff2020oldp,
  author    = {Ostendorff, Malte and Blume, Till and Ostendorff, Saskia},
  title     = {Towards an Open Platform for Legal Information},
  year      = {2020},
  isbn      = {9781450375856},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3383583.3398616},
  booktitle = {Proceedings of the ACM/IEEE Joint Conference on Digital Libraries in 2020},
  pages     = {385--388},
  series    = {JCDL '20},
}
```

Questions, ideas or bugs? Join us on
[Discord](https://discord.gg/WCy3aq25ZF) or open an issue on the
[oldp](https://github.com/openlegaldata/oldp) repo.
