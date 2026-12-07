# AGENTS.md — memoria persistente del proyecto R

Este archivo se carga al inicio de cada conversación del asistente en esta
carpeta. Es contexto del proyecto: léelo antes de proponer cambios y mantenlo
actualizado cuando cambien las convenciones, los datos o las instrucciones.

## Qué es este proyecto

Proyecto de RStudio para el curso **CAP 3330 – Programming R for Statistics
(Fall 2026)**. Trabajo en **R 4.5** con R Markdown (`.Rmd`) organizado por
módulos, prácticas y entregas.

- Archivo de proyecto: `RProject_CAP330_Fall2026.Rproj`
- Codificación: **UTF-8**, 2 espacios por tabulación (según el `.Rproj`)
- Librería R del usuario: `C:\Users\acast\AppData\Local\R\win-library\4.5`
- El workspace ya está marcado como confiable para Posit Assistant.

## Estructura

```
Module 001/ … Module 005/   Apuntes y prácticas de cada módulo
practices/                  Ejercicios extra (dplyr, ggplot)
Assignment_1/ … Assignment_4/  Entregas (.Rmd, .html, enunciados PDF)
my_first_notebook.Rmd       Primer cuaderno
upload github.R             Script auxiliar
*.pdf, *.pptx, *.txt        Material del curso (solo lectura)
```

## Convenciones de código

- Usa **tidyverse** y el pipe nativo `|>`. Carga los paquetes en un chunk
  inicial con `include=FALSE`, p. ej. `library(tidyverse)`.
- Nombres de objetos en `snake_case`. Las variables categóricas deben ser
  `factor` explícito cuando el análisis lo requiera (ANOVA, agrupaciones).
- Usa rutas **relativas a la raíz del proyecto**, p. ej.
  `read_csv("Module 005/Boston.csv")`. No escribas rutas absolutas de OneDrive
  en los `.Rmd`.
- Para gráficos usa **ggplot2** salvo que el enunciado pida explícitamente
  base R. Añade títulos y ejes con nombre.
- **No modifiques ningún ejercicio del profesor.** Los `.Rmd`, `.html`,
  `.pdf`, `.pptx`, `.csv` y los enunciados son **solo lectura**.
- Si hay que resolver o practicar un ejercicio, trabaja sobre una **copia
  nueva** (por ejemplo `Nombre_ejercicio_respuesta.Rmd`) y deja intacto el
  archivo original.
- Comenta el porqué de los pasos estadísticos (supuestos, interpretación), no
  solo el código.
- **No modifiques** los `.csv` de datos originales. Si necesitas limpiar datos,
  crea un objeto nuevo (`df_clean`).
- **No regeneres** `.html` / `.nb.html` / `.docx` salvo petición explícita:
  son artefactos ya entregados.
- No edites los PDF, PPTX ni el transcript del curso; son material de lectura.

## Esquemas de datos (CSV incluidos)

| Archivo | Columnas |
|---|---|
| `Assignment_2/Pigs_Weights.csv` | `Diet` (cat), `Weight` (num) |
| `Assignment_3/Biomass.csv` | `biomass` (num), `fertilizer` (num), `irrigation` (cat) |
| `Assignment_3/Filament.csv` | `strength` (num), `diameter` (num), `machine` (cat) |
| `Module 003/Batteries.csv` | `battbrand` (cat), `battlife` (num) |
| `Module 004/BatteriesTemperature.csv` | `lifetime` (num), `material` (cat), `temperature` (num) |
| `Module 004/growth.csv` | `supplement` (cat), `diet` (cat), `gain` (num) |
| `Module 005/Boston.csv` | `crim, zn, indus, chas, nox, rm, age, dis, rad, tax, ptratio, lstat, medv` (num; `medv` es la variable respuesta) |
| `Module 005/Credit_modified.csv` | `ID, Income, Limit, Rating, Cards, Age, Education` (num), `Gender, Student, Married` (cat), `Balance` (num) |

Notas: varios CSV tienen cabeceras entre comillas y algunos valores de texto
con espacios iniciales (p. ej. `" Male"` en `Credit_modified.csv`); usa
`mutate(across(where(is.character), str_trim))` si haces agrupaciones.

## Instrucciones específicas

- **Regla prioritaria:** no modificar ningún ejercicio, enunciado, dato ni
  entrega del profesor. Solo lectura. Cualquier cambio se propone primero y se
  aplica únicamente con confirmación explícita del usuario.
- El agente por defecto es `rstudio` (R, RStudio, Quarto, estadística).
- El MCP `r-btw` está conectado: úsalo para inspeccionar la sesión R, paquetes
  y datos en vivo antes de dar recomendaciones.
- En el chat de RStudio, cambia de modelo escribiendo **sin barra inicial**:
  `modelo pro` (DeepSeek Pro, pago), `modelo flash` (gratis), `modelo pago`,
  o `modelos` para ver las opciones. `/models` es solo del TUI de terminal y
  aquí muestra “No matches”.
- Antes de dar por terminado un cambio en una **copia** de un `.Rmd`, verifica
  que los chunks sean ejecutables desde la raíz del proyecto y que no se hayan
  alterado los datos ni los archivos originales.
- Si una entrega parece completa, no la sobrescribas: propón cambios
  concretos y espera confirmación.
