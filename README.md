# Sustainability Tools

A collection of lightweight, browser-based tools for sustainability
reporting and communications. No backend, no build step, no dependencies —
each tool is a single HTML file that runs entirely client-side.

## Tools

### CSRD / ESRS Report Draft Generator
`csrd-generator/index.html`

A structured first-draft generator for CSRD sustainability statements,
organized by ESRS topical standard (General Disclosures, E1–E5, S1–S4, G1).
Users fill in a form per standard; the tool compiles the inputs into a
formatted report with a cover page, flags missing required fields, and
exports to PDF via the browser's print function.

**What it does:**
- Covers a representative set of commonly reported disclosure requirements
  per ESRS topical standard
- Tracks completion progress across all 11 sections
- Generates a formatted report view with a designed cover page
- Exports to PDF via print (no external PDF library required)

**What it isn't:** a compliance filing tool. It does not cover the full
mandatory datapoint set under CSRD (which runs to hundreds of items), and
output has not undergone assurance. It's a working first draft, meant to
be reviewed by a qualified sustainability or assurance professional before
publication — the tool states this directly in the generated report.

**Run locally:** download [csrd-generator/index.html](./csrd-generator/index.html) and open it in your browser.

### Herramientas para pymes (Spanish)
[`herramientas-pymes/`](./herramientas-pymes/) · [Open in the browser](https://thislucha.github.io/sustainability-tools/herramientas-pymes/)

Ten sustainability calculators for small businesses in Spain. Each one is a
single HTML file with its own design and a graphic that responds to the data.

- [Huella de carbono](./herramientas-pymes/huella-de-carbono.html)
- [Viajes de empresa](./herramientas-pymes/viajes-de-empresa.html)
- [Desplazamientos al trabajo](./herramientas-pymes/desplazamientos-al-trabajo.html)
- [Objetivo de reducción](./herramientas-pymes/objetivo-de-reduccion.html)
- [Placas solares](./herramientas-pymes/placas-solares.html)
- [Furgoneta eléctrica](./herramientas-pymes/furgoneta-electrica.html)
- [Iluminación LED](./herramientas-pymes/iluminacion-led.html)
- [Qué normas te afectan](./herramientas-pymes/normativa-de-sostenibilidad.html)
- [Impuesto al plástico](./herramientas-pymes/impuesto-al-plastico.html)
- [Umbral CBAM](./herramientas-pymes/umbral-cbam.html)

Emission factors come from MITECO (version 6, 2025 data) and the UK
Government 2026 conversion factors. Each page lists its formula, limits and
sources. Results are estimates, not an audit or legal or tax advice.

## Roadmap

Planned additions: a GRI-aligned report generator, a B Corp Impact
Assessment draft tool.

## Tech

Vanilla HTML/CSS/JS. No frameworks, no build step, no backend — each tool
is a single file that can be opened directly or hosted via GitHub Pages.

---
Built by [Luchi López Noriega](https://github.com/thislucha)
