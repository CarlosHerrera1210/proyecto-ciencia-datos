<div class="portada" markdown="1">

# Horario de compra y recompra en Instacart

## Informe analítico

**Proyecto final:** informe analítico con apoyo de inteligencia artificial

**Aprendiz:** Carlos Eduardo Herrera Sibaja

**Programa:** Análisis y Desarrollo de Software

**Ficha:** 3223873

**Código de la evidencia:** GA1-220501094-01-AA1-EV09

**Fecha:** 02/12/2026

**Repositorio:** https://github.com/CarlosHerrera1210/proyecto-ciencia-datos

</div>

## 2. Resumen ejecutivo

Este informe analiza 478.952 pedidos y 4.545.007 artículos de Instacart, un servicio de compras de supermercado en línea, para responder: **¿qué patrones se observan en el horario de compra y en la recompra de productos?**

**Respuesta.** La compra es diurna y estable: el 80,4 % de los pedidos se hace entre las 6 y las 17 h, con el pico a las 10 h. El domingo por la tarde y el lunes por la mañana son los momentos de más volumen. La recompra es la norma: el 63,1 % de los artículos de los pedidos recurrentes ya se había comprado antes. Esa recompra no depende de la hora (correlación de −0,03). Depende de tres factores:

- **La historia del cliente:** pasa del 36,9 % en los pedidos 2 a 4 al 77,1 % desde el pedido 15.
- **El ritmo de compra:** es del 69,6 % cuando el cliente vuelve a los 7 días y del 45,6 % cuando tarda 30 días o más.
- **El tipo de producto:** los frescos y los lácteos tienen la recompra más alta.

**Recomendaciones principales:**

1. Reforzar la capacidad de preparación y entrega entre las 9 y las 16 h, sobre todo el domingo y el lunes.
2. Acompañar a los clientes en sus pedidos 2 a 4, la etapa en la que se forma el hábito de recompra.
3. Enviar recordatorios a los 6-7 días del último pedido y activar campañas de reactivación cuando un cliente supera los 30 días sin comprar.

## 3. Contexto y pregunta analítica

Instacart publicó en 2017 una muestra anónima de pedidos de supermercado en línea (Stanley, 2017). Para una operación de este tipo es importante saber **cuándo** llegan los pedidos, para planificar personal y entregas, y **qué tanto repiten** los clientes, para diseñar acciones de fidelización. Este proyecto se desarrolló en tres etapas:

- diagnóstico de calidad (EV04);
- limpieza y estructuración (EV07);
- análisis e informe (EV09).

**Pregunta analítica:** ¿Qué patrones descriptivos se observan en los pedidos y artículos de Instacart, en particular en el horario de compra y la recompra de productos?

| Subpregunta | Variables principales |
|---|---|
| **SP1.** ¿En qué días y horas se concentran los pedidos? | `order_dow`, `order_hour_of_day`, `time_slot` |
| **SP2.** ¿Cambia el tamaño de la canasta según la franja horaria y el tipo de día? | `n_items`, `time_slot`, `is_weekend` |
| **SP3.** ¿Cómo varía la recompra según la etapa del cliente, el intervalo entre pedidos y la hora? | `reorder_rate`, `customer_stage`, `days_since_prior_order` |
| **SP4.** ¿Qué departamentos concentran los artículos y la recompra? | `department`, `reordered` |

**Tipo de análisis:** descriptivo. El informe describe cuándo se compra y cuánto se recompra. No busca predecir el comportamiento ni demostrar causas.

## 4. Datos

### 4.1 Fuente y confiabilidad

Los datos son la copia del dataset de Instacart entregada en el curso; el enlace de descarga está en el README del repositorio. Esa copia proviene de la publicación abierta de Instacart de 2017 (Stanley, 2017) y tiene cinco archivos CSV:

- pedidos;
- artículos de cada pedido;
- productos;
- pasillos;
- departamentos.

La fuente es confiable para un análisis descriptivo: la publicó la propia empresa y el diagnóstico de calidad (EV04) no encontró claves huérfanas ni valores fuera de rango. Sus límites se explican en la sección 9.

### 4.2 Diccionario de datos (variables usadas)

