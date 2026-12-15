# Beamer Template NMBU

A Beamer theme matching [NMBU's graphical profile](https://design.nmbu.no/artikler/node/2970), for
lectures and presentations. Based on [Beamer-NMBU by Eivysaur](https://github.com/Eivysaur/Beamer-NMBU).

## Prerequisites

Quarto 1.6 or later for the Quarto format, and a TeX distribution (TeX Live, MacTeX, MiKTeX) with:

- `tikz`, `calc`, `lmodern`, `graphicx` — used by the theme itself.
- `mwe` — provides the placeholder images used in the example deck (included in TeX Live and MiKTeX).
- `biblatex` with the **biber** backend — used by the example for citations. Biber is a separate
  executable, not just a package: make sure it's on your `PATH` and selected as the bibliography
  backend in whatever editor/build tool you compile with (Overleaf handles this automatically;
  local editors like TeXstudio/VS Code's LaTeX Workshop usually need `biber` picked explicitly
  as the bibliography tool, not the older `bibtex`).

## Theme files

The theme lives in `_extensions/nmbu/`: the five `beamer*themenmbu.sty` files and the logos in
`gfx/`. The same files serve both Quarto and plain LaTeX. `NMBU-example-quarto.qmd`, `NMBU-example-latex.tex`,
`references.bib` and `figs/` are examples only. The two example decks show the same slides in the same
order (the Quarto deck adds callouts at the end), so their PDFs can be compared page by page. The
plots in the LaTeX deck come from `figs/make-figures.R`, which uses the same code as the Quarto deck.

## Quarto

Install the extension in a Quarto project, pinned to a release:

```bash
quarto add edsandorf/beamer-template-nmbu@v1.0.0
```

This creates `_extensions/edsandorf/nmbu/`. Commit that folder, so every render uses the same
theme. Update deliberately, against a tag:

```bash
quarto update extension edsandorf/beamer-template-nmbu@v1.1.0
```

Use the `nmbu-beamer` format:

```yaml
---
title: My lecture
author: Jane Doe
format:
  nmbu-beamer:
    logos:
      - gfx/logo-nmbu
      - gfx/logo-aacsb-accredited
---
```

The format sets `pdf-engine: pdflatex` (equations match the LaTeX decks), a 16:9 aspect ratio and
no automatic section title slides. The theme is loaded straight from the extension folder, so a
render leaves no theme files next to the document. Images and R figures are scaled to fit below the frame title,
also when the title wraps to two lines, and long lines in code and code output wrap. The theme loads
before `include-in-header`, so a deck can override theme colors there.

| Option        | Default             | Meaning                                                           |
| ------------- | ------------------- | ----------------------------------------------------------------- |
| `logos`       | `[gfx/logo-nmbu]`   | Footline logos, without file extension. `gfx/…` paths resolve to the extension's logos; other paths are relative to the document. A list replaces the default; `false` shows no logos. |
| `beameroption`| none                | E.g. `show notes on second screen=right` to show speaker notes.   |
| `fig-width`, `fig-height` | `5.5`, `2.6` | R figure size in inches: the area below a one-line frame title, so plot text matches slide text. Use e.g. `fig-width: 3` in a half-width column. |

Authors' affiliations aren't shown on the title page; use `institute:` instead. Speaker notes go in `::: notes` divs and are hidden unless `beameroption` shows them; present them with one of the apps under [Speaker notes](#speaker-notes). A `###`
heading inside a slide makes a block; add `{.example}` or `{.alert}` for the other block colors.
Callouts use NMBU colors: note blue, tip green, important red, warning yellow, caution brown.
The progress bar ignores slides after `\appendix`; see [Progress bar and appendix](#progress-bar-and-appendix). The LaTeX helpers below work as raw LaTeX in `.qmd` files. See `NMBU-example-quarto.qmd` for a worked example.

## Plain LaTeX

`\usetheme{nmbu}` needs to find the `.sty` files, and the footline needs to find the logos. Point
LaTeX at the extension folder before loading the theme:

```latex
\documentclass[aspectratio=169]{beamer}

\makeatletter
\def\input@path{{_extensions/edsandorf/nmbu/}}
\makeatother
\graphicspath{{_extensions/edsandorf/nmbu/}}

\usetheme{nmbu}

% Comma-separated list of logos shown in the footline (no file extension)
\newcommand*{\logos}{
    gfx/logo-nmbu,
    gfx/logo-aacsb-accredited
}

\begin{document}
\begin{frame}
  \titlepage
\end{frame}
\end{document}
```

Paths are relative to the `.tex` file (`_extensions/nmbu/` inside this repo, as in
`NMBU-example-latex.tex`). Alternatively, copy the `.sty` files and `gfx/` next to the `.tex` file and
drop the two path lines.

`\logos` is defined per presentation, not inside the theme, so different decks can show different
logo combinations without touching the shared theme files. See `NMBU-example-latex.tex` for a fuller
worked example, including math, blocks, and citations with `biblatex`.

### Speaker notes

Put notes inside a frame with `\note{...}`. They are hidden in the PDF by default. To present with
notes, add this to the preamble:

```latex
\setbeameroption{show notes on second screen=right}
```

Each page then shows the slide on the left and its notes on the right. A presenter app splits the
two across the projector and your own screen: Présentation on macOS (`brew install --cask presentation`)
or pdfpc (`brew install pdfpc`). Remove the line again before building a PDF to share.
### Progress bar and appendix

The progress bar in the footline counts only the frames before `\appendix`. Put `\appendix` before
the reference list and any backup slides, so the bar is full on the last slide of the talk however
long the reference list is:

```latex
\appendix

\begin{frame}[allowframebreaks]{References}
  \printbibliography
\end{frame}
```

In a Quarto deck, Pandoc adds the References slide itself. End the last slide of the talk with a
raw LaTeX block:

````markdown
```{=latex}
\appendix
```
````

### Full-slide figures and images

LaTeX has no "fill the remaining space" option for graphics. In Beamer, the frame title sits inside
the content area, so the space left for a figure depends on how many lines the title wraps to. The
theme measures this for you:

```latex
% Largest size that fits below the title, above the footline and within the margins
\begin{frame}{Distribution of the invasive species}
    \fullslidegraphic{figs/map.png}
\end{frame}

% Extra \includegraphics options, e.g. to trim whitespace baked into the file (l b r t)
\fullslidegraphic[trim=8bp 45bp 8bp 37bp, clip]{figs/map.png}

% Several graphics side by side at the full available height
\setfullslideheight
{\centering
    \includegraphics[height=\fullslideheight]{figs/a.png}\hspace{1em}%
    \includegraphics[height=\fullslideheight]{figs/b.png}\par}

% A row of photos with different aspect ratios: fill equal boxes, cropping instead of distorting
\coverimage{\linewidth}{3.4cm}{figs/photo.jpg}
```

- `\fullslidegraphic` keeps the aspect ratio and is meant as the only content of a frame. Inside a
  column it fills the column width.
- It works with titles that wrap, subtitles, frames without a title, top-aligned `[t]` frames, and
  `[plain]` frames, where it also uses the space the footline would have taken.
- `\setfullslideheight` (and so `\fullslidegraphic`) leaves `\fullslidegap` (default `1em`) between
  the frame title and the graphic, or on frames without a title between the top of the slide and
  the graphic, so it lines up with the titles on other slides. `[plain]` frames without a title
  get no gap. Don't add your own `\vspace` above it: the
  graphic would no longer fit. Change the gap in the preamble, e.g.
  `\setlength{\fullslidegap}{0.5em}`, or set it to `0pt` to remove it.
- Avoid `width=` and `height=` for full-slide graphics, and avoid wrapping them in a `figure`
  environment. The environment adds padding that pushes the graphic into the footline.

### Available logos

All logos live in `_extensions/nmbu/gfx/` and follow the `logo-<name>` convention. Reference them without the file
extension.

| Logo                                    | Path                                |
| --------------------------------------- | ----------------------------------- |
| NMBU                                    | `gfx/logo-nmbu`                     |
| AACSB Accredited                        | `gfx/logo-aacsb-accredited`         |
| European Union (flag)                   | `gfx/logo-eu`                       |
| Biodiversa+ – European Biodiversity Partnership | `gfx/logo-biodiversa`       |
| BRAVE (project)                         | `gfx/logo-brave`                    |
| FCT – Fundação para a Ciência e a Tecnologia (Portugal) | `gfx/logo-fct`      |
| Formas (Sweden)                         | `gfx/logo-formas`                   |
| INLAND – Center for Innovative Solutions for Sustainable Land Use and Nature Management | `gfx/logo-inland` |
| Innovation Fund Denmark                 | `gfx/logo-innovation-fund-denmark`  |
| NMBU One Health Forum                   | `gfx/logo-one-health-forum`         |
| The Research Council of Norway          | `gfx/logo-research-council-norway`  |
| Autonomous Province of Bolzano – South Tyrol | `gfx/logo-bolzano-south-tyrol` |

Logos are cropped tight to their content (no whitespace margin) so they line up at the same height
in the footline. Crop any new logo the same way, and avoid spaces in file names.

## Decks in OneDrive, Dropbox or other synced folders

Sync clients can lock or upload files while LaTeX is still writing them. The build then fails
or leaves a truncated or empty PDF, even though the `.tex` file is fine. Typical signs:

- the PDF is 0 bytes or won't open;
- the log ends with `pdflatex: fflush() failed (Operation timed out)` or a similar I/O error;
- the build folder contains files such as `*.bcf-SAVE-ERROR` (OneDrive).

Fix: build outside the synced folder and copy the finished PDF back. With `latexmk`:

```bash
latexmk -pdf -outdir="$HOME/latex-build/my-deck" my-deck.tex
cp "$HOME/latex-build/my-deck/my-deck.pdf" .
```

In VS Code or Positron with LaTeX Workshop, set `latex-workshop.latex.outDir` to a folder
outside the synced folder, e.g. `"%TMPDIR%"`. The built-in PDF viewer and SyncTeX keep working.
Copy the PDF into the deck folder when you want to share it. Quarto renders have the same
problem. Render a copy of the project outside the synced folder, or pause syncing while you render.

## License

The code in this repository is licensed under the [MIT License](LICENSE), with these exceptions:

- **Progress bar:** the progress-bar code in `_extensions/nmbu/beamerouterthemenmbu.sty` is adapted
  from an answer to ["Progress bar for latex-beamer"](https://tex.stackexchange.com/q/59742) on
  TeX.StackExchange and stays under
  [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/), as marked in the file.
- **Logos:** the logos in `_extensions/nmbu/gfx/` belong to their owners (NMBU, AACSB, funders and
  partners) and are not covered by the MIT License. Use them according to each owner's rules.

The theme started from [Beamer-NMBU by Eivysaur](https://github.com/Eivysaur/Beamer-NMBU) and still
follows its choice of colors for frame titles, lists and blocks. The NMBU color values come from
[NMBU's graphical profile](https://design.nmbu.no/artikler/node/2970).
