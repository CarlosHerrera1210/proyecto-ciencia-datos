# Apartado 2. Diccionario de datos y verificación del dataset

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** few-shot, contexto estructurado, formato de salida, delimitadores.

```text
Construye el diccionario de datos de mis tres tablas procesadas. Sigue exactamente el formato
de los dos ejemplos.

### Ejemplos
tabla: pedidos | variable: order_hour_of_day | descripción: Hora del día en que se hizo el pedido
| tipo_pandas: int8 | tipo_estadístico: discreta | unidad: horas (0-23)
tabla: pedidos | variable: time_slot | descripción: Franja horaria: madrugada, mañana, tarde o noche
| tipo_pandas: category | tipo_estadístico: ordinal | unidad: —

### Tipos reales (salida de df.dtypes)
pedidos: order_id int32, user_id int32, order_number int16, order_dow int8, order_hour_of_day int8,
days_since_prior_order Int8, is_first_order bool, day_name category, time_slot category,
is_weekend bool, customer_stage category, prior_interval category, n_items Int16,
n_reordered Int16, n_departments Int8, reorder_rate float64, has_items bool
items: order_id int32, product_id int32, add_to_cart_order Int8, reordered bool, department category
productos: product_id int32, product_name str, aisle_id int16, department_id int8,
canonical_product_id int32, aisle category, department category
###

Reglas: el tipo estadístico es nominal, ordinal, discreta o continua. Los identificadores son
nominales. Usa el tipo de Pandas tal como aparece en la salida, sin cambiarlo.
Formato de salida: una lista de tuplas de Python (tabla, variable, descripción, tipo_pandas,
tipo_estadístico, unidad), lista para pegar en el notebook.
```

**Respuesta:** la lista `DICCIONARIO` de 29 variables que está en la celda "Diccionario de datos" del notebook.

## Prompt 2

**Técnicas:** autoverificación o crítica, contexto estructurado, delimitadores, formato de salida.

```text
En la EV05 propuse estas acciones de limpieza para mis datos:

<acciones_ev05>
1. Eliminar las 15 filas duplicadas de instacart_orders.
2. Mantener los nulos de days_since_prior_order como "primer pedido".
3. Convertir add_to_cart_order y days_since_prior_order a enteros con nulos.
4. Documentar el límite de 64 posiciones en el carrito.
5. Reemplazar los product_name nulos y tratar la categoría missing como "sin clasificar".
6. Normalizar product_name (minúsculas, sin espacios extra).
7. Cargar order_products solo con las columnas necesarias.
</acciones_ev05>

Para cada acción, escribe una comprobación en Pandas que devuelva True si está aplicada en los
datos procesados (pedidos, items, productos). No modifiques datos: solo comprueba.
Formato: un DataFrame con las columnas accion y aplicada, y un assert final que falle si alguna
acción queda pendiente.
```

**Respuesta:** la celda "Acciones de limpieza propuestas en la EV05" del notebook.

## Verificación y ajustes

- Se comparó cada `tipo_pandas` del diccionario con `df.dtypes`. El notebook lo comprueba con un `assert` que falla si una columna o un tipo no coincide, y pasó sin errores.
- Se revisaron las clasificaciones dudosas. `order_dow` queda como **ordinal (codificada)** porque es un día de la semana aunque se guarde como número. `order_hour_of_day` queda como **discreta** porque en el análisis se usan su media y su desviación estándar.
- Se comprobó que `product_name` aparece como `str` y no como `object`, porque pandas 3 guarda el texto con ese tipo. El diccionario usa el tipo real.
- La acción 5 se comprueba con `department` en `productos`, porque `items` se carga sin la columna `aisle`.
- Resultado: las 7 acciones devuelven `True`; no quedan problemas pendientes de la EV05.
- **Evidencia:** celdas "Diccionario de datos" y "Acciones de limpieza propuestas en la EV05" de `notebooks/analytical_report.ipynb`, y sección 4 de `reports/analytical_report.md`.
