# Apartado 4. Análisis univariado

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** contexto estructurado, restricciones, formato de salida.

```text
Contexto: en el notebook ya tengo cargados los DataFrames pedidos (1 fila por pedido) e items
(1 fila por artículo). Variables:
- Cuantitativas: n_items (Int16, nulo en pedidos sin artículos), days_since_prior_order (Int8,
  nulo en primeros pedidos, tope 30), order_number (int16), order_hour_of_day (int8),
  reorder_rate (float64, proporción 0-1).
- Cualitativas: time_slot, day_name, customer_stage (category ordenadas), is_weekend (bool),
  department (category, en items).

Tarea: escribe dos funciones reutilizables.
1. resumen_cuantitativo(serie): devuelve un dict con n, media, mediana, moda, desv_estandar,
   minimo, maximo, rango, Q1, Q3, IQR y asimetria.
2. frecuencias(serie): devuelve un DataFrame con las frecuencias absolutas (value_counts) y el
   porcentaje (value_counts(normalize=True)), respetando el orden de las categorías.

Restricciones:
- Excluye los nulos sin rellenarlos.
- reorder_rate debe analizarse solo en pedidos recurrentes con artículos (en el primer pedido la
  recompra es imposible).
- Incluye también describe() de las variables cuantitativas, porque la guía lo pide.
Formato: código comentado y una tabla final con una fila por variable.
```

**Respuesta:** las funciones `resumen_cuantitativo()` y `frecuencias()` y la tabla `tabla_cuantitativas` de la sección "4.1 Variables cuantitativas" del notebook.

## Prompt 2

**Técnicas:** cadena de pensamiento (paso a paso), contexto estructurado, delimitadores.

```text
Estos son mis resultados reales del análisis univariado:

"""
variable                    media  mediana  moda  desv  Q1    Q3    asimetria
n_items                     10.10  8.00     5.0   7.54  5.00  14.00  1.56
days_since_prior_order      11.10  7.00     30.0  9.19  4.00  15.00  0.99
order_number                17.16  11.00    1.0   17.70 5.00  23.00  1.81
order_hour_of_day           13.45  13.00    10.0  4.22  10.00 16.00 -0.08
reorder_rate (recurrentes)  0.64   0.68     1.0   0.31  0.42  0.93  -0.52
"""

Explica paso a paso, para cada variable: (1) qué indica la relación entre media y mediana,
(2) qué dice la asimetría, (3) qué medida conviene reportar como valor típico y por qué.
Después redacta una interpretación de máximo 2 líneas por variable para mi notebook.
No uses cifras que no estén en la tabla.
```

**Respuesta:** la interpretación que está debajo de la tabla de variables cuantitativas del notebook. Puntos clave:
- En `n_items`, la media es mayor que la mediana por la asimetría positiva (1,56), así que la mediana (8) representa mejor el pedido típico.
- En `days_since_prior_order`, la moda de 30 es el valor tope ("30 días o más"), no un intervalo real.
- En `order_hour_of_day`, la distribución es casi simétrica alrededor de las 13 h.

## Verificación y ajustes

- Se ejecutaron las funciones y se compararon sus resultados con `describe()` en el mismo notebook: la media, los cuartiles, el mínimo y el máximo coinciden (por ejemplo, `n_items`: media 10,1, Q1 5, mediana 8, Q3 14).
- Se confirmó en la documentación de Pandas que `Series.skew()`, `Series.mode()` y `value_counts(normalize=True)` existen y hacen lo que dice la respuesta.
- Se ajustó la interpretación de `days_since_prior_order`. Una moda de 30 podría leerse como "los clientes compran cada mes", pero el diagnóstico de la EV05 muestra que 30 es el tope del registro, así que se explicó como "30 días o más".
- Todas las cifras de la interpretación están en las salidas de las celdas.
- **Evidencia:** sección "Momento 4. Análisis univariado" de `notebooks/analytical_report.ipynb`.
