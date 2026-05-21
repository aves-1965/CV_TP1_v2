# TP1 — Sistema de Reconocimiento Facial (v2 · Mejoras)

Aplicación de reconocimiento facial end-to-end: detección, alineación, extracción de embeddings y búsqueda por similitud sobre una base local de identidades conocidas. Expone una API REST (backend) y una interfaz web (frontend) orquestadas con Docker Compose.

Trabajo práctico de la materia **Visión por Computadora** (TUIA).

---

## Sobre este repositorio

Este repositorio es la **versión 2 (v2)** del TP1, construida sobre la base de la entrega aprobada. Contiene mejoras funcionales solicitadas por la cátedra durante la corrección y otras decididas por el equipo. La estructura de ramas refleja esto explícitamente:

- **`main`** — contiene exactamente el estado del trabajo aprobado, sin modificaciones. Es la base de referencia.
- **`mejoras`** — ramificada desde `main`, contiene los commits con las mejoras incorporadas. Está pensada para abrirse como Pull Request `mejoras → main` y revisarse como un diff acotado.

Esta organización facilita la comparación: el PR muestra exactamente qué archivos cambiaron, qué líneas se agregaron y cuáles se eliminaron respecto a la versión evaluada.

---

## Mejoras incorporadas en la rama `mejoras`

### 1. Umbral de similitud ajustable por request

Hasta la versión aprobada, el `SIMILARITY_THRESHOLD` era una variable de entorno fija: cambiarlo implicaba editar el `.env`, rebuildear la imagen y reiniciar el backend. Ahora el endpoint `POST /predict` acepta un campo opcional `threshold` (rango `0.0–1.0`) que **sobreescribe el default del sistema solo para esa predicción**.

Ventajas:

- Permite experimentar con distintos umbrales sin redespliegue.
- El `.env` sigue siendo la única fuente de verdad para el default (no hay estado mutable global).
- Cada predicción puede inspeccionarse con su umbral efectivo, lo que facilita análisis y debugging.

La cadena queda así:

```
.env (SIMILARITY_THRESHOLD=0.30)
  ↓
Settings.similarity_threshold = 0.30
  ↓
FaceService.similarity_threshold = 0.30   ← default en memoria
  ↓
identify(threshold=None)  → usa 0.30 (default)
identify(threshold=0.45)  → usa 0.45 (override puntual)
```

### 2. Endpoint `GET /config`

Nuevo endpoint que expone los valores actuales de configuración del sistema (`similarity_threshold`, `similarity_metric`, `face_size`). Sirve para que clientes externos (incluido el propio frontend) inicialicen controles de UI sin duplicar configuración del lado del cliente.

Ejemplo:

```bash
$ curl -s http://localhost:8000/config
{"similarity_metric":"cosine","similarity_threshold":0.3,"face_size":112}
```

### 3. Slider de umbral en el frontend

La pestaña **Predecir** ahora incluye un control deslizante (0.0–1.0) para fijar el umbral antes de cada predicción. Se inicializa con el valor que el backend reporta vía `GET /config`, de modo que si el usuario no lo toca, el comportamiento es idéntico al default del sistema. Si lo mueve, se hace un override puntual por-request.

---

## Objetivo del backend

API asincrónica en Python para:

- Registrar identidades (`POST /insert`)
- Ejecutar inferencia sobre imagen (`POST /predict`)
- Consultar estado de procesamiento (`GET /status/{job_id}`)
- Consultar configuración del sistema (`GET /config`) — **nuevo**

Las llamadas a `/predict` y `/insert` responden `HTTP 202` con un `job_id`, y el resultado se consulta vía `/status/{job_id}`:

```json
{
  "status": "done | inProgress | failed",
  "link": "url | none"
}
```

---

## Requisitos previos

- **Docker** y **Docker Compose** v2 (`docker compose`, no `docker-compose`).
- **Linux** o **macOS** (en Windows usar WSL2).
- Conexión a internet para la descarga inicial de modelos (~275 MB).
- Espacio en disco aproximado: 1 GB entre modelos, imágenes Docker y dependencias.

---

## Setup inicial

Para correr el sistema sólo hace falta proveer los **modelos pre-entrenados de InsightFace**. El archivo `data/embeddings.json` con las identidades conocidas (79 entradas del dataset mixto del equipo) **ya viene incluido en el repositorio**, por lo que no hay que conseguirlo aparte.

### 1. Clonar el repositorio

```bash
git clone https://github.com/aves-1965/CV_TP1_v2.git
cd CV_TP1_v2
```

Por defecto se clona la rama `main` (versión aprobada). Para trabajar/probar con las mejoras incorporadas:

```bash
git checkout mejoras
```

### 2. Descargar los modelos InsightFace

