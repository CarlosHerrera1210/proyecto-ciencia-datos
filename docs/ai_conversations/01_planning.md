# Apartado 1. Planteamiento: pregunta analítica y subpreguntas

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** rol, contexto estructurado, restricciones, formato de salida, delimitadores.

```text
<rol>
Actúa como analista de datos senior que asesora proyectos de ciencia de datos de aprendices del SENA.
</rol>

<contexto>
Proyecto: horario de compra y recompra en Instacart.
Pregunta analítica (EV02): ¿Qué patrones descriptivos se observan en los pedidos y artículos de
Instacart, en particular en el horario de compra y la recompra de productos?
Dataset procesado (data/processed/):
- orders_consolidated.parquet (1 fila por pedido): order_id, user_id, order_number, order_dow,
  order_hour_of_day, days_since_prior_order, is_first_order, day_name, time_slot, is_weekend,
  customer_stage, prior_interval, n_items, n_reordered, n_departments, reorder_rate, has_items.
- order_items.parquet (1 fila por artículo): order_id, product_id, canonical_product_id,
  add_to_cart_order, reordered, aisle, department.
- products.parquet: product_id, product_name, aisle_id, department_id, canonical_product_id, aisle, department.
</contexto>

<instruccion>
Divide la pregunta analítica en 3 a 5 subpreguntas que se puedan responder SOLO con estas columnas,
e indica el tipo de análisis (descriptivo, diagnóstico, predictivo o prescriptivo).
</instruccion>

<restricciones>
- No uses columnas que no estén en la lista.
- No propongas análisis que repitan los laboratorios o retos de Instacart del curso
  (por ejemplo, el top 20 de productos o el primer producto añadido al carrito).
</restricciones>

<formato>
Una tabla con las columnas: Subpregunta | Variables | Operación de Pandas | Gráfica sugerida.
Debajo, una línea con el tipo de análisis y su justificación.
</formato>
```

**Respuesta (primera versión):**

| Subpregunta | Variables | Operación de Pandas | Gráfica sugerida |
|---|---|---|---|
| 1. ¿En qué días y horas se concentran los pedidos? | `order_dow`, `order_hour_of_day`, `time_slot` | `value_counts()`, `pivot_table()` | Barras y mapa de calor |
| 2. ¿Cambia el tamaño de la canasta según la franja y el tipo de día? | `n_items`, `time_slot`, `is_weekend` | `groupby().agg()` | Diagrama de caja |
| 3. ¿Cómo varía la recompra según la etapa del cliente y el intervalo entre pedidos? | `reorder_rate`, `customer_stage`, `days_since_prior_order` | `pivot_table()` | Barras agrupadas y líneas |
| 4. ¿Influye la hora del pedido en la recompra? | `order_hour_of_day`, `reorder_rate` | `corr()` | Dispersión |
| 5. ¿Qué departamentos concentran los artículos y la recompra? | `department`, `reordered` | `groupby().agg()` | Barras horizontales |

Tipo de análisis: **descriptivo**, porque la pregunta busca patrones observados y no predicciones ni causas.

## Prompt 2

**Técnicas:** autoverificación o crítica, refinamiento iterativo.

```text
Revisa tu tabla de subpreguntas con estos criterios y corrígela:
1. ¿Alguna subpregunta se solapa con otra y podría unirse?
2. ¿Cada variable existe exactamente con ese nombre en las columnas que te di?
3. ¿Alguna gráfica no corresponde al tipo de variable (cuantitativa o cualitativa)?
Devuelve la tabla final con un máximo de 4 subpreguntas y una lista de los cambios que hiciste.
```

**Respuesta:**

Cambios:
- La subpregunta 4 (hora y recompra) se solapa con la 3, porque ambas explican la recompra. Se unen en una sola: "¿Cómo varía la recompra según la etapa del cliente, el intervalo entre pedidos y la hora?".
- Todas las variables existen con esos nombres.
- A la subpregunta 2 se añade un histograma para la distribución de `n_items` (cuantitativa discreta), además del diagrama de caja por categoría.

La tabla final, con las subpreguntas SP1 a SP4, es la del notebook.

## Verificación y ajustes

- Se comprobó en `orders_consolidated.parquet` y `order_items.parquet` que todas las columnas de la tabla existen. Lo confirma el `assert` contra el diccionario de la celda "Validación de la carga".
- Se aceptó unir las subpreguntas 3 y 4: así la respuesta sobre la recompra queda en un solo lugar y la correlación con la hora sirve de evidencia dentro de SP3.
- Se revisó que ninguna subpregunta sea un top de productos ni el análisis del primer artículo del carrito, que son parte de los retos de Instacart del curso.
- **Evidencia:** sección "Momento 2. Planteamiento" de `notebooks/analytical_report.ipynb` y sección 3 de `reports/analytical_report.md`.
