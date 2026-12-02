# Apartado 11. Depuración y corrección de errores

**Asistente:** Claude Code (Claude Opus 5.5)

## Prompt 1

**Técnicas:** delimitadores, contexto estructurado, restricciones, formato de salida.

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

**Respuesta:**

*Causa:* `Series.corr(method='spearman')` delega el cálculo en `scipy.stats.spearmanr`, y scipy no está instalado. En cambio, `DataFrame.corr(method='spearman')` calcula los rangos con Pandas y no necesita scipy; por eso la exploración anterior funcionó.

*Corrección:*

```python
pearson = por_cliente.corr().iloc[0, 1]
# DataFrame.corr calcula Spearman con rangos de Pandas; Series.corr(method='spearman') requiere scipy
spearman = por_cliente.corr(method='spearman').iloc[0, 1]
```

*Prueba mínima:*

```python
df = pd.DataFrame({'a': [1, 2, 3, 4, 10], 'b': [2, 1, 4, 3, 5]})
df.corr(method='spearman').iloc[0, 1]   # 0.8
df.rank().corr().iloc[0, 1]             # 0.8 (Spearman = Pearson de los rangos)
```

## Verificación y ajustes

- Se ejecutó la prueba mínima en el entorno del proyecto. `DataFrame.corr(method='spearman')` y la correlación de Pearson de los rangos devuelven 0,8. `Series.corr(method='spearman')` reproduce el error `No module named 'scipy'`.
- Se decidió no instalar scipy porque solo se necesitaba en esta línea, y así `requirements.txt` sigue siendo mínimo.
- Se volvió a ejecutar el notebook completo: la celda calcula Pearson 0,38 y Spearman 0,47 sobre 140.514 clientes, sin errores.
- **Evidencia:** celda de la figura 9 en "SP3" de `notebooks/analytical_report.ipynb`; el comentario del código explica la decisión.
