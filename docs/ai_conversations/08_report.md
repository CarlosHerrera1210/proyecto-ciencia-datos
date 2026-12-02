# Apartado 8. Informe analítico

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** rol, contexto estructurado, formato de salida, restricciones.

```text
Actúa como un analista de datos que redacta informes para un gerente de operaciones que no es
técnico.

Contexto:
- Proyecto: horario de compra y recompra en Instacart (EV09, análisis descriptivo).
- Fuente de cifras y textos: la sección "Hallazgos y recomendaciones" y las interpretaciones de
  las figuras 1 a 9 de notebooks/analytical_report.ipynb.
- Figuras: reports/figures/*.png (9 figuras ya exportadas).

Escribe reports/analytical_report.md con estas 10 secciones, en este orden:
1. Portada (proyecto, aprendiz, ficha, código de la evidencia, fecha)
2. Resumen ejecutivo
3. Contexto y pregunta analítica (subpreguntas y tipo de análisis)
4. Datos (fuente y confiabilidad, diccionario resumido, resumen de la limpieza)
5. Metodología (incluido el uso de IA)
6. Resultados (figuras numeradas, con título e interpretación)
7. Respuesta a la pregunta y hallazgos
8. Recomendaciones
9. Limitaciones y próximos pasos
10. Referencias (APA 7.ª)

Restricciones:
- El resumen ejecutivo no puede pasar de media página (unas 250 palabras) y debe decir la
  pregunta, la respuesta y las 3 recomendaciones principales.
- No agregues cifras que no estén en el notebook.
- Cada figura debe tener número, título, la imagen y una interpretación de 2 a 4 frases.
- Lenguaje claro, sin jerga estadística sin explicar.
```

**Respuesta:** el borrador de `reports/analytical_report.md` con las 10 secciones. Las figuras se enlazan como `figures/*.png` para que se vean en GitHub y en el PDF. La lista de referencias incluyó McKinney (2010), Hunter (2007), la documentación de pandas y matplotlib, el Manual de la APA, el asistente de IA y, como fuente del dataset, la página de la competencia de Kaggle "Instacart Market Basket Analysis".

## Prompt 2

**Técnicas:** autoverificación, formato de salida, restricciones.

```text
Revisa la lista de referencias del informe. Para cada referencia:
1. Comprueba que el DOI o la URL responden (no basta con que "parezcan" correctos).
2. Comprueba que el autor, el año y el título coinciden con lo que muestra la fuente.
3. Revisa el formato APA 7.ª: orden alfabético, cursivas en el título de la obra, DOI como
   https://doi.org/...
Si una referencia no se puede verificar, quítala o reemplázala por una fuente verificable.
No inventes datos de publicación.
Formato: tabla con referencia | cómo se verificó | resultado | acción.
```

**Respuesta (resumen):**

| Referencia | Cómo se verificó | Resultado | Acción |
|---|---|---|---|
| McKinney (2010), DOI 10.25080/Majora-92bf1922-00a | Petición HTTP al DOI | Responde (200) | Se mantiene |
| Hunter (2007), DOI 10.1109/MCSE.2007.55 | Petición HTTP al DOI | Redirige a IEEE | Se mantiene |
| pandas (Zenodo), DOI 10.5281/zenodo.3509134 | Petición HTTP al DOI | Redirige a Zenodo | Se mantiene |
| APA (2020), DOI 10.1037/0000165-000 | Petición HTTP al DOI | Redirige a APA | Se mantiene |
| Documentación de pandas y matplotlib; página de Claude Code | Petición HTTP | Responden (200) | Se mantienen |
| Kaggle, "Instacart Market Basket Analysis" | Petición HTTP a la URL de la competencia | **404**, mientras otra competencia de Kaggle sí responde (200) | Se quita: no se pudo verificar |
| Instacart, página oficial del dataset 2017 | Petición HTTP | 404 hoy; solo existe en Internet Archive | No se usa como fuente principal |
| Stanley, J. (2017). *3 million Instacart orders, open sourced* | Copia de Internet Archive (2026): título, autor y fecha (3 de mayo de 2017) | Verificada | Se usa como fuente original del dataset |

## Verificación y ajustes

- Se reemplazó la referencia de Kaggle por la publicación original de Instacart (Stanley, 2017). El autor, el título y la fecha se leyeron de la propia página y no de la memoria del asistente.
- En la sección 4 del informe, la fuente se describe como "la copia del dataset entregada en el curso (enlace en el README), que proviene de la publicación abierta de Instacart de 2017".
- Se contó el resumen ejecutivo: tiene 249 palabras y ocupa media página en el PDF.
- En el borrador las figuras seguían el orden de las subpreguntas, pero cada imagen lleva en su título la numeración del notebook («Figura N.»). Se reordenaron para que la figura N del informe sea la misma figura N del notebook.
- Se comprobó que las 9 figuras del informe están numeradas y tienen título e interpretación, y que cada una aparece como salida en el notebook.
- Se comprobó que el informe no tiene cifras que no estén en el notebook. Por ejemplo, el 34,7 % de domingo y lunes se tomó de `cifras_clave`.
- **Evidencia:** [`reports/analytical_report.md`](../../reports/analytical_report.md) y [`reports/analytical_report.pdf`](../../reports/analytical_report.pdf), sección 10 (Referencias).
