# Calculator Antenă Verticală HF Scurtată – YO8RCD

Calculator web interactiv (HTML, CSS și JavaScript, fără dependențe externe) pentru estimarea parametrilor unei antene verticale scurtate în benzile de radioamator HF: lungimea teoretică a verticalei $\lambda/4$, inductanța bobinei de încărcare (*base loading* sau *center loading*), numărul estimat de spire *air-core*, lungimea bobinei și lungimea contraponderii.

## Funcționalități

- **Selecție rapidă a benzilor HF** (80m, 60m, 40m, 30m WARC, 20m, 17m WARC, 15m, 12m WARC, 10m) plus mod de **frecvență personalizată** (în MHz).
- **Configurare geometrie radiator și bobină:**
  - Înălțimea radiatorului disponibil (m).
  - Poziția bobinei de încărcare: la bază (*base loading*) sau la mijloc (*center loading*).
  - Diametrul bobinei *air-core* (cm) și pasul spirelor (mm, centru la centru).
- **Estimări orientative afișate în timp real:**
  - Verticală $\lambda/4$ teoretică (factor de viteză `0.95`) și procentul înălțimii curente față de $\lambda/4$.
  - Inductanța bobinei ($\mu\text{H}$) și reactanța inductivă $X_L$ ($\Omega$).
  - Numărul estimat de spire *air-core* și lungimea fizică a bobinei (cm).
  - Contrapondere $\lambda/4$ și varianta alternativă `2 × λ/8`.
- **Diagramă SVG dinamică** care actualizează valorile și poziția bobinei de încărcare în funcție de parametrii aleși.

## Utilizare și găzduire

1. Plasează fișierul `index.html` în rădăcina repository-ului GitHub.
2. Activează **GitHub Pages** din *Settings → Pages* (selectând ramura și folderul dorit, de regulă `main` / `/ (root)`).
3. Deschide adresa publicată `https://<utilizator>.github.io/<nume-repository>/` în browser sau încorporeaz-o într-o postare pe **Blogger** folosind un element `<iframe>`:

```html
<div style="width: 100%; max-width: 720px; margin: 16px auto;">
  <iframe
    src="https://<utilizator>.github.io/<nume-repository>/"
    title="Calculator Antenă Verticală HF Scurtată – YO8RCD"
    style="width: 100%; height: 820px; border: 0; border-radius: 10px; display: block;"
    loading="lazy">
  </iframe>
</div>
