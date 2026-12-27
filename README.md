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
| `imprint.tex` | Imprint and dedication (book pp. iv-v) |
| `authors.tex` | About the Authors (p. vii) |
| `preface.tex` | Preface (pp. xv-xvi) |
| `notation.tex` | Notation (pp. xvii-xx) |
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
| `chapter11.tex` | 11 Open Systems (book pp. 277-304, scanned PDF pp. 299-326) |
| `chapter12.tex` | 12 Statistical Mechanics (book pp. 307-336, scanned PDF pp. 329-358) |
| `chapter13.tex` | 13 Thermal Properties of Solids (book pp. 337-358, scanned PDF pp. 359-380) |
| `chapter14.tex` | 14 Critical Phenomena; Higher-Order Phase Transitions (book pp. 359-385, scanned PDF pp. 381-407) |
| `chapter15.tex` | 15 Chemical Equilibrium (book pp. 386-412, scanned PDF pp. 408-434) |
| `chapter16.tex` | 16 Ideal-Gas Reactions (book pp. 413-432, scanned PDF pp. 435-454) |
| `chapter17.tex` | 17 Heterogeneous Systems (book pp. 433-457, scanned PDF pp. 455-479) |
| `appendixA.tex` | A Physical Constants (book p. 459, scanned PDF p. 481) |
| `appendixB.tex` | B Method of Lagrangian Multipliers (book pp. 460-461, scanned PDF pp. 482-483) |
| `appendixC.tex` | C Evaluation of the Integral of exp(-ax²) (book pp. 462-463, scanned PDF pp. 484-485) |
| `appendixD.tex` | D Riemann Zeta Functions (book pp. 464-465, scanned PDF pp. 486-487) |
| `appendixE.tex` | E Thermodynamic Definitions and Formulas (book pp. 466-470, scanned PDF pp. 488-492) |
| `bibliography.tex` | Bibliography (book pp. 471-472, scanned PDF pp. 493-494) |
| `answers.tex` | Answers to Selected Problems (book pp. 473-475, scanned PDF pp. 495-497) |
| `index.tex` | Index (book pp. 477-487, scanned PDF pp. 499-509) |
| `figures/figC-NN.tex` | The figures, redrawn in TikZ, one `tikzpicture` per file; `figC-PN.tex` are the figures of the problems (Fig. P6-1, ...) |
| `cover/` | A4 cover; the PDF is included as a full page |

The book is complete, from the imprint to the index. Page *n* of the book is page *n* + 22 of the scan; in the front matter, page *n* (roman) is page *n* of the scan. Left out are the half title, the blank pages, the printed table of contents (it is generated here) and the covers of the seventh edition.

The cover in `cover/` is that of the sixth edition; the scan, and so the text and the title page, is the seventh.

## Conventions

