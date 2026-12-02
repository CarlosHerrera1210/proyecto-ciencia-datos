# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Carlos Eduardo Herrera Sibaja |
| Ficha | 3223873 |
| Nombre del proyecto | Horario de compra y recompra en Instacart |
| Pregunta analítica | ¿Qué patrones descriptivos se observan en los pedidos y artículos de Instacart, en particular en el horario de compra y la recompra de productos? |
| URL del repositorio | https://github.com/CarlosHerrera1210/proyecto-ciencia-datos |
| Asistentes de IA usados (nombre y versión o modelo) | Claude Code (modelo Claude Opus 5.5), extensión de VS Code |

> **Cómo se trabajó con la IA.** Los prompts se redactaron con las técnicas del material «Fundamentos de Prompt Engineering» y se ejecutaron en Claude Code (Claude Opus 5.5) dentro de VS Code, con acceso al repositorio del proyecto. Las conversaciones completas de cada apartado (prompt, respuesta y verificación) están en [`docs/ai_conversations/`](docs/ai_conversations/). El dataset de Instacart es público y no contiene datos personales.

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, restricciones, formato de salida, delimitadores |
| Objetivo del prompt | Dividir la pregunta analítica en 3 a 5 subpreguntas que se puedan responder solo con mis columnas, y definir el tipo de análisis |
| Evidencia del resultado | Sección «Momento 2. Planteamiento» de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); sección 3 de [`reports/analytical_report.md`](reports/analytical_report.md); conversación en [`docs/ai_conversations/01_planning.md`](docs/ai_conversations/01_planning.md) |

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

**Verificación y ajustes:** Se comprobó que todas las variables propuestas existen en `orders_consolidated.parquet` y `order_items.parquet`, y que ninguna subpregunta repite los retos de Instacart del curso (top de productos, primer artículo del carrito). La primera versión tenía 5 subpreguntas y se refinó con el prompt 2.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica, refinamiento iterativo |
| Objetivo del prompt | Hacer que la IA revisara su propia propuesta: solapamientos, nombres de columnas y gráficas adecuadas a cada tipo de variable |
| Evidencia del resultado | Tabla SP1-SP4 del notebook (sección «Momento 2. Planteamiento»); [`docs/ai_conversations/01_planning.md`](docs/ai_conversations/01_planning.md) |

```text
Revisa tu tabla de subpreguntas con estos criterios y corrígela:
1. ¿Alguna subpregunta se solapa con otra y podría unirse?
2. ¿Cada variable existe exactamente con ese nombre en las columnas que te di?
3. ¿Alguna gráfica no corresponde al tipo de variable (cuantitativa o cualitativa)?
Devuelve la tabla final con un máximo de 4 subpreguntas y una lista de los cambios que hiciste.
```

**Verificación y ajustes:** Se aceptó unir las subpreguntas 3 (recompra) y 4 (hora y recompra), porque responden la misma parte de la pregunta; la correlación con la hora quedó como evidencia dentro de SP3. También se aceptó añadir el histograma de `n_items`. El resultado final son 4 subpreguntas.

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Few-shot, contexto estructurado, formato de salida, delimitadores |
| Objetivo del prompt | Construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo estadístico y unidad) de las tres tablas procesadas |
| Evidencia del resultado | Celda «Diccionario de datos» de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); sección 4 de [`reports/analytical_report.md`](reports/analytical_report.md); [`docs/ai_conversations/02_data_dictionary.md`](docs/ai_conversations/02_data_dictionary.md) |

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

**Verificación y ajustes:** Se le dio a la IA la salida real de `df.dtypes` para que no inventara tipos. El notebook compara el diccionario con `df.dtypes` mediante `assert`, y pasó en las 29 variables. Se revisaron las clasificaciones dudosas: `order_dow` es ordinal (codificada) y `order_hour_of_day` es discreta. Se confirmó que `product_name` es `str` (pandas 3), no `object`.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación o crítica, contexto estructurado, delimitadores, formato de salida |
| Objetivo del prompt | Comprobar con código que las 7 acciones de limpieza propuestas en la EV05 quedaron aplicadas en los datos procesados |
| Evidencia del resultado | Celda «Acciones de limpieza propuestas en la EV05» del notebook; [`docs/ai_conversations/02_data_dictionary.md`](docs/ai_conversations/02_data_dictionary.md) |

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

