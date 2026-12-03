# Coevaluación de exposiciones — GA-EXP-02 (ISR-701 Aplicaciones Distribuidas)

Informe de coevaluación de los equipos que expusieron en la sesión del [dd/mm/aaaa].

## Contenido

| Ruta | Descripción |
|---|---|
| `informe.tex` | Documento principal (empieza con la carátula) |
| `caratula.tex` | Carátula UTEQ compartida por el informe y la entrega del SGA |
| `img/logo_uteq.png` | Logo de la universidad usado en la carátula |
| `sga/entrega_sga.pdf` | Carátula de una página con el enlace al repo, para subir al SGA |
| `secciones/equipo1.tex` … `equipo3.tex` | Una sección por equipo observado |
| `informe.pdf` | PDF compilado |
| `hojas_campo/` | Foto de la hoja de campo manuscrita de cada equipo |

## Compilación

Requisitos: distribución LaTeX (TeX Live o MiKTeX) con `babel-spanish`, `xfp` y `tikz`.

```bash
git clone https://github.com/drivasp/coevaluacion-exp-isr701.git
cd coevaluacion-exp-isr701
pdflatex informe.tex
pdflatex informe.tex
```

Para la carátula del SGA, desde la raíz del repo:

```bash
pdflatex -output-directory=sga sga/entrega_sga.tex
```

El resultado es `informe.pdf`. La nota sugerida de cada equipo se calcula automáticamente con el macro `\notasugerida{n1}{n2}{n3}{n4}{n5}{n6}` según la fórmula de la guía:
`(10·D1 + 20·D2 + 15·D3 + 20·D4 + 25·D5 + 10·D6) / 4 × 0.1`.
