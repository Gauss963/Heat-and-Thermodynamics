# Heat-and-Thermodynamics

A LaTeX transcription of Mark W. Zemansky and Richard H. Dittman, *Heat and Thermodynamics: An Intermediate Textbook*, seventh edition (McGraw-Hill), re-set on A4 (the printed page is about 138 x 223 mm). The structure follows [Theory-of-Elasticity](https://github.com/Gauss963/Theory-of-Elasticity).

Compile with:

```
tectonic main.tex
```

## Structure

| File | Contents |
|---|---|
| `main.tex` | Preamble and macros, cover, title page, table of contents, part titles; inputs the chapters |
| `chapter1.tex` | 1 Temperature and the Zeroth Law of Thermodynamics (book pp. 3-28, scanned PDF pp. 25-50) |
| `chapter2.tex` | 2 Simple Thermodynamic Systems (book pp. 29-48, scanned PDF pp. 51-70) |
| `figures/figC-NN.tex` | The figures, redrawn in TikZ, one `tikzpicture` per file |
| `cover/` | A4 cover; the PDF is included as a full page |

Chapters 1 and 2 are done. Page *n* of the book is page *n* + 22 of the scan. The rest of the book, from Chapter 3 (book p. 49) on, and the front and back matter are not transcribed yet.

The cover in `cover/` is that of the sixth edition; the scan, and so the text and the title page, is the seventh.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan.
- **Equations** keep the printed numbers: `\eqn{1.7}`; `\er{1.7}` prints "(1.7)" and links to it. `\fr`, `\tr`, `\sr`, `\chr`, `\probr` do the same for figures, tables, sections, chapters and problems. `\wordeq{or}{...}` and `\wordeqn{or}{1.6}{...}` set a display with a word at the left margin.
- **Sections and problems:** `\sect{...}` numbers itself; `\problems`, then `\begin{problem}{1.1}`, with `parts` for (a), (b), ...
- **Symbols:** `\emf`, `\tension`, `\Ptot`, `\Mtot`, `\Hfield`, `\Bfield`, `\exitance` are the script letters of the book; `\vect{E}` is bold italic; `\pdc{V}{T}{P}` is the partial derivative of V by T at constant P.
- **Figures** use the `scan` style, whose coordinates are the page points of the scan, enlarged by 1.2.
- **Footnotes** of the book carry a dagger (`\fn`); transcription notes carry an asterisk (`\ednote`).

## Transcription notes

The printed readings are kept; these places carry an asterisked note in the text:

| Location | As printed | Note |
|---|---|---|
| Table 1.3 | ≈ 256.15, ≈ 252.85 °C | The minus signs are missing |
| Problem 1.8 | 491.67 R at the triple point | That is the ice point; the triple point is 491.688 R |
| Eq. (2.8) | minus sign | None with the tension counted positive, as in Eq. (2.10) and Problem 2.7 |
| p. 38, dL | (∂T/∂𝓕) at constant T | (∂L/∂𝓕) |
| p. 42 | "define a quality Z" | "quantity" seems to be meant |
| p. 42 | "It we limit ourselves" | "If" |
| p. 45 | **M** equals 𝓜/V "multiplied by the system's volume" | **M** equals 𝓜/V |
| Problem 2.6 | Y = 2.1 × 10⁶ Pa for nickel | About 2.1 × 10¹¹ Pa |
| Problem 2.7(c) | L³/L₀³ − 2 in the denominator | Parts (a) and (b) give + 2 |

Slips of punctuation are kept without a note.

## Verification

- Page anchors run without a gap from book page 3 to 48. All numbers are present once and in order: 32 equations, 27 sections, 9 figures, 5 tables, 21 problems.
- The prose was compared word by word with an OCR of the scan, and the formulas, tables and numbers by eye with page images. It has not been proofread a second time from beginning to end; small subscripts and primes are where a misreading is most likely.
- Every figure was compiled and set beside the scan at the same scale. The isotherms of Figs. 1-3 and 1-4 are smooth curves fitted to points measured on the scan (within 0.7 pt, about 0.25 mm), and the marked points lie on them exactly. The ice, crystals, water lines and dots of Figs. 1-5, 1-6, 1-8 and 2-1 are of the same kind and extent as in the book, not copied piece by piece.