**Verificación y ajustes:** Se ejecutó la celda: las 7 comprobaciones devuelven `True` y el `assert` final pasa, así que no quedaron problemas pendientes de la EV05. Se revisó que cada comprobación use columnas que sí se cargan (por ejemplo, la acción 5 usa `department` de `productos`, porque `items` no tiene `aisle`).

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, restricciones, formato de salida |
| Objetivo del prompt | Generar la celda que importa las librerías y carga los tres archivos procesados con rutas relativas |
| Evidencia del resultado | Primera celda de código de «Momento 3. Carga y validación de los datos» en [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); [`docs/ai_conversations/03_data_loading.md`](docs/ai_conversations/03_data_loading.md) |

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

**Verificación y ajustes:** Se ejecutó el notebook desde `notebooks/` con `jupyter nbconvert --execute`. Cargó 478.952 pedidos, 4.545.007 artículos (5 columnas) y 49.694 productos. Se comprobó que el notebook guardado no tiene rutas absolutas con el usuario de Windows.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Encadenamiento de prompts, restricciones, formato de salida |
| Objetivo del prompt | Validar con shape, dtypes, info() y assert que la carga coincide con el diccionario de datos |
| Evidencia del resultado | Celda «Validación de la carga» del notebook; [`docs/ai_conversations/03_data_loading.md`](docs/ai_conversations/03_data_loading.md) |

```text
Con el DataFrame diccionario que construimos antes (columnas tabla, variable, tipo_pandas), escribe
la celda de validación: para pedidos, items y productos muestra shape e info(), y comprueba con
assert que el orden de las columnas y los tipos de df.dtypes coincidan con el diccionario.
Si algo no coincide, el mensaje del assert debe decir qué tabla y qué columnas fallan.
No uses bucles anidados.
```

**Verificación y ajustes:** Los `assert` pasaron en las tres tablas. Para comprobar que sí detectan errores, se cambió a propósito el tipo esperado de `order_hour_of_day` a `int16` y el `assert` falló. El mensaje solo mostraba el tipo obtenido, así que se mejoró para que muestre los dos: `{'order_hour_of_day': 'obtenido int8, esperado int16'}`.

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Contexto estructurado, restricciones, formato de salida |
| Objetivo del prompt | Generar funciones reutilizables para las medidas de tendencia central, dispersión y frecuencias de las variables del proyecto |
| Evidencia del resultado | Sección «4.1 Variables cuantitativas» y «4.2 Variables cualitativas» de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); sección 6.1 de [`reports/analytical_report.md`](reports/analytical_report.md); [`docs/ai_conversations/04_univariate_analysis.md`](docs/ai_conversations/04_univariate_analysis.md) |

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

**Verificación y ajustes:** Se ejecutaron las funciones y se compararon sus resultados con `describe()`: la media, los cuartiles, el mínimo y el máximo coinciden (`n_items`: media 10,1, Q1 5, mediana 8, Q3 14). Se confirmó en la documentación oficial de Pandas que `skew()`, `mode()` y `value_counts(normalize=True)` existen. Se mantuvo la restricción de calcular `reorder_rate` solo en los pedidos recurrentes.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), contexto estructurado, delimitadores |
| Objetivo del prompt | Interpretar paso a paso la relación entre media, mediana y asimetría de cada variable y elegir la medida típica que se reporta |
| Evidencia del resultado | Celda de interpretación bajo la tabla de variables cuantitativas del notebook; [`docs/ai_conversations/04_univariate_analysis.md`](docs/ai_conversations/04_univariate_analysis.md) |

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

