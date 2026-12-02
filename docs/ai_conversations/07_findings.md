# Apartado 7. Hallazgos, respuesta a la pregunta y recomendaciones

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** few-shot, delimitadores, formato de salida, restricciones.

```text
Con los resultados reales del notebook vamos a redactar la sección final "Hallazgos y
recomendaciones".

<cifras>
Pedidos: 478.952. Entre las 6 y las 17 h: 80,4 %. Hora pico: 10 h (40.578 pedidos). Madrugada: 1,8 %.
Domingo 17,6 % (pico 15 h), lunes 17,2 % (pico 10 h). Fin de semana: 30,6 %.
Canasta: media 10,1, mediana 8; entre semana 9,71, fin de semana 10,99; sin atípicos la
diferencia es 1,12.
Recompra en pedidos recurrentes: 63,1 %. Por etapa: 36,9 % (pedidos 2-4), 60,3 % (5-14), 77,1 % (15+).
Por días desde el pedido anterior: 1 día 61,5 %, 7 días 69,6 %, 14 días 63,1 %, 30+ días 45,6 %.
Pedidos a 7 días: 44.577. Correlación hora - recompra: -0,03. Spearman pedidos - recompra: 0,47.
Departamentos: produce 29,2 % y dairy eggs 16,7 % de los artículos; recompra dairy eggs 71,5 %,
beverages 69,8 %, produce 69,4 %, personal care 34,3 %.
</cifras>

Escribe cada hallazgo con este formato (ejemplo):
"""
1. **La recompra crece con la historia del cliente.** *Evidencia:* 36,9 % en los pedidos 2 a 4
   y 77,1 % desde el pedido 15 (figura 7). *Implica:* los primeros pedidos son la etapa decisiva
   para crear el hábito.
"""

Entrega:
1. La respuesta a cada subpregunta SP1-SP4 en una o dos frases, citando la figura.
2. La respuesta a la pregunta analítica en un párrafo.
3. Exactamente 5 hallazgos con el formato del ejemplo.
4. 5 recomendaciones accionables, cada una ligada a un hallazgo.
5. Limitaciones y próximos pasos en viñetas.

Restricciones: usa solo las cifras que están entre <cifras>; no afirmes causalidad; si necesitas
una cifra que no está, dilo en lugar de inventarla.
```

**Respuesta:** la sección "Hallazgos y recomendaciones" del notebook. Contiene las respuestas a SP1-SP4, la respuesta a la pregunta analítica, 5 hallazgos (evidencia e implicación), 5 recomendaciones y las limitaciones. En el hallazgo 1 la respuesta usó "domingo y lunes suman el 34,8 %", y en el 5, "suman el 45,9 % de los artículos". Ninguna de las dos cifras estaba en la etiqueta `<cifras>`: las calculó sumando porcentajes.

## Prompt 2

**Técnicas:** autoverificación, restricciones, formato de salida.

```text
Antes de dar la sección por terminada, verifica tu propia respuesta:
1. Haz una lista de TODAS las cifras que aparecen en los hallazgos y las recomendaciones.
2. Para cada una indica en qué salida del notebook está (celda y valor). Si no está en ninguna
   salida, márcala como "NO VERIFICADA".
3. Para las cifras que sean suma de otras, recalcúlalas con los datos sin redondear, no sumando
   porcentajes ya redondeados.
4. Revisa también si esas mismas cifras aparecen en el notebook de la EV07 (data_preparation.ipynb)
   y si coinciden.
Formato: tabla con cifra | dónde aparece | estado (verificada / no verificada / corregida).
```

**Respuesta (resumen):**

| Cifra | Dónde aparece | Estado |
|---|---|---|
| 34,8 % domingo + lunes | En ninguna salida; era 17,6 + 17,2 | No verificada. Con los datos sin redondear da 34,7 % (17,557 + 17,159). Se corrige |
| 45,9 % produce + dairy eggs | En ninguna salida; era 29,2 + 16,7 | No verificada. Recalculada: 45,9 % |
| 80,4 % entre las 6 y las 17 h | Tabla `cifras_clave` | Verificada |
| 80,5 % en `data_preparation.ipynb` | Texto de la EV07 (suma de franjas redondeadas) | Corregida: el valor exacto es 80,4 % |
| Resto (63,1; 36,9; 77,1; 69,6; 45,6; −0,03; 0,47 …) | Tablas de SP1-SP4 y `cifras_clave` | Verificadas |

Propuesta: agregar a la tabla `cifras_clave` las dos cifras compuestas, calculadas desde los datos, para que toda cifra del texto tenga una salida que la respalde.

## Verificación y ajustes

- Se agregaron a `cifras_clave` las filas "Pedidos en domingo y lunes" y "Artículos de produce y dairy eggs", y se volvió a ejecutar el notebook.
- La salida mostró 34,7 %, no 34,8 %. Se corrigieron el hallazgo 1 y la interpretación de la figura 5. La cifra de 45,9 % se confirmó.
- Se cambió 80,5 % por 80,4 % en el texto de `notebooks/data_preparation.ipynb` (EV07). El 80,5 % salía de sumar porcentajes ya redondeados.
- Se comprobó que cada recomendación cita el hallazgo que la justifica, y que los textos no afirman causalidad: la figura 9 dice de forma explícita que "correlación no implica causalidad".
- **Evidencia:** sección "Hallazgos y recomendaciones" y tabla `cifras_clave` de `notebooks/analytical_report.ipynb`.
