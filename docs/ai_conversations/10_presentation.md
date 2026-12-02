# Apartado 10. Sustentación

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** rol, contexto estructurado, formato de salida, restricciones.

```text
Actúa como instructor de análisis de datos que prepara a un aprendiz para sustentar su proyecto.

Contexto: el informe reports/analytical_report.md (pregunta, 4 subpreguntas, 9 figuras, 5 hallazgos
y 5 recomendaciones) y el repositorio con los notebooks y prompts.md.

Propón la estructura de una presentación de 8 a 10 minutos.
Formato: tabla con diapositiva | contenido | figura del informe | minutos.
Restricciones:
- Entre 5 y 8 diapositivas.
- Como máximo 3 figuras: elige las que mejor respondan la pregunta y justifica la elección.
- Incluye una diapositiva sobre el uso de la IA y la verificación.
- La suma de los minutos debe estar entre 8 y 10.
```

**Respuesta:**

| # | Diapositiva | Contenido | Figura | Min |
|---|---|---|---|---|
| 1 | Problema y pregunta | Contexto de Instacart, pregunta analítica, 4 subpreguntas, tipo descriptivo | — | 1,0 |
| 2 | Datos y preparación | 5 archivos, 478.952 pedidos; problemas de calidad (EV04) y limpieza (EV07); diccionario | — | 1,5 |
| 3 | ¿Cuándo se compra? | 80,4 % entre las 6 y las 17 h; picos el domingo por la tarde y el lunes por la mañana | Figura 5 (mapa de calor) | 1,5 |
| 4 | ¿De qué depende la recompra? | 63,1 % de recompra; no depende de la hora, sí de la etapa (36,9 % → 77,1 %) | Figura 7 (barras agrupadas) | 1,5 |
| 5 | Ritmo de compra | 69,6 % a los 7 días frente a 45,6 % a 30+ días | Figura 8 (líneas) | 1,0 |
| 6 | Recomendaciones | Las 5 recomendaciones, cada una con su hallazgo | — | 1,5 |
| 7 | Uso de la IA y límites | Técnicas usadas, 2 errores de la IA detectados y cómo se verificó; limitaciones del dataset | — | 1,0 |
|   | **Total** | | | **9,0** |

Justificación de las figuras:
- La figura 5 responde SP1 en una sola vista.
- La figura 7 muestra a la vez lo que sí influye en la recompra (la etapa) y lo que no (la franja).
- La figura 8 sostiene la recomendación de los recordatorios.

## Prompt 2

**Técnicas:** rol, few-shot, restricciones, formato de salida.

```text
Ahora haz de jurado. Escribe 6 preguntas difíciles que un instructor podría hacerme sobre el
proyecto: 2 sobre los datos, 2 sobre los métodos y 2 sobre las conclusiones.

Ejemplo del tipo de pregunta y respuesta que busco:
"""
P: ¿Por qué usó la mediana y no la media para describir la canasta?
R: Porque la distribución tiene asimetría positiva (1,56): unos pocos pedidos de hasta 127
   artículos elevan la media a 10,1, mientras que la mediana (8) representa el pedido típico.
"""

Para cada pregunta da una respuesta corta (2-3 frases) que use solo cifras del informe y diga en
qué celda del notebook o sección del informe está la evidencia.
```

**Respuesta:**

1. **P: ¿Por qué no imputó los nulos de `days_since_prior_order`?**
   R: Porque los 28.817 nulos son exactamente los primeros pedidos: no hay pedido anterior y no falta ningún dato. Imputarlos habría inventado intervalos. *Evidencia:* celda "Acciones de limpieza propuestas en la EV05".
2. **P: ¿Qué tan confiables son los resultados si `order_products` es una muestra?**
   R: Cubre 450.046 de los 478.952 pedidos, así que las tasas se calculan sobre una base grande. Los 28.906 pedidos sin artículos se excluyen solo del análisis de canasta y recompra, y está documentado como limitación. *Evidencia:* informe, sección 9.
3. **P: ¿Por qué calculó la tasa de recompra como suma de recomprados entre suma de artículos y no como promedio por pedido?**
   R: Porque así cada artículo pesa lo mismo y el resultado coincide con los indicadores de la EV07 (63,1 %). El promedio por pedido daría el mismo peso a un pedido de 1 artículo que a uno de 50. *Evidencia:* función `tasa_recompra()` en "Momento 5".
4. **P: ¿Por qué conservó los atípicos?**
   R: Porque son compras grandes reales y no errores. Sin ellos, la media baja de 10,10 a 9,28, pero la mediana sigue en 8 y la diferencia entre fin de semana y entre semana se mantiene (1,12 artículos), así que la conclusión no cambia. *Evidencia:* celda "Valores atípicos en el tamaño de la canasta".
5. **P: ¿La antigüedad del cliente causa la recompra?**
   R: No se puede afirmar. Hay una correlación (Spearman 0,47), pero el análisis es descriptivo: puede que los clientes que ya encontraron sus productos sean los que se quedan. *Evidencia:* interpretación de la figura 9.
6. **P: Si la hora no influye en la recompra, ¿por qué recomienda reforzar la capacidad entre las 9 y las 16 h?**
   R: Porque son dos preguntas distintas. La hora no cambia *qué* se compra, pero sí *cuánto* se pide: el 80,4 % de los pedidos llega entre las 6 y las 17 h. La recomendación es de capacidad operativa, no de fidelización. *Evidencia:* figuras 2 y 5.

## Verificación y ajustes

- Se sumaron los minutos de la estructura: 9,0 minutos, dentro del rango de 8 a 10.
- Se comprobó que las 3 figuras elegidas (5, 7 y 8) existen en `reports/figures/` y en el informe con el mismo número.
- Se contrastaron con el notebook y el informe todas las cifras de las respuestas: 28.817, 28.906, 450.046, 63,1 %, 10,10 → 9,28, 1,12, 0,47 y 80,4 %. Las 450.046 filas con artículos aparecen como `count` de `n_items` en `describe()`.
- En la pregunta 2, la cobertura se expresó con la cifra exacta (450.046 de 478.952) en lugar de un porcentaje redondeado que no aparece en ninguna salida.
- El aprendiz debe practicar estas respuestas con sus propias palabras y poder mostrar en el notebook la celda que respalda cada una.
- **Evidencia:** este archivo, que contiene la estructura de la presentación y el banco de preguntas.