**Verificación y ajustes:** Se le dieron a la IA los resultados reales delimitados con comillas triples para que no inventara cifras. Se corrigió la lectura de la moda de `days_since_prior_order` (30): no significa que los clientes compren cada mes, porque 30 es el tope del registro («30 días o más»), como mostró el diagnóstico de la EV05. Se comprobó que cada cifra de la interpretación aparece en una salida del notebook.

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, contexto estructurado, restricciones |
| Objetivo del prompt | Resolver las subpreguntas SP1 a SP4 una por una con `groupby()`, `agg()`, `pivot_table()` y `merge()`, encadenando sobre la tabla del planteamiento |
| Evidencia del resultado | Sección «Momento 5. Análisis bivariado y por segmentos» de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); sección 6.2 de [`reports/analytical_report.md`](reports/analytical_report.md); [`docs/ai_conversations/05_bivariate_analysis.md`](docs/ai_conversations/05_bivariate_analysis.md) |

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

**Verificación y ajustes:** Se compararon los resultados con los indicadores de la actividad anterior (`data_preparation.ipynb`). Coinciden exactamente (recompra de 36,9 %, 60,3 % y 77,1 % por etapa; 71,5 % en `dairy eggs`), lo que confirma la fórmula de la tasa. Al revisar el código antes de ejecutarlo se detectó que sumar columnas `Int16` con millones de artículos podía desbordarse, y se convirtieron a `Int64`. El `merge` con `validate='m:1'` conserva las 4.545.007 filas.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), contexto estructurado, delimitadores, restricciones |
| Objetivo del prompt | Interpretar paso a paso el efecto de los valores atípicos y las correlaciones de Pearson y Spearman con mis resultados reales |
| Evidencia del resultado | Celdas «Valores atípicos en el tamaño de la canasta» y la interpretación de la figura 9 en el notebook; [`docs/ai_conversations/05_bivariate_analysis.md`](docs/ai_conversations/05_bivariate_analysis.md) |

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

**Verificación y ajustes:** Las cifras del prompt se copiaron de las salidas del notebook. Se comprobó que la conclusión de SP2 no depende de los atípicos: sin ellos la diferencia entre fin de semana y entre semana pasa de 1,27 a 1,12 artículos. Se conservaron los atípicos porque son compras reales. Se mantuvo la restricción de no afirmar causalidad: la interpretación aclara que correlación no implica causa.

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Generación de alternativas, cadena de pensamiento (paso a paso), contexto estructurado |
| Objetivo del prompt | Comparar 3 formas de visualizar los pedidos por día y hora y elegir la más adecuada a los tipos de variable |
| Evidencia del resultado | Figura 5 [`reports/figures/orders_heatmap_day_hour.png`](reports/figures/orders_heatmap_day_hour.png); celda SP1 de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); [`docs/ai_conversations/06_visualization.md`](docs/ai_conversations/06_visualization.md) |

```text
Quiero mostrar en una sola figura cómo se reparten 478.952 pedidos por día de la semana (7 categorías
ordinales, day_name) y por hora del día (24 valores, order_hour_of_day).

Propón 3 formas distintas de visualizarlo. Para cada una explica paso a paso:
1. qué tipo de gráfica es y qué variables pone en cada eje;
2. qué se ve bien y qué se pierde;
3. si es adecuada según el tipo de variable (ordinal x discreta).
Al final recomienda una y justifica la elección en 2 líneas.
```

**Verificación y ajustes:** Se compararon las 3 alternativas propuestas (barras agrupadas, 7 líneas y mapa de calor) y se eligió el mapa de calor, porque las barras agrupadas sumaban 168 barras y las líneas se superponían. Como el mapa de calor no muestra valores exactos, se complementó con la tabla `resumen_dia` (pedidos, porcentaje y hora pico de cada día).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Refinamiento iterativo, restricciones, formato de salida |
| Objetivo del prompt | Aplicar a todas las figuras los requisitos de la guía: título numerado, ejes con unidad, leyenda y exportación con nombres en inglés |
| Evidencia del resultado | Carpeta [`reports/figures/`](reports/figures/) (9 figuras) y celda «Figuras exportadas» del notebook; [`docs/ai_conversations/06_visualization.md`](docs/ai_conversations/06_visualization.md) |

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

