
# AtmoSense AI

### Sensor virtual de NO₂ mediante Machine Learning

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

## Descripción

AtmoSense AI es un proyecto académico desarrollado por estudiantes de Matemáticas Aplicadas y Computación de la UNAM, FES Acatlán.

Su objetivo es estimar concentraciones de dióxido de nitrógeno (NO₂) mediante modelos de aprendizaje automático, utilizando las concentraciones de otros contaminantes atmosféricos.

El sistema integra un modelo predictivo con una aplicación web interactiva, facilitando la exploración de escenarios ambientales y apoyando la toma de decisiones.

## Problemática

La disponibilidad de información sobre la calidad del aire puede verse limitada por registros faltantes y por la cobertura de las estaciones de monitoreo.

AtmoSense AI propone un sensor virtual como herramienta complementaria para estimar concentraciones de NO₂ a partir de variables ambientales disponibles.

Entre sus posibles usuarios se encuentran:

- Empresas constructoras.
- Instalaciones industriales.
- Investigadores ambientales.
- Instituciones interesadas en el monitoreo de la calidad del aire.

## Datos

Se utilizó el conjunto de datos:

[Mexico Hourly Air Pollution (2010-2021)](https://www.kaggle.com/datasets/elianaj/mexico-air-quality-dataset)

Los archivos principales fueron:

- `stations_daily.csv`
- `stations_rsinaica.csv`

El análisis se enfocó en registros del Valle de México.

### Variables seleccionadas

| Variable | Descripción | Función |
|---|---|---|
| O₃ | Ozono | Predictora |
| CO | Monóxido de carbono | Predictora |
| PM2.5 | Partículas finas | Predictora |
| NO₂ | Dióxido de nitrógeno | Objetivo |

## Metodología

1. Exploración e integración de los conjuntos de datos.
2. Filtrado geográfico de las estaciones de monitoreo.
3. Análisis exploratorio y matriz de correlación.
4. Identificación y análisis de valores atípicos.
5. Imputación de valores faltantes mediante medianas agrupadas por estación del año.
6. Selección de variables predictoras.
7. Entrenamiento y comparación de modelos.
8. Análisis de componentes principales (PCA).
9. Integración del modelo seleccionado en una aplicación web.

## Modelos de Machine Learning

Se evaluaron tres algoritmos de regresión:

- Regresión Lineal Múltiple.
- Random Forest Regressor.
- Gradient Boosting Regressor.

Para comparar su desempeño se utilizaron las métricas MAE, RMSE y R².

### Resultados

| Modelo | MAE | RMSE | R² |
|---|---:|---:|---:|
| Regresión Lineal | 0.005291 | 0.006760 | 0.4062 |
| Random Forest | 0.005115 | 0.006627 | 0.4293 |
| Gradient Boosting | 0.005051 | 0.006504 | 0.4504 |

Gradient Boosting presentó el mejor desempeño entre los modelos evaluados y fue seleccionado para su integración en la aplicación.

## Arquitectura del sistema

```mermaid
flowchart TD
    A[Datos ambientales] --> B[Limpieza y procesamiento]
    B --> C[Entrenamiento de modelos]
    C --> D[Gradient Boosting]
    D --> E[Modelo Joblib]
    E --> F[API REST - FastAPI]
    F <--> G[Interfaz web - Next.js]
    G <--> H[Usuario]
```

## Funcionalidades

- Estimación interactiva de concentraciones de NO₂.
- Simulación de diferentes escenarios ambientales.
- Visualización de resultados de los modelos.
- Análisis de componentes principales.
- Comunicación entre la interfaz web y el modelo mediante una API REST.

## Stack tecnológico

| Componente | Tecnologías |
|---|---|
| Análisis de datos | Python, Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualización | Matplotlib, Recharts |
| Backend | FastAPI, Uvicorn |
| Frontend | Next.js, React, TypeScript |
| Serialización | Joblib |
| Entorno de análisis | Jupyter Notebook |
| Control de versiones | Git, GitHub |
| Despliegue | Vercel, Render |

## Estructura del repositorio

```text
AtmoSenseAI/
├── Datasets/
├── Notebooks/
├── frontend/
├── api.py
├── modelo_final.joblib
├── requirements.txt
├── .gitignore
└── README.md
```

## Instalación y ejecución local

### Backend

Crear un entorno virtual:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Iniciar el servidor:

```bash
python -m uvicorn api:app --reload
```

Documentación interactiva de la API:

http://localhost:8000/docs

### Frontend

En una segunda terminal:

```bash
cd frontend
pnpm install
pnpm dev
```

La interfaz estará disponible en:

http://localhost:3000

Para utilizar el backend local, configurar la URL del endpoint de predicción en `frontend/components/atmosense-dashboard.tsx` como:

```text
http://localhost:8000/predict
```

Por defecto, el proyecto utiliza la API desplegada en Render.

## Limitaciones y trabajo futuro

AtmoSense AI es un prototipo académico de estimación ambiental y no pretende sustituir instrumentos físicos de monitoreo certificados.

Entre las posibles mejoras se encuentran:

- Incorporar variables meteorológicas adicionales.
- Ampliar la cobertura geográfica y temporal.
- Mejorar la capacidad predictiva del modelo.
- Evaluar su desempeño bajo diferentes condiciones ambientales.
- Facilitar la configuración de los servicios locales y remotos.


## Autoría y contribuciones

Proyecto colaborativo desarrollado en la asignatura de Sistemas Inteligentes de la licenciatura en Matemáticas Aplicadas y Computación.

Universidad Nacional Autónoma de México — FES Acatlán, 2026.

### Equipo de desarrollo

| Integrante | GitHub |
|---|---|
| Alan Castillo Camet | [@alanccamet](https://github.com/alanccamet) |
| Diana Hernández Torres | [@Diana-Torres21](https://github.com/Diana-Torres21) |
| Nombre del integrante | [@aliiiiscf](https://github.com/aliiiiscf) |

### Mi participación — Alan Castillo Camet

- Liderazgo y coordinación del equipo.
- Investigación de la problemática ambiental.
- Identificación de usuarios potenciales y casos de uso.
- Participación en el procesamiento de datos y modelado predictivo.
- Comunicación y presentación de resultados.

### Repositorio original

Este repositorio es una versión independiente del proyecto colaborativo original y conserva el historial de contribuciones del equipo.

[Consultar repositorio original](https://github.com/Diana-Torres21/Sistemas-Inteligentes)


## Referencias

- Sistema Nacional de Información de la Calidad del Aire (SINAICA).
- Mexico Hourly Air Pollution (2010-2021), Kaggle.
- Documentación de Scikit-learn.
- Documentación de FastAPI.
