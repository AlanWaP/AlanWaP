# CV — Jiahui Lu

LaTeX source and compiled PDF (`cv-Jiahui-Lu.pdf`) for Jiahui Lu's CV, based on the [Awesome-CV](https://github.com/posquit0/Awesome-CV) XeLaTeX template.

## Structure

- `cv-Jiahui-Lu.tex` — full multi-page CV (Education, Work Experience, Research, Publications, Honors, Extracurricular)
- `cv-Jiahui-Lu-short.tex` — 1-page job-application resume (Work Experience first, Education, Selected Honors & Publications)
- `cv-sections/` — individual sections (`education.tex`, `work.tex`, `research.tex`, `publication.tex`, `honors.tex`, `extracurricular.tex`, etc.)
- `styles/` — Awesome-CV class (`awesome-cv.cls`) and FontAwesome style (`fontawesome.sty`)
- `fonts/` — bundled Roboto, Source Sans Pro, and FontAwesome fonts

## Building the PDF

This template requires **XeLaTeX** (all paths and fonts are relative and cross-platform).

### macOS (CLI via Tectonic)

```bash
brew install tectonic   # one-time setup
cd cv
tectonic cv-Jiahui-Lu.tex
tectonic cv-Jiahui-Lu-short.tex
```

### Windows (TeXstudio)

1. Open `cv-Jiahui-Lu.tex` in TeXstudio.
2. Ensure the default compiler is set to **XeLaTeX** (`%!TEX TS-program = xelatex` is already declared at the top of the file).
3. Build & View (`F5`).