| Variable | Descripción | Tipo estadístico | Unidad |
|---|---|---|---|
| `order_hour_of_day` | Hora del pedido | Cuantitativa discreta | horas (0-23) |
| `day_name` | Día de la semana (0 = domingo) | Cualitativa ordinal | día |
| `time_slot` | Franja: madrugada (0-5 h), mañana (6-11 h), tarde (12-17 h), noche (18-23 h) | Cualitativa ordinal | — |
| `is_weekend` | Pedido en sábado o domingo | Cualitativa nominal (dicotómica) | — |
| `order_number` | Número del pedido en la historia del cliente | Cuantitativa discreta | pedidos |
| `customer_stage` | Etapa del cliente: primer pedido, pedidos 2-4, 5-14 y 15+ | Cualitativa ordinal | — |
| `days_since_prior_order` | Días desde el pedido anterior (tope de 30) | Cuantitativa discreta | días |
| `n_items` | Artículos del pedido | Cuantitativa discreta | artículos |
| `reorder_rate` | Proporción de artículos recomprados del pedido | Cuantitativa continua | proporción (0-1) |
| `reordered` | El cliente ya había comprado el producto | Cualitativa nominal (dicotómica) | — |
| `department` | Departamento del producto | Cualitativa nominal | — |

El diccionario completo, con 29 variables y su tipo en Pandas, está en el notebook `notebooks/analytical_report.ipynb`. Allí, un `assert` comprueba que las columnas y los tipos cargados coinciden con él.

### 4.3 Resumen de la limpieza

| Problema detectado (EV04) | Acción aplicada (EV07) |
|---|---|
| 15 pedidos duplicados | Se eliminaron: 478.967 → 478.952 pedidos |
| 28.817 nulos en `days_since_prior_order` | Se conservaron, porque son exactamente los primeros pedidos; se creó `is_first_order` |
| 836 nulos en `add_to_cart_order` | Se conservaron: son artículos que superan la posición 64 del carrito |
| 1.258 nombres de producto nulos y categoría `missing` | Se rellenaron con `unknown product` y se renombró la categoría a `unclassified` |
| Nombres con mayúsculas y espacios inconsistentes | Se normalizaron (419 nombres corregidos) |
| Tipos de dato pesados | Se ajustaron los tipos: `order_products` pasó de 138,7 a 47,7 MB |

Además se crearon las variables de franja horaria, fin de semana, etapa del cliente e intervalo, y se consolidó una tabla con una fila por pedido. Antes del análisis, el notebook comprueba con `assert` que las siete acciones de limpieza están aplicadas.

## 5. Metodología

1. **Carga y validación.** Se cargaron los tres archivos Parquet procesados con rutas relativas. Luego se revisaron `shape`, `dtypes` e `info()` y se validaron contra el diccionario.
2. **Análisis univariado.** Para las variables cuantitativas se calcularon media, mediana, moda, desviación estándar, cuartiles, rango intercuartílico (IQR) y asimetría. Para las cualitativas se calcularon frecuencias absolutas y relativas.
3. **Análisis bivariado y por segmentos.** Se usaron `groupby`, `agg` y `pivot_table` por día, hora, franja, tipo de día, etapa del cliente y departamento. La tasa de recompra de cada grupo se calcula como artículos recomprados entre artículos totales, y solo con los pedidos recurrentes, porque en el primer pedido no puede haber recompra.
4. **Atípicos y correlación.** Los atípicos del tamaño de la canasta se identificaron con la regla Q3 + 1,5 × IQR. Se calcularon las correlaciones de Pearson y de Spearman, que mide relaciones crecientes aunque no sean lineales.
5. **Visualización.** Se hicieron 9 figuras de 8 tipos con matplotlib (Hunter, 2007), exportadas a `reports/figures/`. Los datos se manipularon con pandas (McKinney, 2010; The pandas development team, 2026).
6. **Uso de inteligencia artificial.** Se usó Claude Code con el modelo Claude Opus 5.5 (Anthropic, 2026) en los 11 apartados del proyecto:
    - planteamiento;
    - código de análisis y depuración de errores;
    - redacción de interpretaciones;
    - revisión de este informe.

    Cada prompt, la técnica usada y la verificación hecha están en la bitácora `prompts.md`, y las conversaciones están en `docs/ai_conversations/`. Todas las cifras se comprobaron contra las salidas del notebook, y las referencias contra su DOI o su URL.

## 6. Resultados

Las figuras conservan la numeración del notebook `notebooks/analytical_report.ipynb`, donde cada una aparece como salida de su celda.

### 6.1 Análisis univariado

![Figura 1](figures/basket_size_distribution.png)

