# Apartado 6. Visualización de datos

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** generación de alternativas, cadena de pensamiento (paso a paso), contexto estructurado.

```text
Quiero mostrar en una sola figura cómo se reparten 478.952 pedidos por día de la semana (7 categorías
ordinales, day_name) y por hora del día (24 valores, order_hour_of_day).

Propón 3 formas distintas de visualizarlo. Para cada una explica paso a paso:
1. qué tipo de gráfica es y qué variables pone en cada eje;
2. qué se ve bien y qué se pierde;
3. si es adecuada según el tipo de variable (ordinal x discreta).
Al final recomienda una y justifica la elección en 2 líneas.
```

**Respuesta (resumen):**

| Alternativa | Qué se ve bien | Qué se pierde |
|---|---|---|
| Barras agrupadas (24 grupos x 7 barras) | Valores exactos por día | 168 barras: ilegible |
| 7 líneas (una por día) sobre las 24 horas | La forma del día | Las líneas se cruzan y tapan los picos |
| Mapa de calor día x hora (`imshow` sobre un `pivot_table`) | Los dos ejes a la vez, picos y vacíos | Valores exactos (se complementa con una tabla) |

Recomendación: **mapa de calor**. Muestra en una sola vista dónde se concentran los pedidos en las dos dimensiones, y la tabla `resumen_dia` aporta los valores exactos.

## Prompt 2

**Técnicas:** refinamiento iterativo, restricciones, formato de salida.

```text
Bien, usemos el mapa de calor. Ahora ajusta TODAS las figuras del notebook a estas reglas:
- Título en español numerado: "Figura N. ...".
- Ejes con etiqueta y unidad entre paréntesis, por ejemplo "Artículos por pedido (unidades)" o
  "Pedidos (miles)".
- Leyenda solo cuando haya más de una serie o líneas de referencia.
- Guarda cada figura con plt.savefig() en reports/figures/ con un nombre en inglés
  (por ejemplo orders_by_hour.png), dpi=150 y bbox_inches='tight', mediante una función
  guardar_figura(fig, archivo, tipo) que además registre el tipo de gráfica.
- En el histograma de días desde el pedido anterior resalta las barras de 7 y 30 días.
- En el diagrama de caja usa dos colores (entre semana y fin de semana) y oculta los atípicos,
  porque se analizan aparte.
- En la dispersión dibuja una muestra de 5.000 clientes con random_state=42 y superpone la curva
  de promedios.
Usa solo matplotlib.
```

**Respuesta:** la función `guardar_figura()` y el código de las figuras 1 a 9 del notebook.

## Verificación y ajustes

- Se abrieron las 9 imágenes de `reports/figures/` para revisar el título, los ejes, las unidades y la leyenda, y que no hubiera textos superpuestos.
- Se comprobó que cada gráfica corresponde al tipo de variable, según la tabla de la EV08:
  - histograma para cuantitativas discretas (figuras 1 y 3);
  - barras para la hora y para los departamentos (figuras 2 y 4);
  - mapa de calor para dos variables ordinales (figura 5);
  - diagrama de caja para una cuantitativa frente a una cualitativa (figura 6);
  - barras agrupadas para dos cualitativas y una tasa (figura 7);
  - líneas para una tasa a lo largo de los días (figura 8);
  - dispersión para dos cuantitativas (figura 9).
- La dispersión usa una muestra de 5.000 clientes solo para que el dibujo se lea. La correlación se calcula con los 140.514 clientes, y así lo indica la leyenda.
- La celda "Figuras exportadas" comprueba con `assert` que existen 9 figuras de 8 tipos distintos. La guía pide como mínimo 5 figuras de 3 tipos.
- **Evidencia:** carpeta `reports/figures/` y celda "Figuras exportadas" de `notebooks/analytical_report.ipynb`.
