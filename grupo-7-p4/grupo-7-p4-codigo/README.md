# Grupo 7 — Proyecto final (Entrega 4) · Código reproducible
Predicción de casos delictivos por municipio · Estadísticas delictivas de Colombia 2025 (DIJIN)
Introducción a la ciencia de los datos

**Pregunta de negocio:** ¿cuántos casos delictivos registrará cada municipio el mes siguiente?
Problema de **regresión** (Regresión Lineal, Random Forest y Gradient Boosting, comparados contra la regla ingenua
"este mes = el mes anterior") más **K-Means** para segmentar municipios. El flujo sigue **CRISP-DM**.

## Contenido
```
notebook_final.ipynb   Todo el proyecto en un solo notebook: EDA (Fase A), limpieza (Fase B), modelos y evaluación (Fase C), despliegue
requirements.txt       Versiones exactas con las que se verificó el notebook
datos/                 Los 8 reportes .xlsx originales de la DIJIN (único insumo)
```
Al ejecutarse, el notebook genera `datos/datos_limpios.parquet`, `datos/perfil_municipios.parquet` y las figuras en `figuras/`.

## Cómo ejecutarlo
Requiere Python 3.12.
```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace notebook_final.ipynb
```
O abrir `notebook_final.ipynb` con Jupyter **desde esta carpeta** y usar **Restart & Run All**.
Tarda alrededor de 1,5 minutos (la mayor parte es la lectura de los Excel y la búsqueda de hiperparámetros).

## Reproducibilidad
- Semilla fija (`random_state=42`) en la partición, la búsqueda de hiperparámetros, los modelos, el bootstrap y K-Means.
- Con las versiones de `requirements.txt` las cifras coinciden con las del notebook y las del artículo.
  Con otras versiones de pandas o scikit-learn puede variar la tercera cifra decimal de algunas métricas
  (el imputador KNN desempata vecinos de forma distinta), sin cambiar ninguna conclusión.

## Decisiones clave
- Se agrega a un panel **municipio × mes** porque la fuente (un caso por fila) no tiene variables numéricas.
- Se **conservan** duplicados (son casos distintos) y atípicos (son las capitales); se controlan con `log1p` y `RobustScaler`.
- La partición 80/20 se hace **antes** de aprender medianas, vecinos KNN o escalas (sin fuga de información).
- Los modelos predicen la variación sobre el mes anterior; el modelo elegido es **Gradient Boosting**.
