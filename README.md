# Beamer Template NMBU

A Beamer theme matching [NMBU's graphical profile](https://design.nmbu.no/artikler/node/2970), for
lectures and presentations. Based on [Beamer-NMBU by Eivysaur](https://github.com/Eivysaur/Beamer-NMBU).

## Prerequisites

Quarto 1.6 or later for the Quarto format, and a TeX distribution (TeX Live, MacTeX, MiKTeX) with:

- `tikz`, `graphicx` — used by the theme itself. Decks that draw with TikZ load the libraries they
  use, e.g. `\usetikzlibrary{positioning}`.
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
quarto add edsandorf/beamer-template-nmbu@v2.0.0
```

This creates `_extensions/edsandorf/nmbu/`. Commit that folder, so every render uses the same
theme. Update deliberately, against a tag:

```bash
quarto update extension edsandorf/beamer-template-nmbu@v2.1.0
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
| `fig-width`, `fig-height` | `5.5`, `2.2` | R figure size in inches: just below `\fullslideheight`, so figures aren't scaled and plot text matches slide text. Use e.g. `fig-width: 3` in a half-width column. |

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

### Revealing a list one item at a time

Beamer's `[<+->]` reveals list items one per click. To also grey out the items already covered, so
the current one stands out, add this to a deck's preamble. It uses only Beamer's own overlay
specifications: the list is grey, and `current@+` gives the current item the normal text color.

```latex
\newenvironment<>{currentenv}{\only#1{\usebeamercolor[fg]{normal text}}}{}
\newenvironment{stepitemize}{%
  \setbeamercolor{itemize/enumerate body}{fg = black!35}%
  \begin{itemize}[<+- | current@+>]}{\end{itemize}}
```

```latex
\begin{frame}{Three points, one at a time}
  \begin{stepitemize}
    \item First point
    \item Second point
    \item Third point
  \end{stepitemize}
\end{frame}
```

Change `black!35` for a lighter or darker grey. In a Quarto deck, put the definitions under
`header-includes` and write the list in a `{=latex}` block.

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

In Beamer, the frame title sits inside `\textheight`, so a graphic at `height=\textheight` runs
into the footline. The theme sets `\fullslideheight` to `0.75\textheight`, which fits below a frame
title that wraps to two lines. Quarto scales its images to fit the same height.

```latex
% As large as fits in the line width and \fullslideheight, keeping the aspect ratio
\begin{frame}{Distribution of the invasive species}
    \fullslidegraphic{figs/map.png}
\end{frame}

% Extra \includegraphics options, e.g. to trim whitespace baked into the file (l b r t)
\fullslidegraphic[trim=8bp 45bp 8bp 37bp, clip]{figs/map.png}

% Several graphics side by side (\centering applies to the rest of the frame)
\centering
\includegraphics[height=\fullslideheight]{figs/a.png}\hspace{1em}%
\includegraphics[height=\fullslideheight]{figs/b.png}

% A row of photos with different aspect ratios: fill equal boxes, cropping instead of distorting
\coverimage{\linewidth}{3.4cm}{figs/photo.jpg}
```

- `\fullslidegraphic{file}` is short for
  `{\centering\includegraphics[width=\linewidth, height=\fullslideheight, keepaspectratio]{file}\par}`.
  Inside a column it fills the column width.
- More room on a slide with a short title or none, or a deck without long titles: change the share
  with e.g. `\renewcommand{\fullslidefraction}{0.85}`, inside a frame for that frame only, or in
  the preamble for the whole deck.
- Avoid wrapping full-slide graphics in a `figure` environment. The environment adds padding that
  pushes the graphic into the footline.
- Use photos with enough pixels: about 300 pixels per inch at the size shown, so roughly 2000 px
  wide for a photo across the whole slide. `pdfimages -list deck.pdf` shows each image's effective
  resolution (`x-ppi`). pdflatex ignores the rotation flag phone photos carry, so rotate the file
  itself (e.g. `magick photo.jpg -auto-orient photo.jpg`) rather than with `angle=`.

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

## Upgrading from 1.x

Version 2.0.0 sticks closer to standard Beamer, so a few things a 1.x deck may use are gone:

- `\setfullslideheight` is gone. Delete the line: `\fullslideheight` is now always available, as
  `0.75\textheight`. Change the share with `\renewcommand{\fullslidefraction}{0.8}`, in the
  preamble or inside a frame. See [Full-slide figures and images](#full-slide-figures-and-images).
- `\fullslidegap` is gone. Content now sits where Beamer places it.
- The theme no longer loads TikZ libraries or `calc`. Load the ones a deck uses, e.g.
  `\usetikzlibrary{positioning, tikzmark}`.
- The title page is Beamer's default title page. A deck that set the color `title page header`
  now sets `title` instead.
- The default R figure height in Quarto is `2.2` inches instead of `2.6`, so figures fit
  `\fullslideheight` without being scaled.

Older decks keep working as long as they keep their own copy of the 1.x theme: don't update a
finished deck.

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

The code in this repository is licensed under the [MIT License](LICENSE), with this exception:

- **Logos:** the logos in `_extensions/nmbu/gfx/` belong to their owners (NMBU, AACSB, funders and
  partners) and are not covered by the MIT License. Use them according to each owner's rules.

The theme started from [Beamer-NMBU by Eivysaur](https://github.com/Eivysaur/Beamer-NMBU) and still
follows its choice of colors for frame titles, lists and blocks. The idea for the progress bar comes
from ["Progress bar for latex-beamer"](https://tex.stackexchange.com/q/59742) on TeX.StackExchange. The NMBU color values come from
[NMBU's graphical profile](https://design.nmbu.no/artikler/node/2970).
