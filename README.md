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
| `chapter3.tex` | 3 Work (book pp. 49-71, scanned PDF pp. 71-93) |
| `chapter4.tex` | 4 Heat and the First Law of Thermodynamics (book pp. 72-105, scanned PDF pp. 94-127) |
| `chapter5.tex` | 5 Ideal Gas (book pp. 106-139, scanned PDF pp. 128-161) |
| `chapter6.tex` | 6 The Second Law of Thermodynamics (book pp. 140-167, scanned PDF pp. 162-189) |
| `chapter7.tex` | 7 The Carnot Cycle and the Thermodynamic Temperature Scale (book pp. 168-185, scanned PDF pp. 190-207) |
| `chapter8.tex` | 8 Entropy (book pp. 186-221, scanned PDF pp. 208-243) |
| `chapter9.tex` | 9 Pure Substances (book pp. 222-248, scanned PDF pp. 244-270) |
| `chapter10.tex` | 10 Mathematical Methods (book pp. 249-276, scanned PDF pp. 271-298) |
| `figures/figC-NN.tex` | The figures, redrawn in TikZ, one `tikzpicture` per file; `figC-PN.tex` are the figures of the problems (Fig. P6-1, ...) |
| `cover/` | A4 cover; the PDF is included as a full page |

Chapters 1 to 10 are done, that is, all of Part I except Chapter 11. Page *n* of the book is page *n* + 22 of the scan. The rest of the book, from Chapter 11 (book p. 277) on, and the front and back matter are not transcribed yet.

