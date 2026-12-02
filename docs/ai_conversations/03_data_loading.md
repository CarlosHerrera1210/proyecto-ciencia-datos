# Apartado 3. Carga y validación de los datos

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** rol, contexto estructurado, restricciones, formato de salida.

```text
<rol>
Eres un desarrollador Python que escribe notebooks reproducibles para proyectos de datos.
</rol>

<contexto>
Estructura del proyecto:
proyecto-ciencia-datos/
├── data/processed/orders_consolidated.parquet, order_items.parquet, products.parquet
├── notebooks/analytical_report.ipynb
└── reports/figures/
</contexto>

<instruccion>
Escribe la primera celda de código del notebook: importa pandas, numpy y matplotlib, define las
rutas y carga los tres archivos.
</instruccion>

<restricciones>
- Usa rutas relativas con pathlib que funcionen si el notebook se ejecuta desde notebooks/ o desde
  la raíz del proyecto. Nada de rutas absolutas como C:\Users\...
- De order_items carga solo: order_id, product_id, add_to_cart_order, reordered, department.
- Crea reports/figures/ si no existe.
- Configura un estilo de gráficas común (tamaño, cuadrícula suave, sin bordes superior y derecho).
</restricciones>

<formato>
Un único bloque de código comentado que termine imprimiendo filas y columnas de cada tabla.
</formato>
```

**Respuesta:** la primera celda de código del notebook. Define `PROJECT_DIR`, `DATA_DIR` y `FIG_DIR`, configura el estilo de `matplotlib` y carga las tablas con `pd.read_parquet(..., columns=COLUMNAS_ITEMS)`.

## Prompt 2

**Técnicas:** encadenamiento de prompts, restricciones, formato de salida.

```text
Con el DataFrame diccionario que construimos antes (columnas tabla, variable, tipo_pandas), escribe
la celda de validación: para pedidos, items y productos muestra shape e info(), y comprueba con
assert que el orden de las columnas y los tipos de df.dtypes coincidan con el diccionario.
Si algo no coincide, el mensaje del assert debe decir qué tabla y qué columnas fallan.
No uses bucles anidados.
```

**Respuesta:** la celda "Validación de la carga" del notebook.

## Verificación y ajustes

- Se ejecutó la celda desde `notebooks/` con `jupyter nbconvert --execute`. Cargó 478.952 pedidos, 4.545.007 artículos con 5 columnas y 49.694 productos.
- Los `assert` contra el diccionario pasaron en las tres tablas. Para comprobar que de verdad detectan errores, se cambió a propósito el tipo esperado de `order_hour_of_day` a `int16`. El `assert` falló con `pedidos: tipos distintos al diccionario: {'order_hour_of_day': 'int8'}`.
- Ese mensaje solo mostraba el tipo obtenido, no el esperado. Se pidió el ajuste y ahora muestra los dos: `{'order_hour_of_day': 'obtenido int8, esperado int16'}`.
- Se revisó que el notebook guardado no contenga rutas absolutas con el usuario de Windows.
- **Evidencia:** sección "Momento 3. Carga y validación de los datos" de `notebooks/analytical_report.ipynb`.