**Figura 1. Distribución del tamaño de la canasta.** La mayoría de los pedidos tiene entre 1 y 15 artículos, y el valor más frecuente es 5. La cola derecha llega hasta 127 artículos, por eso la media (10,1) queda por encima de la mediana (8). La mediana describe mejor el pedido típico.

![Figura 2](figures/orders_by_hour.png)

**Figura 2. Pedidos por hora del día.** La demanda sube desde las 7 h, llega al máximo a las 10 h (40.578 pedidos) y se mantiene alta hasta las 16 h. Entre las 2 y las 5 h casi no hay pedidos. El 80,4 % de los pedidos ocurre entre las 6 y las 17 h; la madrugada reúne solo el 1,8 %.

![Figura 3](figures/days_since_prior_order.png)

**Figura 3. Días transcurridos desde el pedido anterior.** Hay dos picos. El de 7 días (44.577 pedidos) muestra un ritmo de compra semanal. El de 30 días (51.337 pedidos) agrupa a todos los que tardan 30 días o más, por el tope del registro, así que no indica un ciclo mensual exacto.

![Figura 4](figures/items_by_department.png)

**Figura 4. Participación de cada departamento en los artículos comprados.** Frutas y verduras (`produce`, 29,2 %) y lácteos y huevos (`dairy eggs`, 16,7 %) suman el 45,9 % de los artículos. Les siguen snacks (8,9 %) y bebidas (8,3 %). Los productos sin clasificar son solo el 0,2 %.

### 6.2 Análisis bivariado y por segmentos

![Figura 5](figures/orders_heatmap_day_hour.png)

**Figura 5. Pedidos por día de la semana y hora (SP1).** Los cuadros más oscuros están el domingo por la tarde (pico a las 15 h) y el lunes por la mañana (pico a las 10 h). Entre los dos días suman el 34,7 % de los pedidos. De martes a sábado el volumen es menor y más uniforme. El patrón horario se repite toda la semana; lo que cambia es el volumen de cada día.

![Figura 6](figures/basket_size_by_time_slot.png)

**Figura 6. Tamaño de la canasta por franja horaria y tipo de día (SP2).** Las cajas se superponen: la franja casi no cambia la canasta. Entre semana la mediana es 8 artículos en todas las franjas. El fin de semana las canastas son un poco más grandes: la media es de 10,99 artículos, frente a 9,71 entre semana. Hay 14.903 pedidos atípicos (3,3 %), pero sin ellos la diferencia se mantiene (1,12 artículos). Por eso se conservaron: son compras grandes reales, no errores.

![Figura 7](figures/reorder_rate_by_stage_and_slot.png)

**Figura 7. Tasa de recompra por etapa del cliente y franja horaria (SP3).** Dentro de cada etapa las barras tienen casi la misma altura: la franja cambia la recompra en menos de 3 puntos. Entre etapas el salto es grande: 36,9 % en los pedidos 2 a 4, 60,3 % en los pedidos 5 a 14 y 77,1 % desde el pedido 15.

![Figura 8](figures/reorder_rate_by_days_since_prior.png)

**Figura 8. Tasa de recompra según los días desde el pedido anterior (SP3).** La recompra es del 61,5 % cuando el cliente vuelve al día siguiente y sube al 69,6 % a los 7 días. Desde ahí desciende: 63,1 % a los 14 días, 59,3 % a los 21 y 45,6 % a los 30 días o más. Quien compra con regularidad repite productos; quien tarda en volver compra productos nuevos.

![Figura 9](figures/orders_vs_reorder_rate_by_user.png)

**Figura 9. Número de pedidos del cliente y tasa de recompra (SP3).** En los 140.514 clientes con pedidos recurrentes, la recompra crece con el número de pedidos. La correlación de Spearman (0,47) es mayor que la de Pearson (0,38): la relación es creciente pero no lineal. La curva sube rápido en los primeros 20 pedidos y luego se estabiliza. Con la hora del pedido no hay relación (−0,03). Correlación no implica causalidad.

**Departamentos y recompra (SP4).** En los pedidos recurrentes, los departamentos con más recompra son lácteos y huevos (71,5 %), bebidas (69,8 %) y frutas y verduras (69,4 %). Los de menor recompra son internacional (39,7 %), despensa (37,4 %) y cuidado personal (34,3 %). Las cifras están en la tabla de SP4 del notebook.

## 7. Respuesta a la pregunta y hallazgos