**Verificación y ajustes:** Se abrieron las 9 imágenes para revisar el título, los ejes con unidad, la leyenda y que no hubiera texto superpuesto. Se comprobó que cada gráfica corresponde al tipo de variable, según la tabla de la EV08. La celda «Figuras exportadas» comprueba con `assert` que hay 9 figuras de 8 tipos (la guía pide como mínimo 5 de 3 tipos).

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Few-shot, delimitadores, formato de salida, restricciones |
| Objetivo del prompt | Redactar las respuestas a SP1-SP4, la respuesta a la pregunta analítica, 5 hallazgos con evidencia e implicación y 5 recomendaciones, usando solo las cifras reales del notebook |
| Evidencia del resultado | Sección «Hallazgos y recomendaciones» de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb); [`docs/ai_conversations/07_findings.md`](docs/ai_conversations/07_findings.md) |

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

**Verificación y ajustes:** La respuesta siguió el formato del ejemplo (hallazgo, evidencia, implicación), y cada recomendación cita su hallazgo. Sin embargo, incluyó dos cifras que no estaban entre las etiquetas `<cifras>`: el 34,8 % de domingo y lunes y el 45,9 % de produce y dairy eggs, que calculó sumando porcentajes. Esto se revisó con el prompt 2.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación, restricciones, formato de salida |
| Objetivo del prompt | Comprobar que cada cifra de los hallazgos tiene una salida del notebook que la respalde y recalcular las cifras compuestas sin redondeos intermedios |
| Evidencia del resultado | Tabla `cifras_clave` de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (filas «Pedidos en domingo y lunes» y «Artículos de produce y dairy eggs»); corrección del 80,5 % en [`notebooks/data_preparation.ipynb`](notebooks/data_preparation.ipynb) |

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

**Verificación y ajustes:** Se agregaron las dos cifras compuestas a `cifras_clave` y se volvió a ejecutar el notebook. La salida dio 34,7 % (no 34,8 %), así que se corrigieron el hallazgo 1 y la interpretación de la figura 5. El 45,9 % se confirmó. La misma revisión encontró en la EV07 un 80,5 % que salía de sumar franjas ya redondeadas, y se corrigió a 80,4 %.

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Estructurar el informe analítico con las 10 secciones de la guía para un lector no técnico, con un resumen ejecutivo de media página como máximo |
| Evidencia del resultado | [`reports/analytical_report.md`](reports/analytical_report.md) y [`reports/analytical_report.pdf`](reports/analytical_report.pdf); [`docs/ai_conversations/08_report.md`](docs/ai_conversations/08_report.md) |

```text
Actúa como un analista de datos que redacta informes para un gerente de operaciones que no es
técnico.

Contexto:
- Proyecto: horario de compra y recompra en Instacart (EV09, análisis descriptivo).
- Fuente de cifras y textos: la sección "Hallazgos y recomendaciones" y las interpretaciones de
  las figuras 1 a 9 de notebooks/analytical_report.ipynb.
- Figuras: reports/figures/*.png (9 figuras ya exportadas).

Escribe reports/analytical_report.md con estas 10 secciones, en este orden:
1. Portada (proyecto, aprendiz, ficha, código de la evidencia, fecha)
2. Resumen ejecutivo
3. Contexto y pregunta analítica (subpreguntas y tipo de análisis)
4. Datos (fuente y confiabilidad, diccionario resumido, resumen de la limpieza)
5. Metodología (incluido el uso de IA)
6. Resultados (figuras numeradas, con título e interpretación)
7. Respuesta a la pregunta y hallazgos
8. Recomendaciones
9. Limitaciones y próximos pasos
10. Referencias (APA 7.ª)

Restricciones:
- El resumen ejecutivo no puede pasar de media página (unas 250 palabras) y debe decir la
  pregunta, la respuesta y las 3 recomendaciones principales.
- No agregues cifras que no estén en el notebook.
- Cada figura debe tener número, título, la imagen y una interpretación de 2 a 4 frases.
- Lenguaje claro, sin jerga estadística sin explicar.
```

