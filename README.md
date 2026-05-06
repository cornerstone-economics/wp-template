# Cornerstone Economics Working Paper template

Quarto starter for papers in the Cornerstone Economics Working Paper Series. Copy this repository for each new paper, then edit `paper.qmd`.

## What this gives you

A single-source `paper.qmd` that renders to a camera-ready PDF and a web-readable HTML page using the Cornerstone Economics visual identity (steel blue `#4A7A9A`, Lato in CI as an Avenir-equivalent open font, citation styling for the AEA reference list). A GitHub Actions workflow that renders on every push and attaches the PDF to GitHub Releases. A `CITATION.cff` ready to be picked up by Zenodo when the repo is integrated with the CE Zenodo community.

## How to use it

Clone or copy this template into a new repository named `wp-YYYY-NN-shortname`. Replace the placeholders in `paper.qmd` (title, authors, ORCID, paper number, abstract, JEL codes), in `CITATION.cff`, and in this README. Write the paper. When you push, the GitHub Action renders the PDF and HTML and uploads them as build artifacts. When you cut a release, the PDF is attached to the release and Zenodo (once the integration is enabled at the org level) mints a versioned DOI plus a stable concept DOI.

## Local rendering

You need Quarto 1.5 or later, R 4.4 or later, a TeX engine that supports XeLaTeX, and Lato (or substitute Avenir if you have it locally). Render with `quarto render paper.qmd`.

```bash
quarto render paper.qmd                   # both formats
quarto render paper.qmd --to pdf          # PDF only
quarto render paper.qmd --to html         # HTML only
```

## Per-paper structure

```
paper.qmd              master manuscript (single source)
references.bib         BibTeX references
data/                  raw and cleaned datasets
analysis/              R scripts (ggplot2, iteration-numbered)
figures/               generated, gitignored, regenerated on render
_quarto.yml            render config (CE PDF + HTML formats)
styles.scss            CE web styling
README.md              short abstract + DOI badge once minted
LICENSE                CC-BY 4.0 (text) + MIT (code)
CITATION.cff           machine-readable citation
.github/workflows/     render-on-push, attach-PDF-on-release
```

## Series conventions

Identifier scheme is `WP-YYYY-NN`. First 2026 paper is `WP-2026-01`. Citation export and the public-facing index live at `papers.c-economics.com`. The series-index repo is the source of that site.

## Authoring rules

Sentence-case headings. Active voice. Narrative paragraphs over bullets in the body. No em-dashes. No summary paragraphs at section ends. R code chunks include an iteration-number comment. Charts use the CE palette starting from steel blue plus coral, then gold, beige, powder blue.