The cover in `cover/` is that of the sixth edition; the scan, and so the text and the title page, is the seventh.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan.
- **Equations** keep the printed numbers: `\eqn{1.7}`; `\er{1.7}` prints "(1.7)" and links to it. `\fr`, `\tr`, `\sr`, `\chr`, `\probr` do the same for figures, tables, sections, chapters and problems. `\wordeq{or}{...}` and `\wordeqn{or}{1.6}{...}` set a display with a word at the left margin.
- **Sections and problems:** `\sect{...}` numbers itself, with `\tmath{PV}{PV}` for mathematics in a title; `\problems`, then `\begin{problem}{1.1}`, with `parts` for (a), (b), ...
- **Symbols:** `\emf`, `\tension`, `\Ptot`, `\Mtot`, `\Hfield`, `\Bfield`, `\exitance` are the script letters of the book; `\vect{E}` is bold italic; `\pdc{V}{T}{P}` is the partial derivative of V by T at constant P; `\dbar Q` is the inexact differential; `\Rint{R}{i}{f}` and `\Roint{R}` are the open and closed integrals along a path R; `\vectw` is the bold velocity vector.
- **Figures** use the `scan` style, whose coordinates are the page points of the scan, enlarged by 1.2. Figures 6-3 and 6-4 are printed as two figures each; `\figcaptionpart{6-3}{a}{...}` and `\frp{6-3}{a}` are for these.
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
| p. 53, W_fi | ∫ P dV from V_f to V_i | A minus sign is missing |
| p. 54 | pressure along the x-axis, volume along the y-axis | Interchanged |
| p. 57 | 4 × 10⁻⁶ m³ and 1 × 10⁻⁶ m³ | 10⁻³ (4 liters and 1 liter); the result is not affected |
| p. 58 | 4.08 J | 0.0408 J |
| p. 66 | work is an extensive "coordinate" | "quantity" |
| Problem 3.4(b) | a = 1.4 × 10⁹ N·m⁴/mol | Of the order of 0.1 N·m⁴/mol² |
| Problem 3.11 | CuSo₄ | CuSO₄ |
| Problem 3.14 | Curie constant per unit volume in K/m³ | K |
| p. 78 | the gas in Fig. 4-4(a) "is forced to contract" | The arrow in the figure shows it expanding |
| p. 93 | "in notion" | "in motion" |
| p. 100, σ | I in the numerator | 𝓔I |
| Problem 4.9 | h′ = u′ + P′v | P′v′ |
| Problems 4.10(a), 4.18 | no equals sign | After đQ, and after T₁ − T₂; in 4.18 the sign is also reversed for outward flow |
| Problem 4.11(a) | (∂V/∂P)_V | (∂U/∂P)_V |
| Problem 4.12 | 𝓜²/C_C | μ₀𝓜²/C_C |
| Problem 4.13 | 0.427 kg falling 1 m warms 1 kg of water by 1 °C | 1 g |
| Problem 4.15 | κ′ | κ and a misplaced comma |
| Problem 4.20 | latent heat l in the text, L in the formula | The same quantity |
| Table 5.1 | 10¹⁸ and 10²⁷ in the headings of C and D | 10⁻¹⁸ and 10⁻²⁷ |
| p. 111 | sign of (Q + W)/n | Opposite to that of the difference plotted in Fig. 5-3 |
| p. 123 | (1/V)(ΔV/ΔP) as the compressibility | The minus sign is missing |
| p. 123 | c_V as the molar heat capacity | Per kilogram |
| p. 128 | distance between atoms about 50 diameters | Between 10 and 20, from the numbers given |
| Eq. (5.23) | v | w |
| Eq. (5.30) | PV = nKT | PV = NkT |
| p. 134 | van der Waals, 1881 | 1873 |
| Problem 5.9 | work done "by" the gas | The expressions give the work done on the gas |
| Problem 5.25 | L in the exponent | l |
| Problem 5.28 | ⟨w⟩² in the root-mean-square speed | ⟨w²⟩ |
| p. 147 | r_E = V₁/V₃ | Eq. (6.6) and the example hold for V₃/V₂; Problem 6.2 has the two interchanged |
| p. 155 | \|Q_L\| − \|Q_H\| = \|W\| | −\|W\| |
| Problem 6.1 | η^(γ−1) in the denominator | r^(γ−1) |
| Problem 6.3, Fig. P6-1 | arrow from 2 to 1 | The cycle runs from 1 to 2 |
| p. 174 | Q_H\| − \|W\| | The first bar is missing |
| Eq. (8.11) | + nR ln(P_f/P_i) | − nR ln(P_f/P_i) |
| p. 208 | "T not constant" | "S not constant" seems to be meant |
| p. 210 | 0.018 C_P | 0.019 C_P |
| Table 9.2 | pressures in MPa | kPa; the last digit of the temperature of oxygen is illegible in the scan and is supplied from Table 1.3 |
| Table 9.5 | v in kmol⁻¹; β = 96.3 at 175 K | 10⁻³ m³/kmol; about 103 from Eq. (9.17) |
| Table 9.6 | density 998.03 at 50 °C | 988.03 |
| p. 245 | C_V for the isobaric process | C_P |
| p. 253 | limits of the two integrals for W | With them the sign of W would be reversed |
| p. 258 | relation between ΔW_T and ΔU | Holds for the work done by the system and the decrease of U |
| p. 265 | V = 2 × 10⁻⁵ m³ | 1.5 × 10⁻⁵ m³ |
| p. 268 | 1/v² in the van der Waals equation | a/v² |
| Eq. (10.39) | a factor P | Superfluous |
| p. 271 | V in the T ds equations | v |
| Problem 10.4(a) | U = −T(∂A/∂T)_V | U = A − T(∂A/∂T)_V |
| Problem 10.13 | for any gas | Holds only for constant c_V |
| Problem 10.16(c) | β/v | B/v |

Slips of punctuation and obvious misspellings ("meaasured", "strucure", "resevoir", ...) are kept without a note.

## Verification

- Page anchors run without a gap from book page 3 to 276. All numbers are present once and in order: 211 equations, 117 sections, 90 figures (7 of them belong to problems), 21 tables, 162 problems. Every reference to an equation, figure, table, section or problem finds its target, except those to Chapters 11 to 17.
- The prose was compared word by word with an OCR of the scan, and the formulas, tables and numbers by eye with page images. It has not been proofread a second time from beginning to end; small subscripts and primes are where a misreading is most likely.
- Every figure was compiled and laid over the scan at the same scale. Axes, outlines and marked points agree with it to about 1 pt (0.35 mm); curves are smooth fits to points measured on the scan, and the marked points lie on them exactly. Labels are set in the text font and can be a little narrower than in the book.
- Gas dots, liquid dashes and hatching are partly generated: they are of the same kind and extent as in the book, not copied stroke by stroke. The shading of reservoirs, of the *PVT* surfaces (Figs. 5-5 and 9-4 to 9-7) and of the spheres (Figs. 5-9 and 5-10) is a smooth gradient with the gray levels of the scan.