**Verificación y ajustes:** Se comprobó que están las 10 secciones en el orden de la guía y que el resumen ejecutivo tiene 249 palabras y ocupa media página en el PDF. En el borrador, las figuras seguían el orden de las subpreguntas, pero las imágenes llevan en su título la numeración del notebook («Figura N.»). Por eso se reordenaron para que la figura N del informe sea la misma figura N del notebook. Se revisó en el PDF que la portada, las tablas y las listas se vean bien.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Autoverificación, formato de salida, restricciones |
| Objetivo del prompt | Verificar que cada referencia existe y está en formato APA 7.ª, reemplazando las que no se puedan comprobar |
| Evidencia del resultado | Sección 10 «Referencias» de [`reports/analytical_report.md`](reports/analytical_report.md); [`docs/ai_conversations/08_report.md`](docs/ai_conversations/08_report.md) |

```text
Revisa la lista de referencias del informe. Para cada referencia:
1. Comprueba que el DOI o la URL responden (no basta con que "parezcan" correctos).
2. Comprueba que el autor, el año y el título coinciden con lo que muestra la fuente.
3. Revisa el formato APA 7.ª: orden alfabético, cursivas en el título de la obra, DOI como
   https://doi.org/...
Si una referencia no se puede verificar, quítala o reemplázala por una fuente verificable.
No inventes datos de publicación.
Formato: tabla con referencia | cómo se verificó | resultado | acción.
```

**Verificación y ajustes:** Se consultaron los DOI y las URL. Las páginas de McKinney (2010) y Hunter (2007) se cotejaron con los metadatos de Crossref. La URL de Kaggle propuesta por la IA respondió 404, así que se quitó y se reemplazó por la publicación original de Instacart (Stanley, 2017). Su autor, título y fecha se leyeron de la propia página, en su copia de Internet Archive. Se descartó citar el blog de APA sobre ChatGPT porque no se pudieron leer su autor ni su fecha.

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Actualizar el README para la entrega final: resultados con 2 figuras, enlace a la bitácora, estructura, instrucciones de ejecución y flujo de Git |
| Evidencia del resultado | [`README.md`](README.md); [`docs/ai_conversations/09_versioning.md`](docs/ai_conversations/09_versioning.md) |

```text
Actúa como revisor de repositorios de ciencia de datos. Actualiza el README.md del proyecto para la
entrega final (EV09). El README actual ya documenta las etapas 1 (EV04) y 2 (EV07).

Contexto:
- Nuevos archivos: notebooks/analytical_report.ipynb, reports/analytical_report.md y .pdf,
  reports/figures/ (9 PNG), prompts.md y docs/ai_conversations/.
- Resultados: usa solo la respuesta a la pregunta y las recomendaciones de la sección 7 y 8 del
  informe.

Formato:
1. Agrega la EV09 a la tabla de etapas.
2. Sección "Resultados principales": la respuesta en un párrafo, 2 figuras del informe y las
   3 recomendaciones principales.
3. Sección "Uso de inteligencia artificial" con el enlace a prompts.md.
4. Actualiza la estructura de carpetas, las instrucciones de ejecución y las dependencias.
5. Actualiza el flujo de trabajo en Git (ramas y etiqueta v1.0.0).

Restricciones:
- No cambies las secciones de las etapas 1 y 2, salvo lo que haya quedado desactualizado.
- Todos los enlaces deben ser rutas relativas que existan en el repositorio.
- No escribas tiempos de ejecución sin medirlos.
```

**Verificación y ajustes:** Se comprobó que todos los enlaces relativos del README apuntan a archivos que existen. Se midió el tiempo de ejecución del notebook (unos 10 segundos) y se cambió el «alrededor de 1 minuto» del borrador por «menos de 1 minuto». Se aceptaron dos cambios que la IA propuso sin que se le pidieran: corregir la frase que decía que el proyecto «no usa histogramas» y citar la fuente original del dataset.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Cadena de pensamiento (paso a paso), contexto estructurado, restricciones, autoverificación |
| Objetivo del prompt | Obtener los comandos de Git, en orden, para publicar la rama, fusionarla en develop y main y crear la etiqueta v1.0.0, y una forma segura de probarlos |
| Evidencia del resultado | Historial del repositorio (fusiones `--no-ff` y etiqueta `v1.0.0`); sección «Flujo de trabajo en Git» del [`README.md`](README.md); [`docs/ai_conversations/09_versioning.md`](docs/ai_conversations/09_versioning.md) |

