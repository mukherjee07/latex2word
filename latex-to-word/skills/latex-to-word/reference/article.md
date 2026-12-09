# Standard classes (article, report) with natbib

`build.sh` switches to this pipeline when the `.tex` uses `\documentclass[...]{article}` or
`{report}`: `render_figs_achemso.py` → `mkref.py --article` → `prep_article.py` → pandoc with
`elsarticle.lua` → `post.py` with the options `prep_article.py` writes to `STEM_post.opts`.
Floats, tables, equations and citations are handled as for achemso (see `achemso.md`); this file
covers what differs. Tested with an 11 pt `article` draft using `natbib` (`super,sort&compress`),
`unsrtnat`, `caption` (`labelfont=bf, labelsep=space`, `name=Fig.`), `mathptmx`, and `xr` links to
a separate ESI.

## Settings come from a probe and the preamble
`prep_article.py` compiles `STEM_probe.tex` (the preamble plus `\typeout`s) and reads natbib's
effective values. It prints them, e.g. `citations=super cite-sep=',' captions='Fig. 1 ' bold`;
compare them with the PDF before going on.

| Setting | Source | In the PDF | In Word |
|---|---|---|---|
| Citation style | `\ifNAT@super`, `\NAT@open` | superscript, or `(1)` / `[1]` | the same |
| Separator | `\NAT@sep` | `1;2` by default, `1,2` with natbib's `comma` option | the same |
| Position | `natmove` loaded or not | plain natbib: where typed (`text.\cite{x}` gives "text.¹") | the same |
| Reference labels | `\bibnumfmt` | `[1]` (natbib default), `1.`, `(1)` | the same |
| `\natexlab{a}` | `\natexlab` | nothing in numerical modes ("2021", not "2021a") | the same |
| Caption label | `caption` options, `\captionsetup[figure]{name=...}` | "**Fig. 1** Text" (`labelfont=bf`, `labelsep=space`) | the same |
| Reference heading | `\renewcommand{\refname}{...}`, also in the body | e.g. "Notes and references" | the same |

natbib without `comma` prints "1;2", which most authors do not expect. Mention it to the user. If
they want commas, add `comma` to the natbib options in the scratch copy and recompile, so that
the PDF used for checking matches the Word file. Suggest the same change for their own source.

## Front matter
- `\title`, and `\author` with everything inside it, typically one
  `\parbox{\textwidth}{\centering ...}`. Lines are split at `\\` (and `\\[2mm]`).
  - Lines before the first `\small`/`\footnotesize` line are the author names, joined into one
    paragraph.
  - The rest (affiliations, e-mail, "ESI available", "contributed equally") become centred
    paragraphs below. They use the "Affiliation" style, upright, at 10 pt.
  - Marks are kept as typed (`\textsuperscript{a,\S}`).
- `\thanks` is warned about (its footnote marks are not reproduced).
- The abstract gets the heading "Abstract"; `\noindent` is dropped. Unnumbered `\section*`
  headings (Author contributions, Data availability, ...) stay unnumbered.
- Text symbols pandoc drops or changes are typed as Unicode: `\dag` (†), `\ddag` (‡), `$\ast$` (∗),
  `\textmu` (µ, the micro sign).

## Cross-document references (xr)
`\externaldocument[SM-]{ESI}`, also through a wrapper macro such as `\myexternaldocument`,
reads `ESI.aux`. Its labels are added with the prefix, so `\ref{SM-fig:x}` gives "S4".
- Compile the other document first. A `latexmkrc` that builds it automatically is common; run
  latexmk in the build folder so it is picked up.
- The prep script warns when the `.aux` is missing.

## Floats and tables
- Figures follow `achemso.md`. Minipage panels with typed `\textbf{(a)}` labels count as
  composite: they are typeset alone at the text width (at the document's font size) and become one
  picture, labels included.
- Table notes that follow the `tabular` without `threeparttable`, e.g. a
  `\begin{minipage}{0.8\textwidth}\footnotesize ...\end{minipage}`, become "Table Footnote"
  paragraphs. A minipage note is justified at the minipage's width; a plain note is full width
  and centred.
- The table caption takes the table's width only with `threeparttable`; otherwise it spans the
  text width, as in the PDF.

## Reference list (natbib .bbl)
`\bibitem[...]{key}` entries up to the next `\bibitem`, as `unsrtnat`, `plainnat` and `abbrvnat`
write them.
- `\newblock` and `\penalty0` are dropped, and `\urlprefix` gives "URL ".
- `\doi{X}` is printed with the prefix the `.bbl` defines ("doi: "). It links to `X` when `X` is
  already a URL, and to `https://doi.org/X` otherwise.
- ISSN, URL and note fields stay as the style prints them.
- An mciteplus `.bbl` (achemso.bst) is read too.

## Checks: `compare_article.py` and `check_scripts_article.py`
Same arguments as the achemso checks, adapted to the standard layout:
- **Captions** are found by "Fig. N" or "Figure N" with or without a colon. "Notes and
  references" (or "References", "Bibliography") starts the reference list.
- **mathptmx:** math letters are set in Times italic and Greek in Symbol, so both count as math
  fonts. Italic words in the text count as math for the equation detection, which is harmless.
- **Bold Times "(a)" panel labels** beside minipage panels are dropped on the PDF side (they are
  inside the Word picture).
- **Small text:** only text below 9.5 pt counts as small (table notes). Captions are found by their
  first line, and the `\small` abstract and affiliations count as body text.
- **Known differences:**
  - superscripts that are not citations (¹H, cm² s⁻¹, sp³) appear as PDF-only citation groups;
  - display equations with upright `\mathrm` text are partly read as body text;
  - URLs and DOIs that wrap across lines leave pieces in the reference comparison.
  For the body text, compare as a bag of words when float captions are read out of order.
