# Momento 1. Práctica: de un prompt zero-shot a un prompt estructurado

**Asistente:** Claude Code (Claude Opus 5.5)  
**Objetivo:** obtener el código que calcula la media de una columna y comparar dos formas de pedirlo.

## Prompt A: zero-shot

```text
Dame el código para calcular la media de una columna.
```

**Respuesta obtenida (resumen):**

```python
import pandas as pd

df = pd.read_csv('archivo.csv')
media = df['columna'].mean()
print(media)
```

La respuesta funciona, pero es genérica. Inventa un archivo (`archivo.csv`) y una columna (`columna`) que no existen en el proyecto, supone un CSV cuando el dataset procesado está en Parquet y no dice nada sobre los valores nulos.

## Prompt B: rol + contexto estructurado + restricciones + formato de salida + delimitadores

```text
<rol>
Eres un analista de datos senior que enseña Pandas a aprendices de un tecnólogo.
</rol>

<contexto>
Mi dataset procesado está en data/processed/orders_consolidated.parquet (una fila por pedido).
Columnas relevantes y tipos en Pandas:
- n_items (Int16): artículos del pedido; es nulo en 28.906 pedidos sin artículos en la muestra.
- days_since_prior_order (Int8): días desde el pedido anterior; es nulo en los primeros pedidos.
El notebook está en notebooks/, así que la ruta relativa al dataset es ../data/processed/.
</contexto>

<instruccion>
Escribe el código que calcula la media de n_items y de days_since_prior_order.
</instruccion>

<restricciones>
- Usa solo Pandas.
- Lee únicamente las dos columnas necesarias.
- No rellenes los nulos: explica cómo los trata mean().
</restricciones>

<formato>
Un bloque de código comentado y, debajo, una lista de 2 viñetas que explique el resultado.
</formato>
```

**Respuesta obtenida (resumen):**

```python
import pandas as pd

# Se leen solo las columnas necesarias para ahorrar memoria
pedidos = pd.read_parquet(
    '../data/processed/orders_consolidated.parquet',
    columns=['n_items', 'days_since_prior_order'],
)

# mean() ignora los nulos (skipna=True por defecto)
medias = pedidos.mean()
print(medias.round(2))
```

- `mean()` excluye los nulos, así que la media de `n_items` se calcula solo con los pedidos que tienen artículos registrados.
- La media de `days_since_prior_order` excluye los primeros pedidos, que no tienen un pedido anterior.

## Comparación

| Criterio | Prompt A (zero-shot) | Prompt B (estructurado) |
|---|---|---|
| Usa los archivos y columnas reales del proyecto | No: inventa `archivo.csv` y `columna` | Sí |
| Formato del archivo | Supone CSV | Parquet, con ruta relativa correcta |
| Trata los nulos | No lo menciona | Explica que `mean()` los excluye |
| Eficiencia | Lee todo el archivo | Lee solo 2 columnas |
| Se puede ejecutar sin cambios | No | Sí |

**Verificación:** se ejecutó el código del prompt B con el entorno del proyecto. Devuelve una media de 10,1 artículos por pedido, igual que el indicador del notebook `data_preparation.ipynb`, y de 11,1 días desde el pedido anterior.

**Conclusión:** el contexto (nombres y tipos de las columnas) y las restricciones evitan que la IA invente datos, y el formato de salida hace que la respuesta se pueda revisar fácilmente.
