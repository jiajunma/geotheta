# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains LaTeX sources for two mathematics research papers by Jia-jun Ma, Congling Qiu, Zhiwei Yun, and Jialiang Zou:

1. **`geotheta final.tex`** — Published paper: "Theta correspondence and Springer correspondence"
2. **`Kozual duality.tex`** — Paper in progress: "The Koszul duality between type II theta correspondence and the Gan-Gross-Prasad conjecture"
3. **`Theta and GGP duality.tex`** — Earlier exploration/computation document for the Koszul duality paper

The `spec/` directory contains organized markdown files describing the theorem structure of the Koszul duality paper. See `spec/README.md` for the index.

## Building the Paper

```bash
# Compile the main document (run twice for cross-references)
pdflatex "geotheta final.tex"
bibtex "geotheta final"
pdflatex "geotheta final.tex"
pdflatex "geotheta final.tex"
```

The bibliography uses `Thetacell.bib` (selected via `\bibliography{Thetacell}` in the source). There is also `bibfile.bib` which is currently commented out.

## Document Structure

- **Main file:** `geotheta final.tex` — the full paper (~12,000 lines, including unused/old material after `\end{document}`)
- **`Previous doc/`** — older drafts and notes (geotheta.tex through geotheta6.tex, cheetsheet.tex, old_notes.tex). These are historical and not part of the current paper.
- **Images:** PNG/JPG/JPEG files in the root directory (W-graphs, Bessel diagrams, bijection diagrams, moment maps, etc.)

## Paper Sections (in order)

1. Introduction
2. Relative Springer theory
3. Geometrization of Hecke modules from spherical varieties
4. Hecke bimodules from type II theta correspondence (GL case)
5. Hecke bimodules from type I theta correspondence
6. Springer correspondence for even orthogonal groups
7. Tits' deformation and Lusztig's homomorphism
8. An explicit description of relevant representations
9. Fourier bijection of orbits
10. Hotta's local formula revisited

Material after `\end{document}` (line 9424) contains unused/old sections kept for reference.

## LaTeX Conventions

- Uses `amsart` document class with many custom macros defined in the preamble (lines 1–950)
- Key macro families: `\f__` for fraktur (`\fgg`, `\fpp`, etc.), `\b_` for bold/blackboard (`\bC`, `\bZ`, etc.), `\c_` for calligraphic (`\cO`, `\cN`, etc.), `\r_` for roman (`\rSp`, `\rO`, etc.)
- Cross-references use `cleveref` (`\cref`, `\Cref`)
- Diagrams use `xy` package and `tikz-cd`
- `\todo{}` and `\todonotes` are used for author notes
- `\inn{a}{b}` for inner products, `\binn{a}{b}` for conjugate inner products
- Author comments: `\zjl{...}` (Zou), `\mjj{...}` (Ma), `\Yun{...}` (Yun) — colored annotations for TODOs and notes
- `\trivial[]{...}` for conditional display of remarks
