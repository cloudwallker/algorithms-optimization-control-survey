# Algorithms, Optimization and Control Survey

### From combinatorial optimization to online decision-making

**Explore combinatorial optimization, online learning and control through research questions, method explanations, worked equations and thematic paper notes linked to original sources.**

English | [中文](<README_ZH.md>)

[Review](<%E7%BB%BC%E8%BF%B0.md>) · [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) · [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) · [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>)

![Literature learning map](<assets/cover.svg>)

*Concept diagram of the review workflow.*

## Start reading

The study documents and thematic paper discussions are written in **Chinese**. This English entry point describes their scope and navigation.

1. Follow the [reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) for prerequisites and small worked examples.
2. Read the [field review](<%E7%BB%BC%E8%BF%B0.md>) for the research map, methods, equations and limitations.
3. Compare [representative and recent research](<%E7%BB%BC%E8%BF%B0.md#representative-research>), then consult the [catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) and individual thematic paper discussions.

No software installation is required. Markdown equations are intended for a math-capable renderer such as GitHub.

## Contents and evidence

| Material | Purpose |
| --- | --- |
| [Field review](<%E7%BB%BC%E8%BF%B0.md>) | Research questions, methods, formulas and evidence boundaries |
| [Representative research](<%E7%BB%BC%E8%BF%B0.md#representative-research>) | Foundational and recent directions, with source links |
| [Reading guide](<%E7%BB%BC%E8%BF%B0.md#reading-guide>) | General learning stages and verification exercises |
| [Paper catalog](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/README.md>) | 35 primary-domain papers, 107 cross-domain papers, 0 additional reading references |
| [Bibliography](<bibliography.json>) | Public titles, index years, classifications, evidence levels and source links |

The cards cover 21 full-text-section checks, 98 abstract-level checks, and 23 title-only entries. Full-text entries specify the sections checked; abstract entries summarize reported scope, and title-only entries identify reading leads. Detailed method and result claims require the cited sections and versions.

The verification cutoff is **2026-10-02**. This curated reading review selects papers for research-method learning and continues to evolve. Index years, preprint versions and formal publication dates may differ; paper-level notes state these distinctions. Coverage overlaps with related field repositories, so counts across repositories cannot be added as unique papers.

## Sources and corrections

The reviews are educational summaries with links to original papers and official publication pages. Paper titles and research credit remain with their authors. Original papers can be consulted through the source links. Numerical or theoretical claims should be checked against the cited version and its assumptions. Corrections should identify the paper, version and supporting source.


## Read by research theme

Papers are grouped into chapters; each entry uses its full original title. The discussions are written in Chinese.

- [优化方法与收敛分析](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/01-%E4%BC%98%E5%8C%96%E6%96%B9%E6%B3%95%E4%B8%8E%E6%94%B6%E6%95%9B%E5%88%86%E6%9E%90.md>)（13）
- [在线学习与序贯决策](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/02-%E5%9C%A8%E7%BA%BF%E5%AD%A6%E4%B9%A0%E4%B8%8E%E5%BA%8F%E8%B4%AF%E5%86%B3%E7%AD%96.md>)（9）
- [控制理论与动态系统](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/03-%E6%8E%A7%E5%88%B6%E7%90%86%E8%AE%BA%E4%B8%8E%E5%8A%A8%E6%80%81%E7%B3%BB%E7%BB%9F.md>)（5）
- [图算法与组合问题](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/04-%E5%9B%BE%E7%AE%97%E6%B3%95%E4%B8%8E%E7%BB%84%E5%90%88%E9%97%AE%E9%A2%98.md>)（15）
- [计算效率与资源分配](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/05-%E8%AE%A1%E7%AE%97%E6%95%88%E7%8E%87%E4%B8%8E%E8%B5%84%E6%BA%90%E5%88%86%E9%85%8D.md>)（16）
- [算法理论的交叉应用](<%E8%AE%BA%E6%96%87%E8%A7%A3%E8%AF%BB/06-%E7%AE%97%E6%B3%95%E7%90%86%E8%AE%BA%E7%9A%84%E4%BA%A4%E5%8F%89%E5%BA%94%E7%94%A8.md>)（84）

## Export references

Create a UTF-8 RIS file from selected paper IDs in reading order. Omit the IDs to export the entire catalog. Each record includes its title, source link and research domains. The catalog year and evidence level are saved as a note.

```sh
python export_ris.py P004 P008 --output reading.ris
```

To narrow a reading list, repeat `--index-year` for any of several catalog years. `--domain` matches an exact primary or related label in `bibliography.json`. Evidence increases from `title` through `abstract` to `fulltext`. The filters apply together after ID selection and preserve its order. An empty result leaves the destination untouched.

```sh
python export_ris.py --index-year 2025 --min-evidence abstract --domain "安全与隐私" --output filtered.ris
```

## BibTeX export

Choose a `.bib` destination to reuse the same IDs, filters and ordering. UTF-8 entries preserve title case, domain keywords and source URLs. Canonical DOI links and numeric arXiv abstract links also supply identifiers. Keys are local to this catalog. Check authors and publication dates at the source before citing. The index year appears only in a note.

```sh
python export_ris.py --output reading.bib --min-evidence fulltext
```

## Find papers by title

```sh
python export_ris.py --title "edge" --output shortlist.bib
```

Repeat `--title` to require every substring. Matching ignores case and trims the search terms. Combine it with IDs, year, domain or evidence filters for either format. Blank terms and empty selections leave the destination untouched.

## Build a reading checklist

Use `--chapter 01` for **01-优化方法与收敛分析**. Repeat it to include other chapters in Markdown, RIS or BibTeX. The chapter numbers match the filenames in the paper catalog. A new Markdown file keeps your chosen order and links each checkbox to the paper and its discussion. Choose a fresh filename for each export to keep your annotations.

```sh
python export_ris.py --chapter 01 --output reading-list.md
```