**Respuesta.** Los pedidos de Instacart siguen un patrón horario diurno y estable: el 80,4 % se concentra entre las 6 y las 17 h, con el pico a las 10 h y más volumen el domingo por la tarde y el lunes por la mañana. La recompra es la norma (63,1 % de los artículos de los pedidos recurrentes) y no depende del horario. Depende de tres factores:

- la historia del cliente, con un Spearman de 0,47;
- el ritmo de compra, con el máximo en el ciclo semanal;
- el tipo de producto, con los frescos y los lácteos a la cabeza.

| # | Hallazgo | Evidencia | Qué implica |
|---|---|---|---|
| 1 | La demanda es diurna y tiene dos picos semanales | 80,4 % entre las 6 y las 17 h; domingo y lunes suman el 34,7 % (figuras 2 y 5) | La capacidad debe planificarse por bloques de día y hora |
| 2 | La recompra crece con la historia del cliente | 36,9 % → 60,3 % → 77,1 % por etapa; Spearman 0,47 (figuras 7 y 9) | Los primeros pedidos son decisivos para crear el hábito |
| 3 | El ritmo semanal es el más fiel | 7 días es el intervalo real más frecuente y su recompra es del 69,6 %, frente al 45,6 % a 30+ días (figuras 3 y 8) | El tiempo desde la última compra anticipa la recompra o el abandono |
| 4 | La hora no explica la recompra y apenas cambia la canasta | Correlación −0,03; menos de 3 puntos entre franjas; el fin de semana añade unos 1,3 artículos (figuras 6 y 7) | Segmentar por hora no aporta; conviene segmentar por etapa e intervalo |
| 5 | Frescos y lácteos concentran el volumen y la fidelidad | 45,9 % de los artículos; recompras del 69,4 % y el 71,5 % (figura 4) | Su disponibilidad sostiene la recompra |

## 8. Recomendaciones

1. **Reforzar la capacidad de preparación y entrega entre las 9 y las 16 h**, con prioridad el domingo por la tarde y el lunes por la mañana (hallazgo 1).
2. **Crear un programa de acompañamiento para los pedidos 2 a 4**, por ejemplo una lista de "comprar de nuevo" y recordatorios. El objetivo es acelerar el paso a la etapa en la que la recompra supera el 60 % (hallazgo 2).
3. **Enviar recordatorios a los 6-7 días del último pedido y activar campañas de reactivación cuando un cliente supera los 30 días sin comprar** (hallazgo 3).
4. **Segmentar las campañas de recompra por etapa del cliente y por intervalo de compra, no por hora.** Las promociones de canasta grande pueden reservarse para el fin de semana por la mañana (hallazgo 4).
5. **Priorizar la disponibilidad y la calidad de frutas, verduras y lácteos**, porque concentran casi la mitad de los artículos y la mayor recompra (hallazgo 5).

## 9. Limitaciones y próximos pasos

**Limitaciones:**

- **Cobertura:** los artículos son una muestra. 28.906 de los 478.952 pedidos no tienen artículos registrados y quedan fuera del análisis de canasta y recompra.
- **Período:** no hay fechas de calendario, así que no se pueden estudiar tendencias ni estacionalidad. Solo se dispone de la hora, el día y el intervalo entre pedidos.
- **Calidad de algunas variables:** `days_since_prior_order` tiene un tope de 30 días, y se supone que `order_dow = 0` es domingo, porque la fuente no lo documenta.
- **Variables que faltan:** no hay precios, ubicación ni datos de los clientes.
- **Alcance:** el análisis es descriptivo, así que las correlaciones no prueban causas.

**Próximos pasos:**

- Comprobar con una prueba de hipótesis si la diferencia de canasta entre el fin de semana y los días entre semana es significativa.
- Construir un modelo predictivo de recompra con la etapa del cliente, el intervalo y el departamento.
- Conseguir datos con fechas para estudiar la evolución en el tiempo.

## 10. Referencias

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7.ª ed.). https://doi.org/10.1037/0000165-000

Anthropic. (2026). *Claude Code* (Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.com/product/claude-code

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Matplotlib Development Team. (2026). *Matplotlib documentation* (versión 3.11). https://matplotlib.org/stable/

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Stanley, J. (2017, 3 de mayo). *3 million Instacart orders, open sourced*. Tech at Instacart. https://tech.instacart.com/3-million-instacart-orders-open-sourced-d40d29ead6f2

The pandas development team. (2026). *pandas-dev/pandas: Pandas* (versión 3.1.1) [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134
