# Apartado 5. Análisis bivariado y por segmentos

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** descomposición o encadenamiento de prompts, contexto estructurado, restricciones.

```text
Retomemos la tabla de subpreguntas SP1 a SP4 que definimos en el planteamiento. Vamos a resolverlas
una por una con el DataFrame pedidos (1 fila por pedido) y con items (1 fila por artículo).

Para cada subpregunta escribe una celda de código que:
- SP1: cuente los pedidos por día (day_name) y hora (order_hour_of_day) con pivot_table y obtenga
  la hora pico de cada día.
- SP2: resuma n_items por time_slot e is_weekend con groupby().agg(count, mean, median, std).
- SP3: calcule la tasa de recompra por customer_stage x time_slot y por days_since_prior_order.
- SP4: calcule la tasa de recompra y la participación de cada departamento.

Restricciones:
- Usa solo los pedidos recurrentes con artículos para la recompra (en el primer pedido no hay recompra).
- La tasa de un grupo debe ser artículos recomprados / artículos totales del grupo (suma de
  n_reordered / suma de n_items), no el promedio de reorder_rate por pedido, para que coincida
  con los indicadores de la actividad anterior.
- Para unir items con pedidos usa merge con validate='m:1' y comprueba que no se pierdan filas.
```

**Respuesta:** las celdas de SP1 a SP4 de la sección "Momento 5" del notebook. Incluyen la función `tasa_recompra(df, por)`, que divide la suma de recomprados entre la suma de artículos de cada grupo.

## Prompt 2

**Técnicas:** cadena de pensamiento (paso a paso), contexto estructurado, delimitadores, restricciones.

```text
Resultados reales de mi notebook:

<atipicos>
Límite superior (Q3 + 1,5 x IQR): 27.5 artículos
Pedidos atípicos: 14,903 (3.3 % de los pedidos con artículos); pedido más grande: 127 artículos
                                      con atípicos  sin atípicos
media de artículos                    10.10         9.28
mediana de artículos                  8.00          8.00
diferencia fin de semana - entre semana 1.27        1.12
</atipicos>

<correlaciones>
Correlación con reorder_rate (pedidos recurrentes): order_number 0.37, days_since_prior_order -0.19,
order_hour_of_day -0.03, n_items -0.04
Por cliente (140,514 clientes), pedidos históricos vs tasa de recompra: Pearson 0.38, Spearman 0.47
</correlaciones>

Razona paso a paso:
1. ¿Los atípicos cambian la conclusión de que el fin de semana tiene canastas más grandes?
   ¿Debo eliminarlos o conservarlos?
2. ¿Qué significa que Spearman sea mayor que Pearson?
3. ¿Qué correlaciones son relevantes y cuáles no (usa |r| < 0,1 como "sin relación")?
Restricción: no afirmes causalidad y no uses cifras que no estén entre las etiquetas.
Formato: un párrafo por punto.
```

**Respuesta (resumen):**
1. Los atípicos elevan la media (de 9,28 a 10,10) pero no la mediana. La diferencia entre fin de semana y entre semana se mantiene (1,12 sin ellos), así que la conclusión no depende de los atípicos. Son compras grandes reales y deben conservarse; se reporta la mediana como valor típico.
2. Spearman mayor que Pearson indica una relación monótona pero no lineal: la recompra sube con el número de pedidos y luego se estabiliza.
3. Son relevantes `order_number` (0,37, moderada) y `days_since_prior_order` (−0,19, débil). La hora (−0,03) y el tamaño de la canasta (−0,04) no tienen relación con la recompra.

## Verificación y ajustes

- Se compararon los resultados de SP3 y SP4 con los indicadores de la actividad anterior (`data_preparation.ipynb`). Coinciden exactamente: recompra de 36,9 %, 60,3 % y 77,1 % por etapa, y 71,5 % en `dairy eggs`. Esto confirma que la tasa calculada como suma de recomprados entre suma de artículos es la correcta.
- Al revisar el código antes de ejecutarlo se detectó un riesgo: sumar `n_reordered` y `n_items`, que son de tipo `Int16`, con millones de artículos puede superar el máximo de ese tipo (32.767). Por eso se convierten a `Int64` antes de agrupar.
- La primera versión del cálculo de Spearman falló por falta de `scipy`. El error y su solución están en el apartado 11 de la bitácora.
- El `merge` de SP4 conserva las 4.545.007 filas y el `assert` posterior lo confirma.
- La frase de la figura 9 "se estabiliza cerca del 80 %" es una lectura visual de la curva de promedios, y se redactó como una aproximación.
- **Evidencia:** sección "Momento 5. Análisis bivariado y por segmentos" de `notebooks/analytical_report.ipynb`.