```text
Tengo estas ramas en GitHub: main, develop y feature/analytical-report (creada desde develop, con
los commits de la EV09). La guía pide:
1. publicar la rama feature/analytical-report;
2. fusionarla en develop;
3. fusionar develop en main;
4. crear la etiqueta v1.0.0.

Explica paso a paso los comandos de Git, en orden, y para cada uno qué hace.
Restricciones:
- Usa merge --no-ff para que quede registrado de qué rama viene cada fusión.
- No uses comandos destructivos (reset --hard, push --force).
- Antes de ejecutarlo en el repositorio real, dime cómo probar el flujo sin riesgo y cómo verificar
  al final que todo quedó publicado.
```

**Verificación y ajustes:** Antes de tocar el repositorio real, el flujo se probó en un clon temporal. Las dos fusiones se hicieron sin conflictos y `git log --graph` mostró la integración esperada. `git describe --tags` devolvió `v1.0.0` y `git diff develop main` quedó vacío. La respuesta respetó la restricción de no usar comandos destructivos.

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, contexto estructurado, formato de salida, restricciones |
| Objetivo del prompt | Estructurar una presentación de 8 a 10 minutos con 5 a 8 diapositivas y como máximo 3 figuras del informe |
| Evidencia del resultado | Tabla de diapositivas en [`docs/ai_conversations/10_presentation.md`](docs/ai_conversations/10_presentation.md) |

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

**Verificación y ajustes:** Se sumaron los tiempos: 9,0 minutos en 7 diapositivas. Se comprobó que las figuras elegidas (5, 7 y 8) existen en `reports/figures/` con el mismo número que en el informe, y que hay una diapositiva sobre el uso de la IA.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Rol, few-shot, restricciones, formato de salida |
| Objetivo del prompt | Practicar la sustentación con 6 preguntas difíciles del instructor (datos, métodos y conclusiones) y respuestas respaldadas por el notebook |
| Evidencia del resultado | Banco de preguntas en [`docs/ai_conversations/10_presentation.md`](docs/ai_conversations/10_presentation.md) |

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

**Verificación y ajustes:** Se contrastaron con el notebook todas las cifras de las respuestas (28.817, 28.906, 450.046, 63,1 %, 10,10 → 9,28, 1,12, 0,47 y 80,4 %). En la pregunta 2 se usó la cifra exacta de pedidos con artículos (450.046 de 478.952), en lugar de un porcentaje que no aparece en ninguna salida. Cada respuesta indica la celda o la sección que la respalda.

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude Code · Claude Opus 5.5 |
| Técnica(s) de prompting | Delimitadores, contexto estructurado, restricciones, formato de salida |
| Objetivo del prompt | Encontrar la causa del error `ModuleNotFoundError: No module named 'scipy'` al calcular la correlación de Spearman y corregirlo sin agregar dependencias |
| Evidencia del resultado | Celda de la figura 9 (SP3) de [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb), con un comentario que explica la corrección; [`docs/ai_conversations/11_debugging.md`](docs/ai_conversations/11_debugging.md) |

```text
Al ejecutar el notebook completo con jupyter nbconvert --execute, la celda de correlación por
cliente falla.

Código de la celda:
"""
por_cliente = recurrentes.groupby('user_id').agg(
    pedidos_historicos=('order_number', 'max'), tasa_recompra=('reorder_rate', 'mean'))
pearson = por_cliente['pedidos_historicos'].corr(por_cliente['tasa_recompra'])
spearman = por_cliente['pedidos_historicos'].corr(por_cliente['tasa_recompra'], method='spearman')
"""

Error (última parte del traceback):
"""
File ...\pandas\core\nanops.py:2040, in get_corr_func(method)
   2039 elif method == "spearman":
-> 2040     from scipy.stats import spearmanr
ModuleNotFoundError: No module named 'scipy'
"""

Contexto: mi requirements.txt tiene pandas, pyarrow, matplotlib, jupyterlab e ipykernel. Antes, en
una exploración, calculé DataFrame.corr(method='spearman') y no falló.

Explica la causa del error y dame una corrección que no agregue dependencias nuevas.
Formato: causa en 2 líneas, código corregido y una prueba mínima que demuestre que funciona.
```