- **Page anchors:** `\origpage{n}` marks where page *n* of the printed book begins; the comment `% Source PDF NNN` beside it gives the page of the scan.
- **Equations** keep the printed numbers: `\eqn{1.7}`; `\er{1.7}` prints "(1.7)" and links to it. `\fr`, `\tr`, `\sr`, `\chr`, `\probr` do the same for figures, tables, sections, chapters and problems. `\wordeq{or}{...}` and `\wordeqn{or}{1.6}{...}` set a display with a word at the left margin.
- **Sections and problems:** `\sect{...}` numbers itself, with `\tmath{PV}{PV}` for mathematics in a title; `\problems`, then `\begin{problem}{1.1}`, with `parts` for (a), (b), ...
- **Symbols:** `\emf`, `\tension`, `\Ptot`, `\Mtot`, `\Hfield`, `\Bfield`, `\exitance` are the script letters of the book; `\vect{E}` is bold italic; `\pdc{V}{T}{P}` is the partial derivative of V by T at constant P; `\dbar Q` is the inexact differential; `\Rint{R}{i}{f}` and `\Roint{R}` are the open and closed integrals along a path R; `\vectw` is the bold velocity vector, `\gdeg` the bold degeneracy g, `\reacts` the double arrow of a chemical reaction, `\vect{G}` the Gibbs function of a whole heterogeneous system.
- **Figures** use the `scan` style, whose coordinates are the page points of the scan, enlarged by 1.2. Figures 6-3 and 6-4 are printed as two figures each; `\figcaptionpart{6-3}{a}{...}` and `\frp{6-3}{a}` are for these.
- **Footnotes** of the book carry a dagger (`\fn`); transcription notes carry an asterisk (`\ednote`; in a table or alignment `\ednotemark` and, after it, `\ednotetext`).
- **Appendices** follow `\bookappendices`; `\apr{B}` refers to an appendix, `\aeqn{C}{1}` and `\aer{C}{1}` number and quote its equations.
- **Index:** the entries keep the page numbers of the printed book; `\iref{34}{34--36}` links a number to the anchor `\origpage{34}`. `\idxentry{1}{...}` is a subentry. The "(*Cont.*)" lines at the page breaks of the book are left out.
- **Answers:** `\ans{1.1}{...}` links the number to the problem.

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
| p. 278 | (P_f, P_f):(4) and (P_t, T_i) | (P_f, T_f):(4) and (P_i, T_i) |
| p. 291 | ΔT = −0.0073 K, total 0.0096 K | The numbers given yield −0.0074 K and 0.0097 K |
| Table 11.2 | Δs in kJ/mol·K; P = 1.01 kPa; 21.00 (H₂O), 9.91 (Mg), 74.3 (Bi) | J/mol·K; 101 kPa; from Δh/T: 22.00, 9.71, 82.5 |
| p. 295 | the other n − 1 substances | N − 1 |
| Fig. 11-12 | the last variable in each chamber is n₁ | n_N |
| Problem 11.12(b) | s′_f − s′_i | s′_i − s′_f |
| p. 311 | degeneracy g_i for the levels 1 and 2 | g₁ and g₂ |
| p. 312, before (12.7) | N₁ ln g_i | N₁ ln g₁ |
| p. 313 | ln(g_i/N₁) in the first equation | ln(g₁/N₁) |
| p. 314 | Fig. 11-3(e) | Fig. 11-13(e) |
| p. 322 | e‴ in the sum of energies | ε‴ |
| pp. 328-329 | h/8m, and ln(h²/2m) | h²/8m, and ln(h²/8m) |
| p. 329, before (12.37) | Nε_i/V | N_iε_i/V |
| Problem 12.2 | ε_i in the radius; ε′ about 10⁻⁵ J | ε′; about 10⁻²⁰ J |
| Problems 12.7, 12.8 | λe^(−βε) ∓ 1 | λ⁻¹e^(βε) ∓ 1 with the multipliers of Sec. 12.2 |
| Eq. (13.2) | no N₀! in the denominator | N₀! belongs there, and the N₀ terms in ln Ω |
| p. 343 | ν_D and ν₀ | Both are ν_m |
| p. 344 | (Θ/T³) | (Θ/T)³ |
| Table 13.1 | 0.613, 0.869, 0.916 at T/Θ = 0.3, 0.6, 0.7 | Numerical integration gives 0.608, 0.874, 0.905 |
| Table 13.2 | LiF 422 K, LiCl 732 K | Interchanged |
| p. 353, U_e | 3N/V | 3N |
| p. 354 | c_e = 31 T/T_F, 0.74 J/mol·K | π²R/2 = 41 from the expression for C_e, 0.98 J/mol·K |
| Table 13.5 | b in 10⁻⁹ K⁻¹ | 10⁻⁹ K⁻⁴ |
| Problem 13.6(a) | coefficient 9 | 3 |
| p. 362 | order parameter plotted in Fig. 14-5 | Fig. 14-6 |
| Table 14.1 | c_{V=V} in the first two rows | c_{V=V_C} |
| Eqs. (14.8), (14.9) and the lines after them | ≤ | ≥; the relation of the exponents and Eq. (14.10) are correct |
| pp. 375, 377 | T/T_λ − 1 in K | A pure number |
| Eqs. (14.17), (14.18) | exponent −0.014, α = 0.014 | +0.014, α = −0.014; with the printed sign c_P would be negative |
| Table 14.4 | 10⁻³/mol·K and kJ/mol·K | 10⁻³ liter/mol·K and J/mol·K² |
| Problem 14.1 | − κ(dP/dT)_λ | + κ(dP/dT)_λ |
| Problem 14.2(b) | κ^(f) − β^(i) | κ^(f) − κ^(i) |
| p. 388 | wall permeable to B₁, left-hand piston to B₂ | Fig. 15-2 shows the reverse |
| p. 399 | (∂V)² | (δV)² |
| Problem 15.13(b) | V dP | P dV |
| Problems 15.16, 15.17 | A for the constituents | B in Table 15.1 |
| Table 16.1 | 0.310 in the second row | 0.301 |
| Table 16.2 | ρ₀ = 1.093 kg/m³ at all three pressures | Only the ratios ρ₀/ρ_e are meaningful |
| p. 418 | slope multiplied by 2.30R | −2.30R |
| Table 16.3 | K = 4.48 × 10⁻⁵ at 1561 K | 4.48 × 10⁻⁶ |
| Eq. (16.18) | Σ ΔG° | ΔG° |
| p. 427 | ε = ε₀ | ε = ε_e |
| p. 429 | 4.32 J/K | 4.44 J/K from the numbers given |
| Problem 16.15(c) | minus sign | Plus |
| p. 443 | "reading across pp. 444 and 445" | Here the right-hand part of the equations stands below the left-hand part |
| p. 451 | dn₁¹ | dn₁⁽¹⁾ |
| Appendix A | 1 eV = 1.602 × 10⁻²⁹ J | 10⁻¹⁹ J |
| Appendix C, last formula | α under the root | a |
| Appendix D, a_n for x⁴ | −(−1)ⁿ 8π²/n² | +(−1)ⁿ 8π²/n² |
| Table E.4 | (∂C_V/∂V) without a subscript | (∂C_V/∂V)_T |
| Notation | headings "Script capitals" and "Special symbols" misplaced; ς for the zeta function | Sorted here; ζ |
| Answers | 1.1, 1.7, 2.6, 3.2, 3.4, 4.17, 4.19, 4.22, 4.23, 5.1, 5.10, 5.13, 8.12, 10.9-10.11, 11.12, 12.2, 12.4, 16.11 | Do not agree with the numbers of the problems; the values that result are listed after the answers |

