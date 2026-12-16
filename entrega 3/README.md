# Proyecto 4: estimación del ingreso laboral con la GEIH (entrega final)

Introducción a la Ciencia de Datos, Universidad del Valle. Sobre la Gran Encuesta Integrada de Hogares (GEIH) del DANE, junio de 2026, se estima el ingreso laboral mensual de las personas ocupadas con un modelo de regresión, se valida con validación cruzada y se analizan sus errores y su equidad entre grupos. El trabajo sigue la metodología CRISP-DM.

**Pregunta de investigación:** ¿qué tan bien se puede estimar el ingreso laboral mensual de una persona ocupada a partir de sus características personales, educativas, laborales y geográficas?

## Integrantes
* Juan Camilo Velez Ospina 2510206-3743
* Andrés Felipe Salcedo Buitrago 2359304-3743
* Geraldine Florez Rico 2269476-3743
* Daniela Orrego Alfonso 2510208-3743

## Contenido de esta entrega

| Archivo | Descripción |
|---|---|
| `notebook_final.ipynb` | Pipeline de scikit-learn, validación cruzada estratificada de 5 pliegues, Grid Search anidado, comparación de 5 modelos y prueba reservada. |
| `evaluacion_errores_sesgo.ipynb` | Análisis de errores, sesgo y equidad del modelo final, y importancia de variables. Exporta las figuras y tablas `eval_*`. |
| `requirements.txt` | Versiones exactas de las librerías. |
| `Articulo_Final_GEIH.pdf` / `.docx` | Artículo académico (9 páginas). |

## Cómo ejecutarlo

### 1. Entorno
Se recomienda Python 3.12. Desde la raíz del proyecto:

```powershell
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r "entrega 3/requirements.txt"
```

```bash
# Linux / macOS
python -m venv .venv
source .venv/bin/activate
pip install -r "entrega 3/requirements.txt"
```

Con **scikit-learn 1.7.2** (fijada en `requirements.txt`) los resultados coinciden exactamente con los del artículo. Con otras versiones aparecen diferencias en la cuarta cifra decimal.

### 2. Base de datos (Neon)
Los datos salen de la bodega dimensional en PostgreSQL alojada en Neon, construida en el Proyecto 1. No hacen falta los CSV de la GEIH. Copie `.env.example` (en la raíz del proyecto) como `.env` y escriba la cadena de conexión:

```text
DATABASE_URL=postgresql://usuario:contraseña@host/nombre_base_datos?sslmode=require
```

Los notebooks aceptan el prefijo `postgresql://` y lo convierten a `postgresql+psycopg2://`. Los notebooks buscan el `.env` subiendo por las carpetas desde donde se ejecutan. El `.env` no se sube al repositorio ni va en el ZIP.

### 3. Orden de ejecución
En VS Code o Jupyter, elija el kernel del `.venv` y use *Restart & Run All*.

1. **`notebook_final.ipynb`**: independiente, solo necesita el `.env`. Tarda unos 5 minutos por la validación cruzada anidada. Guarda sus tablas en `resultados_validacion/`.
2. **`evaluacion_errores_sesgo.ipynb`**: se conecta a Neon y verifica que `entrega 2/datos_limpios.parquet` coincide con la base. Si el parquet no existe, ejecuta antes `entrega 2/fase_b_limpieza.ipynb`, que lo genera leyendo Neon. Por eso la carpeta `entrega 2/` debe estar junto a esta. Tarda 1 o 2 minutos.

## Datos y partición
* Bodega: 53.131 personas (`fact_situacion_laboral` y sus dimensiones).
* Muestra de modelado: 28.760 ocupados con ingreso positivo. Partición 80/20 estratificada por estado ocupacional, heredada de la Fase B (semilla 42): **22.997** para desarrollo y **5.763** para la prueba reservada.
* Objetivo: `log(1 + ingreso laboral mensual en COP)`. Métricas sin factores de expansión.

## Requisitos del enunciado y dónde se cumplen

| Requisito | Dónde |
|---|---|
| Validación cruzada | `notebook_final.ipynb`, sección 3: `StratifiedKFold` de 5 pliegues, estratificado por deciles del ingreso (9 estratos). |
| Grid Search | `notebook_final.ipynb`, secciones 3 y 4: `GridSearchCV` anidado (5 pliegues internos) para Gradient Boosting; 8 combinaciones. |
| Pipeline de scikit-learn | Imputación, codificación y escalado dentro de un `Pipeline` por modelo, ajustados solo con el entrenamiento de cada pliegue. |
| `random_state=42` | En la partición, los pliegues, los modelos y los remuestreos. |
| Figuras con título y ejes, legibles en blanco y negro | `evaluacion_errores_sesgo.ipynb` (escala de grises y tramas). |

## Resultados principales

| Medida | Valor |
|---|---|
| Mejor modelo | Gradient Boosting (tasa de aprendizaje 0,05; profundidad máxima 8; L2 0,0) |
| RMSE log en validación cruzada | 0,596 ± 0,012 (línea base 0,911) |
| Prueba reservada | RMSE log 0,579; R² 0,587; MAE cercano a 810 mil pesos |
| Errores | Se sobrestima el decil de ingresos más bajo (+97 %) y se subestima el más alto (−40 %) |
| Equidad | El error relativo es cerca de 10 % mayor en mujeres. Al cambiar solo el sexo, la predicción cambia −15,6 % (hombre a mujer) y +18,6 % (mujer a hombre) |

## Archivos que se generan al ejecutar
`resultados_validacion/*.csv`, `eval_*.csv` y `eval_*.png`. El `.gitignore` excluye los `.csv`, `.png` y `.parquet`, así que no están en el repositorio y se regeneran al ejecutar los notebooks.