El sistema usa dos modelos del pack `buffalo_l` de [InsightFace](https://github.com/deepinsight/insightface):

- `det_10g.onnx` — detector de rostros (SCRFD-10GF).
- `w600k_r50.onnx` — extractor de embeddings (ArcFace ResNet-50 entrenado en WebFace600K).

Estos archivos no están en el repo por su tamaño (~275 MB en total) y por la política de licencia de InsightFace (no comercial, ver más abajo). Para descargarlos:

```bash
curl -L -o models/buffalo_l.zip \
  https://github.com/deepinsight/insightface/releases/download/v0.7/buffalo_l.zip
unzip models/buffalo_l.zip -d models/
rm models/buffalo_l.zip
```

Verificación:

```bash
ls -lh models/
# Debe listar al menos:
#   det_10g.onnx     (~16 MB)
#   w600k_r50.onnx   (~166 MB)
```

> **Nota sobre licencia**: los modelos de InsightFace están disponibles únicamente para uso de investigación no comercial. Ver el [repositorio oficial](https://github.com/deepinsight/insightface) para detalles.

### 3. (Opcional) Revisar la configuración

El backend lee su configuración del archivo `.env.docker.example` (que se copia como `.env` al construir la imagen). Variables relevantes:

- `SIMILARITY_THRESHOLD` — umbral por defecto (en `mejoras` está en `0.30`, calibrado con el dataset del equipo).
- `SIMILARITY_METRIC` — `cosine` (default) o `l2`.
- `FACE_SIZE` — tamaño de entrada del modelo (`112` para ArcFace).
- Paths de modelos, datos y salidas.

---

## Levantar el sistema

```bash
docker compose up -d --build
```

La primera vez tarda varios minutos (descarga de la imagen base de Python, instalación de dependencias). Las siguientes son segundos gracias al cache de Docker.

Esto levanta tres contenedores:

- `backend` en `http://localhost:8000`
- `frontend` (Gradio) en `http://localhost:8080`
- `postgres` (no se usa en modo JSON, queda inerte)

### Verificación

```bash
docker compose logs backend --tail 20
```

Debe terminar con:

```
INFO:lib.api:Using JSON file vector store
INFO:lib.services.face_service:Modelo ArcFace cargado: models/w600k_r50.onnx
INFO:lib.services.face_service:Modelo SCRFD cargado: models/det_10g.onnx
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000
```

Y probá los endpoints rápidamente:

```bash
curl -s http://localhost:8000/config
# {"similarity_metric":"cosine","similarity_threshold":0.3,"face_size":112}
```

---

## Uso

### Desde el frontend

Abrir `http://localhost:8080` y usar las pestañas:

- **Predecir** — subir una imagen, ajustar el slider de umbral si se desea, click en *Iniciar predicción*. El sistema responde con un `job_id`. Click en *Consultar resultado de este job* para ver la detección con bounding boxes, keypoints y la etiqueta identificada (o `unknown`).
- **Registrar identidad** — subir una imagen con un único rostro y un nombre. Agrega un embedding nuevo a la base.
- **Estado y resultados** — consultar manualmente un `job_id` anterior.

### Desde la API (curl)

Flujo típico: `upload → predict → status`.

```bash
# 1) Subir imagen
SRC=$(curl -s -X POST -F "file=@/ruta/foto.jpg" http://localhost:8000/upload \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['path'])")

# 2) Predecir (con threshold override opcional)
JOB=$(curl -s -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d "{\"source_path\":\"$SRC\",\"threshold\":0.45}" \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['job_id'])")

# 3) Esperar y consultar
sleep 2
curl -s http://localhost:8000/status/$JOB | python3 -m json.tool
```

Si se omite `threshold` en el paso 2, el sistema usa el default del `.env`.

---

## Estructura del proyecto

```text
CV_TP1_v2/
├── src/
│   ├── app/
│   │   └── main.py                  # Punto de entrada FastAPI
│   ├── frontend/
│   │   ├── app.py                   # Servidor FastAPI + Gradio mount
│   │   └── gradio_ui.py             # UI Gradio (con slider de umbral)
│   └── lib/
│       ├── api.py                   # Rutas REST (incluye GET /config)
│       ├── config.py                # Settings (pydantic-settings)
│       ├── schemas.py               # Modelos Pydantic
│       ├── services/
│       │   ├── face_service.py      # Pipeline + matching
│       │   └── task_manager.py      # Procesamiento async (in-memory)
│       └── storage/
│           ├── embedding_store.py   # Backend JSON
│           └── pgvector_store.py    # Backend pgvector (opcional)
├── data/
│   └── embeddings.json              # 79 identidades del dataset mixto (incluido)
├── models/
│   └── *.onnx                       # NO incluidos (ver Setup §2)
├── output/                          # Resultados de inferencia (gitignored)
├── train.ipynb                      # Notebook de análisis y generación de embeddings
├── requirements.txt
├── Dockerfile                       # Imagen del backend
├── Dockerfile.frontend              # Imagen del frontend
├── docker-compose.yml
└── .env.docker.example              # Plantilla de configuración para Docker
```

---

## Pipeline implementado

1. **Detección de rostros** con SCRFD (`det_10g.onnx`).
2. **Alineación geométrica** usando los keypoints faciales detectados (`insightface.utils.face_align.norm_crop`).
3. **Extracción de embeddings** con ArcFace (`w600k_r50.onnx`); vector de 512 dimensiones normalizado.
4. **Búsqueda por similitud** configurable (`cosine` o `l2`) contra el store de identidades.
5. **Manejo de desconocidos** con umbral configurable (default vía `.env`, override por-request).
6. **Persistencia** configurable en JSON (default) o PostgreSQL + pgvector (`USE_PGVECTOR=true`).

---

## Endpoints

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/config` | **(nuevo)** Defaults del sistema (threshold, metric, face_size). |
| `POST` | `/upload` | Sube una imagen al servidor; devuelve path. |
| `POST` | `/predict` | Inicia predicción. Acepta `threshold` opcional. Devuelve `job_id`. |
| `POST` | `/insert` | Registra nueva identidad. Devuelve `job_id`. |
| `GET` | `/status/{job_id}` | Consulta estado del job. |
| `GET` | `/files/output/{...}` | Descarga archivos generados. |
| `GET` | `/files/data/{...}` | Descarga archivos de datos. |

---

## Mantenimiento y troubleshooting

### El backend no arranca: `ValueError: Modelo de reconocimiento no encontrado`

Falta el archivo del modelo en `models/`. Ejecutar el paso §2 del setup (descarga del pack `buffalo_l`).

### El sistema arranca pero todas las predicciones devuelven `unknown`

Causas posibles, en orden:

1. **Umbral demasiado alto** — bajalo desde el slider del frontend o vía `threshold` en la API, y verificá qué scores devuelve la búsqueda.
2. `data/embeddings.json` está vacío — verificar con `python3 -c "import json; print(len(json.load(open('data/embeddings.json'))))"`.
3. La foto que probás está muy lejos del espacio de embeddings de las identidades conocidas (iluminación, pose, oclusión, calidad).

### El build de Docker termina sospechosamente rápido

Si las líneas del build dicen `CACHED`, es normal: Docker reutiliza capas que ya construyó antes. No es un error.

### Cambié el `.env` y no veo los cambios

El `.env` se incrusta en la imagen al construir (vía `COPY` del Dockerfile). Necesitás rebuild:

```bash
docker compose up -d --build
```

---

## Configuración (variables de entorno)

No hardcodear parámetros en el código. Toda configuración va en `.env`:

- **Ejecución con Docker**: `Dockerfile` copia `.env.docker.example` como `.env`.
- **Ejecución local** (sin Docker): copiar `.env.local.example` a `src/.env`.

Variables principales:

| Variable | Default | Descripción |
|----------|---------|-------------|
| `SIMILARITY_THRESHOLD` | `0.30` | Umbral default (override posible vía request). |
| `SIMILARITY_METRIC` | `cosine` | `cosine` o `l2`. |
| `FACE_SIZE` | `112` | Tamaño de entrada del modelo ArcFace. |
| `USE_PGVECTOR` | `false` | `true` para PostgreSQL en lugar de JSON. |
| `MODEL_PATH` | `models` | Directorio de los `.onnx`. |
| `EMBEDDINGS_PATH` | `data/embeddings.json` | Archivo del store JSON. |

---

## Notas técnicas

### Modelos

- **Detector**: SCRFD-10GF (`det_10g.onnx`) — balance precisión/velocidad para imágenes hasta 1024×1024.
- **Recognizer**: ArcFace ResNet-50 (`w600k_r50.onnx`) — entrenado en WebFace600K, genera embeddings de 512 dimensiones con loss ArcFace.

Ambos en formato ONNX, ejecutados con `onnxruntime` en CPU.

### Modo pgvector (opcional)

El proyecto incluye soporte para almacenar y consultar embeddings en PostgreSQL con la extensión `pgvector`. Para activarlo, setear `USE_PGVECTOR=true` en el `.env`. El modo JSON (default) es suficiente para escalas pequeñas; pgvector está pensado para escalar y consultas indexadas.

### Dataset

Combinado:

- Fotos propias del equipo (privadas).
- Subconjunto de [LFW (Labeled Faces in the Wild)](http://vis-www.cs.umass.edu/lfw/).

79 entradas en total (3 por identidad en promedio para cubrir variaciones de pose/iluminación). Detalles en `train.ipynb`.

---

## Autores

- Manuela Almada
- Alfredo Sanz

Trabajo realizado para la materia **Visión por Computadora**, TUIA.