**Verificación y ajustes:** Se ejecutó la prueba mínima de la respuesta: `DataFrame.corr(method='spearman')` devuelve 0,8, igual que la correlación de Pearson de los rangos, y `Series.corr(method='spearman')` reproduce el error. Se decidió no instalar scipy para mantener `requirements.txt` mínimo. El notebook completo se volvió a ejecutar sin errores (Spearman 0,47 sobre 140.514 clientes).

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento |  |  | X | X | X | X | X |  |  | X | X |  |
| 2. Diccionario de datos |  | X |  | X | X | X |  |  |  |  | X |  |
| 3. Carga y validación |  |  | X | X | X |  | X |  | X |  |  |  |
| 4. Análisis univariado |  |  |  | X | X | X | X | X |  |  |  |  |
| 5. Análisis bivariado |  |  |  | X |  | X | X | X | X |  |  |  |
| 6. Visualización |  |  |  | X | X |  | X | X |  | X |  | X |
| 7. Hallazgos |  | X |  |  | X | X | X |  |  |  | X |  |
| 8. Informe |  |  | X | X | X |  | X |  |  |  | X |  |
| 9. Repositorio |  |  | X | X | X |  | X | X |  |  | X |  |
| 10. Sustentación |  | X | X | X | X |  | X |  |  |  |  |  |
| 11. Depuración |  |  |  | X | X | X | X |  |  |  |  |  |

Se usaron 11 de las 12 técnicas del catálogo. La técnica zero-shot se usó solo en la práctica del Momento 1, como punto de comparación con un prompt estructurado ([`docs/ai_conversations/00_prompt_practice.md`](docs/ai_conversations/00_prompt_practice.md)).

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 4. Análisis univariado | Interpretó la moda de `days_since_prior_order` (30) como si los clientes compraran cada mes | Se contrastó con el diagnóstico de la EV05: 30 es el tope del registro | Se explicó como «30 días o más» en el notebook y en el informe |
| 3. Carga y validación | El mensaje del `assert` de tipos mostraba solo el tipo obtenido, no el esperado | Se forzó un error a propósito (tipo esperado `int16`) y el mensaje no permitía saber qué se esperaba | Se pidió el ajuste: ahora muestra «obtenido int8, esperado int16» |
| 5. Análisis bivariado | El primer código sumaba `n_reordered` y `n_items` en `Int16`, que admite como máximo 32.767, con grupos de millones de artículos | Se revisó el código antes de ejecutarlo | Se convierten a `Int64` antes de agrupar |
| 11. Depuración | Usó `Series.corr(method='spearman')`, que requiere scipy, una librería que no está en `requirements.txt` | El notebook falló con `ModuleNotFoundError: No module named 'scipy'` | Se usó `DataFrame.corr(method='spearman')`, que no necesita scipy, y se comprobó con una prueba mínima |
| 7. Hallazgos | Escribió «domingo y lunes suman el 34,8 %» y «produce y dairy eggs suman el 45,9 %», cifras que no estaban en los datos entregados: las obtuvo sumando porcentajes redondeados | Con un prompt de autoverificación se buscó cada cifra en las salidas del notebook | Se agregaron las dos cifras a `cifras_clave`. La salida dio 34,7 %, y se corrigió el texto. El mismo error (80,5 % en lugar de 80,4 %) se corrigió en la EV07 |
| 8. Informe | Propuso como fuente del dataset una URL de Kaggle que responde 404 | Se consultó cada DOI y URL de las referencias | Se reemplazó por la publicación original de Instacart (Stanley, 2017), verificada en su copia de Internet Archive |
| 8. Informe | Ordenó las figuras del informe según las subpreguntas, distinto de la numeración «Figura N.» que llevan las imágenes | Se revisó el PDF y se vio que el número del pie no coincidía con el título de la imagen | Se reordenaron las figuras con la numeración del notebook |
| 9. Repositorio | Escribió en el README un tiempo de ejecución («alrededor de 1 minuto») sin medirlo | Se midió la ejecución con `nbconvert`: unos 10 segundos | Se cambió por «menos de 1 minuto» |

