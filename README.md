#RO
# Calculator Antenă Verticală HF Scurtată – YO8RCD

Calculator web interactiv (HTML, CSS și JavaScript) pentru estimarea parametrilor unei antene verticale scurtate în benzile HF: lungimea teoretică $\lambda/4$, inductanța bobinei de încărcare (*base loading* sau *center loading*), numărul estimat de spire *air-core*, lungimea bobinei și contraponderea.

Calculatorul este disponibil online la adresa: https://yo8rcd.blogspot.com/2026/12/calculator-antena-verticala-hf-scurtata.html și 
https://yo8rcd.github.io/Calculator-Anten-Vertical-HF-Scurtat-/

## Conținut

- Selecție benzi HF și frecvență personalizată (MHz).
- Configurare înălțime radiator, poziție bobină, diametru *air-core* și pasul spirelor.
- Calcul orientativ pentru $\lambda/4$, inductanță ($\mu\text{H}$), reactanță $X_L$, spire, lungimea bobinei și contrapondere ($\lambda/4$ sau `2 × λ/8`).
- Schemă SVG actualizată dinamic.



## Autor

YO8RCD

## Licență

Acest proiect este licențiat sub licența **MIT** — consultați fișierul `LICENSE` din depozit pentru detalii complete.
----------------------------------------------------------------------------------------------------------------------------------------



#EN
# Shortened HF Vertical Antenna Calculator – YO8RCD

Interactive web calculator (HTML, CSS, and JavaScript) for estimating the parameters of a shortened vertical antenna across HF bands: theoretical $\lambda/4$ length, loading coil inductance (*base loading* or *center loading*), estimated *air-core* turns, coil length, and counterpoise.

## Contents

- HF band selection and custom frequency input (MHz).
- Configuration for radiator height, coil position, *air-core* diameter, and turn pitch.
- Rough estimates for $\lambda/4$, inductance ($\mu\text{H}$), reactance $X_L$, turns, coil length, and counterpoise ($\lambda/4$ or `2 × λ/8`).
- Dynamically updated SVG diagram.

  The calculator is available online at (It allows for translation into any language): https://yo8rcd.blogspot.com/2026/12/calculator-antena-verticala-hf-scurtata.html

## Technical Formulas

Let $f$ be the operating frequency in $\text{MHz}$, $h$ the physical radiator height in $\text{m}$, $D$ the air-core coil diameter in $\text{cm}$, and $p$ the center-to-center turn pitch in $\text{cm}$.

- **Quarter-wave vertical length** (velocity factor $0.95$):

$$L_{\lambda/4} = \frac{300}{f} \times 0.25 \times 0.95 \text{ [m]}$$

- **Required inductance**:

$$L = \frac{X_L}{2 \pi f} \text{ [}\mu\text{H}\text{]}$$

- **Air-core coil turns and length** (with coil radius $R = D / 2$ in $\text{cm}$ and coil length $\ell = N \cdot p$ in $\text{cm}$, where $N$ is solved iteratively until $L_{\text{est}}(N) \ge L$):

$$L_{\text{est}}(N) = \frac{R^2 N^2}{22.8 R + 25.4 \ell} \text{ [}\mu\text{H}\text{]}$$

## Author

YO8RCD

## License

This project is licensed under the **MIT** license — see the `LICENSE` file in the repository for full details.
