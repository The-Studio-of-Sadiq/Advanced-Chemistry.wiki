# Figures

The book has **249 figures**. None are decorative clip-art. Each is computed from the equations and data in the text: wavefunctions from Hermite polynomials, spectra from the derived line positions, and Hartree–Fock and full-CI results from a small Gaussian-integral code.

## How they are made

```
figures/
├── scripts/
│   ├── figstyle.py      # shared style: palette, fonts, sizes, save()
│   ├── ch01.py … ch23.py
│   ├── spec01.py … spec14.py
│   └── appA.py … appE.py
├── ch01/ … ch23/        # generated PNGs (200 dpi)
├── spec01/ … spec14/
└── appA/ … appE/
```

- There is **one script per chapter**, and it writes every figure in that chapter.
- **All scripts share `figstyle.py`**: a colour-blind-safe Okabe–Ito palette, Computer Modern math labels and a white background. This gives the whole book one visual system.
- **Only numpy, scipy and matplotlib** are needed.

Regenerate everything, or only selected chapters:

```bash
python scripts/build-figures.py
python scripts/build-figures.py ch05 ch13
```

## How they appear in the text

Figures are numbered per chapter (Figure 5.2, A.1 …) and referred to in the prose. Each one is embedded with a relative link, which works on GitHub, in Obsidian and in the PDF:

```markdown
![Figure 5.2 — …](../figures/ch05/ho_wavefunctions.png)

*Figure 5.2 — caption …*
```

## Gallery

| | |
|---|---|
| ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch01/planck_rayleigh_jeans.png) **1** Planck vs Rayleigh–Jeans | ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch05/ho_wavefunctions.png) **5** Harmonic-oscillator wavefunctions |
| ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch06/radial_distributions.png) **6** Hydrogen radial distributions | ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch10/n2_o2_pes_levels.png) **10** N₂ and O₂ orbital levels |
| ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch12/frost_circles.png) **12** Frost circles | ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch13/franck_condon.png) **13** Franck–Condon principle |
| ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch15/vibrational_heat_capacity.png) **15** Vibrational heat capacity | ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch16/leps_h3_surface.png) **16** LEPS surface for H + H₂ |
| ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch18/orbital_correlation_butadiene.png) **18** Butadiene orbital correlation | ![](https://raw.githubusercontent.com/The-Studio-of-Sadiq/Advanced-Chemistry/main/figures/ch20/sabatier_volcano.png) **20** Sabatier volcano |

## Model figures

A few figures use chosen model parameters rather than fitted data, for example the Walsh diagram, the volcano plot and the Brønsted plot. Their captions say so.