### 12.3 Reflexión final

1. **¿En qué apartados te ayudó más la IA y por qué?** Me ayudó más en el análisis bivariado, la depuración y la revisión del informe. En el análisis bivariado escribió rápido el código de `groupby`, `pivot_table` y `merge` con validaciones que yo habría tardado más en armar. En la depuración explicó por qué fallaba Spearman y propuso una solución sin instalar otra librería. En la revisión del informe encontró cifras mal sumadas y una referencia que no existía. Ayudó menos en las decisiones de fondo, como qué pregunta responder o qué recomendar, porque eso depende de entender el negocio y los resultados.

2. **¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.** La combinación de contexto estructurado, delimitadores y restricciones. En la práctica del Momento 1, el prompt zero-shot devolvió un código con `archivo.csv` y `columna`, nombres inventados que no se podían ejecutar. El prompt con mis columnas, el formato Parquet y la regla de los nulos devolvió un código que funcionó a la primera (media de 10,1 artículos). La autoverificación también fue clave: al pedirle que buscara cada cifra en las salidas del notebook, encontró el 34,8 % que en realidad era 34,7 %.

3. **¿Qué decisiones del proyecto tomaste tú y no la IA?**
   - Trabajar Instacart con un enfoque propio (horario y recompra) y no repetir los retos del curso, como el top de productos.
   - Conservar los atípicos, porque son compras reales.
   - No instalar scipy.
   - Calcular la tasa de recompra como suma de recomprados entre suma de artículos, para que coincidiera con la EV07.
   - Elegir el mapa de calor entre las tres alternativas.
   - Priorizar las recomendaciones según su relación con los hallazgos.

4. **¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
   - Hay que darle los datos reales y decirle de forma explícita que no invente: cuando no tiene una cifra, la calcula o la supone, y a veces mal.
   - Pedirle que revise su propia respuesta contra las salidas del notebook encuentra errores que a simple vista no se ven.
   - Toda referencia debe comprobarse abriendo el enlace.
   - Es mejor dividir el trabajo en prompts cortos y encadenados que pedir todo de una vez, porque así cada resultado se puede verificar antes de seguir.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| Momento 1. Práctica zero-shot frente a prompt estructurado | [`docs/ai_conversations/00_prompt_practice.md`](docs/ai_conversations/00_prompt_practice.md) |
| 1. Planteamiento | [`docs/ai_conversations/01_planning.md`](docs/ai_conversations/01_planning.md) |
| 2. Diccionario de datos | [`docs/ai_conversations/02_data_dictionary.md`](docs/ai_conversations/02_data_dictionary.md) |
| 3. Carga y validación | [`docs/ai_conversations/03_data_loading.md`](docs/ai_conversations/03_data_loading.md) |
| 4. Análisis univariado | [`docs/ai_conversations/04_univariate_analysis.md`](docs/ai_conversations/04_univariate_analysis.md) |
| 5. Análisis bivariado | [`docs/ai_conversations/05_bivariate_analysis.md`](docs/ai_conversations/05_bivariate_analysis.md) |
| 6. Visualización | [`docs/ai_conversations/06_visualization.md`](docs/ai_conversations/06_visualization.md) |
| 7. Hallazgos | [`docs/ai_conversations/07_findings.md`](docs/ai_conversations/07_findings.md) |
| 8. Informe | [`docs/ai_conversations/08_report.md`](docs/ai_conversations/08_report.md) |
| 9. Repositorio | [`docs/ai_conversations/09_versioning.md`](docs/ai_conversations/09_versioning.md) |
| 10. Sustentación | [`docs/ai_conversations/10_presentation.md`](docs/ai_conversations/10_presentation.md) |
| 11. Depuración | [`docs/ai_conversations/11_debugging.md`](docs/ai_conversations/11_debugging.md) |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** ______________________ **Fecha:** ______________

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com
