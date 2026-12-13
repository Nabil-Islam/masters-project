# Discovering novel *Mycobacterium tuberculosis* drug-resistance mutations

MSc (Bioinformatics) thesis and final presentation, University of Melbourne, 2026.
Research carried out at the Peter Doherty Institute for Infection and Immunity.

**Supervisors:** Prof. Lachlan Coin and Dr. Michael Hall

- **Thesis (PDF):** [`current_thesis/main.pdf`](current_thesis/main.pdf)
- **Final presentation (PDF):** [`project_pres/slides.pdf`](project_pres/slides.pdf)
- **Code:** [neural-tbprof](https://github.com/Nabil-Islam/neural-tbprof)

## Summary

Catalogue-based tools such as TB-Profiler predict drug resistance by looking up known
mutations, and miss much of the resistance to newer drugs (bedaquiline, clofazimine,
delamanid, linezolid). This project trained per-drug, single-layer neural networks whose
weights start from the WHO 2023 mutation catalogue, on ~44,000 public genomes with
phenotypic drug-susceptibility data, and then looked for uncatalogued variants enriched
among the catalogue's false negatives.

## Layout

```
current_thesis/   LaTeX source for the thesis (built from the melbthesis template)
project_pres/     Beamer source for the final presentation
```

Build either with `latexmk -pdf main.tex` / `latexmk -pdf slides.tex`.