Slips of punctuation and obvious misspellings ("meaasured", "strucure", "resevoir", "potentail", "methed", "idential", "efficiences", "Hobbes" for Hobbs and "1/T³ law" for T³ law in the index, ...) are kept without a note.

## Verification

- Page anchors run without a gap from book page 3 to 487; pages 305-306 (title of Part II), 458 and 476 (blank) have none. All numbers are present once and in order: 392 equations in the chapters and 7 in the appendices, 169 sections, 163 figures (13 of them belong to problems), 45 numbered tables, 252 problems. Every reference to a chapter, section, equation, figure, table, problem or appendix finds its target.
- The index has 1002 entries with 1574 page references; it was written from the page images and compared line by line with an OCR of the single columns, and every reference finds its page. The answers that can be computed from the data of the problems were recalculated.
- The prose was compared word by word with an OCR of the scan, and the formulas, tables and numbers by eye with page images. It has not been proofread a second time from beginning to end; small subscripts and primes are where a misreading is most likely.
- Every figure was compiled and laid over the scan at the same scale. Axes, outlines and marked points agree with it to about 1 pt (0.35 mm); curves are smooth fits to points measured on the scan, and the marked points lie on them exactly. Labels are set in the text font and can be a little narrower than in the book.
- Gas dots, liquid dashes and hatching are partly generated: they are of the same kind and extent as in the book, not copied stroke by stroke. The shading of reservoirs, of the *PVT* surfaces (Figs. 5-5 and 9-4 to 9-7) and of the spheres (Figs. 5-9, 5-10 and 12-4) is a smooth gradient with the gray levels of the scan.
- Some curves are computed from the formula they illustrate, and so differ a little from the hand-drawn originals: Figs. 12-5 and 12-6 (Maxwell's function; up to 8 pt on the flanks of Fig. 12-5) and 13-3 (Debye's function; up to 2 pt). In Fig. 12-2 the line ln 7 is at its true height. In Fig. 14-15 the points of the dense chains cannot be told apart; discs of the printed size were fitted to the ink, and their number may be off by a few. In Figs. 11-7 and 11-8 the decimal points lost in the print ("0 5 MPa") are restored.
