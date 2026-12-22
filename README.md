# Examen de las Unidades I y II – Aplicaciones Distribuidas (ISR-701)

- **Universidad:** Universidad Técnica Estatal de Quevedo (UTEQ)
- **Carrera:** Software – Paralelo B
- **Estudiante:** Macias Vasquez Cesar Abrahan
- **Cédula:** 1250503305
- **Docente:** Gleiston Cicerón Guerrero Ulloa
- **Repositorio:** https://github.com/CesarMacias007/EvaluaciondeAPP-DISTRIBUIDA

## Instrucciones de compilación

### Archivo principal
- `Plantilladedatos.tex`

### Compilador
- `pdflatex` (distribución MiKTeX o TeX Live)

### Dependencias
Paquetes LaTeX requeridos por el preámbulo de la plantilla:
- `babel` (`spanish,es-noquoting`)
- `inputenc` (`utf8`)
- `fontenc` (`T1`)
- `lmodern`
- `microtype`
- `geometry`
- `xcolor`
- `graphicx`
- `booktabs`
- `array`
- `tabularx`
- `enumitem`
- `fancyhdr`
- `lastpage`
- `needspace`
- `tcolorbox` (`most`)
- `tikz` (librerías `positioning`, `arrows.meta`, `shapes.geometric`)
- `hyperref` (`hidelinks`)

### Orden de comandos para compilar
Desde la raíz del repositorio, ejecutar `pdflatex` **dos veces** para generar correctamente las referencias de páginas (`Página X de Y` con `lastpage`):

```bash
pdflatex -interaction=nonstopmode Plantilladedatos.tex
pdflatex -interaction=nonstopmode Plantilladedatos.tex
```

### Salida esperada
- `Plantilladedatos.pdf`

---

## Archivo de carátula para entrega en SGA (`entrega.tex`)

> **Nota:** Este cambio corresponde únicamente a la creación del archivo de carátula (`entrega.tex` / `entrega.pdf`) para subir la entrega de la tarea al SGA, sin modificar las respuestas del examen en `Plantilladedatos.tex`.

### Archivo
- `entrega.tex` (requiere la imagen `logo_uteq.png` en la raíz del repositorio)

### Orden de comandos para compilar la carátula
```bash
pdflatex -interaction=nonstopmode entrega.tex
pdflatex -interaction=nonstopmode entrega.tex
```

### Salida esperada
- `entrega.pdf`