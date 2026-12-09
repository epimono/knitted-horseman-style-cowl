# The Cowl Inspired by Escher's Horseman

A double-knitting workshop on symmetry and topology: knit a two-sided band whose bird motif glides along it in the spirit of M.C. Escher's *Horseman* (1946), give it a full twist, then fold and graft it into a shape you can't make from a flat strip.

Workshop materials by Shiying Dong (Zoom workshop, MoMath, 2026).

![The finished cowl front](finished-work/front.jpg)
![The finished cowl back](finished-work/back.jpg)
![The finished band](finished-work/original.jpg)

## Related Videos

- [Ribbon Cast-on for Double Knitting](https://youtu.be/wruKGShI-gM)
- [How to Work into Ribbon Cast-on](https://youtu.be/mbAyvPSKhSM)

## Repository contents

| Path | What it is |
|---|---|
| `handout/horseman-cowl-handout.tex` | The workshop handout (LaTeX): Symmetry, Topology, Knitting |
| `handout/horseman-cowl-handout.pdf` | The compiled handout |
| `handout/figures/` | Band and middle-region pictures, charts A, B and C (and color-swapped versions), locked-fold diagrams, glide-axis figure |
| `paper-model/horseman-cowl-paper-model.tex` | Paper model to print, cut, fold and tape (TikZ) |
| `paper-model/horseman-cowl-paper-model.pdf` | The compiled paper model |
| `horseman.sty` | The latex style file |
| `finished-work/` | Finished work |

## Building the PDFs

Both documents compile with `pdflatex` on any recent TeX Live or MiKTeX:

```sh
cd handout
pdflatex horseman-cowl-handout.tex
pdflatex horseman-cowl-handout.tex   # second run for references
```

```sh
cd paper-model
pdflatex horseman-cowl-paper-model.tex
```

The handout uses `mathpazo`, `tikz`, `tcolorbox`, `titlesec`, `fancyhdr`, `pgfornament`, `tabularx` and `xcolor` (with the `table` option). The paper model needs only `tikz`, `xcolor`, `mathpazo` and `helvet`.

To change the paper model's size, edit `\stitchwidth` near the top of its `.tex` file.

## Credits and copyright

© 2026 Shiying Dong. The handout, paper model, diagrams and charts in this repository are licensed under the [Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

*Horseman* is by M.C. Escher, © The M.C. Escher Company B.V. This repository does not include the print. You can see it in the [Back in Holland gallery](https://mcescher.com/gallery/back-in-holland/) on the official Escher website (LW 342).
