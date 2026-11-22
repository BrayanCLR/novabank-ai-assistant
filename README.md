<div align="center">

<img src="docs/screenshots/logo.svg" alt="NovaBank AI Logo" width="500" />

# NovaBank AI — Asistente Corporativo de Conocimiento

**Un agente RAG con memoria conversacional, construido con NestJS, Next.js, PostgreSQL (`pgvector`), Ollama para embeddings locales y Google Gemini para generación.**

[📂 Repositorio](https://github.com/BrayanCLR/novabank-ai-assistant)

![Next.js](https://img.shields.io/badge/Next.js-16-black) ![NestJS](https://img.shields.io/badge/NestJS-12-E0234E) ![TypeScript](https://img.shields.io/badge/TypeScript-5%20%2F%206-3178C6) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-pgvector-336791) ![Ollama](https://img.shields.io/badge/Ollama-nomic--embed--text-black) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED) ![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)

</div>

---

## Qué es esto

NovaBank es una fintech ficticia. NovaBank AI es su asistente de inteligencia corporativa: un agente conversacional que responde preguntas de los colaboradores basándose **exclusivamente** en la documentación interna real de la empresa — políticas de AML, guías de KYC, límites transaccionales, prevención de fraude — nunca en conocimiento externo ni inventado.

No es un wrapper de un LLM con un prompt largo. Es un pipeline de **RAG (Retrieval-Augmented Generation)** real: los documentos se fragmentan, se convierten en vectores semánticos locales de 768 dimensiones con **Ollama**, se almacenan en **PostgreSQL con `pgvector`**, y cada pregunta se responde recuperando solo los fragmentos genuinamente relevantes mediante distancia coseno (`<=>`) — con la fuente exacta citada en cada respuesta.

## Características principales

- 🔍 **Búsqueda semántica real** — embeddings locales con Ollama (`nomic-embed-text`, 768 dimensiones) + PostgreSQL `pgvector` con índice HNSW, sin coincidencia rígida de palabras clave.
- 📄 **9 formatos de documento** — PDF, DOCX, XLSX, PPTX, CSV, JSON, TXT, HTML y Markdown en un flujo unificado (`officeparser` + lectura directa de texto plano).
- 💬 **Memoria conversacional** — las preguntas de seguimiento heredan el historial reciente de la sesión, persistido en PostgreSQL (`chat_sessions`).
- 📌 **Respuestas siempre citadas** — cada respuesta indica el documento exacto de origen; si la información no existe en la base documental, el agente lo indica explícitamente en vez de alucinar.
- 🗂️ **Gestión de documentos en caliente** — subir, listar, descargar y eliminar documentos almacenados localmente (`knowledge_base/`) sin reiniciar el servidor, con reindexación automática en transacción.
- 🌐 **Landing page multi-idioma** — español, inglés y portugués, con tema claro/oscuro.
- 📱 **Diseño 100% responsivo** — interfaz adaptada para dispositivos móviles, tablets y escritorio.
- 🐳 **Arquitectura self-hosted lista para Homelab** — contenedores multi-etapa con Node 22 LTS y `pnpm`, conectados por red compartida Docker (`proxy`) a PostgreSQL, Ollama y Reverse Proxy Nginx.

## Arquitectura

```mermaid
graph TB
    Browser["🌐 Navegador"]
    Nginx["Nginx Central (Reverse Proxy)<br/>:80 / :443"]

    subgraph Stack["Contenedores NovaBank (red proxy)"]
        Frontend["Next.js 16 (standalone)<br/>Landing + Dashboard"]
        Backend["NestJS 12<br/>API + Lógica RAG"]
    end

    subgraph Homelab["Servicios del Homelab / Local"]
        PG[("PostgreSQL + pgvector<br/>knowledge_vectors · chat_sessions")]
        Ollama["Ollama<br/>nomic-embed-text (768d)"]
        FS[("Disco local<br/>knowledge_base/")]
    end

    Gemini["Google Gemini API<br/>gemini-2.5-flash (v1beta)"]

    Browser -->|"HTTP / HTTPS"| Nginx
    Nginx -->|"/"| Frontend
    Nginx -->|"/agent, /knowledge"| Backend
    Backend -->|"pg.Pool (SQL + <=>)"| PG
    Backend -->|"POST /api/embeddings"| Ollama
    Backend -->|"node:fs/promises"| FS
    Backend -->|"systemInstruction + chat"| Gemini
```

### Flujo de una consulta (RAG)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Frontend (Next.js)
    participant B as Backend (NestJS)
    participant O as Ollama (nomic-embed-text)
    participant P as PostgreSQL + pgvector
    participant G as Gemini API (v1beta)

    U->>F: Escribe una pregunta
    F->>B: POST /agent/ask
    B->>O: Embed pregunta (nomic-embed-text)
    O-->>B: Vector de 768 dimensiones
    B->>P: ORDER BY embedding <=> $1 LIMIT 6
    P-->>B: Top-6 fragmentos + historial reciente
    B->>G: systemInstruction (prompt + contexto) + historial + pregunta
    G-->>B: Respuesta generada citando la fuente
    B->>P: Guarda turno (user / agent) en chat_sessions
    B-->>F: JSON con la respuesta
    F-->>U: Se muestra en el chat
```

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Next.js 16 (React 19, `output: 'standalone'`), Tailwind CSS v4, `lucide-react` |
| Backend | NestJS 12, TypeScript 6, driver nativo `pg` (`pg.Pool`, sin ORM) |
| IA generativa | Google Gemini 2.5 Flash (`@google/genai` v3, `apiVersion: 'v1beta'`) |
| Embeddings | Ollama (`nomic-embed-text`), 768 dimensiones, 100% local y offline |
| Base de datos vectorial | PostgreSQL + `pgvector` (`vector(768)`, distancia coseno `<=>`, índice HNSW) |
| Almacenamiento de archivos | Sistema de archivos local (`node:fs/promises`) en `knowledge_base/` |
| Procesamiento de documentos | `officeparser` v8 (PDF, DOCX, XLSX, PPTX, CSV, HTML, MD) + lectura directa (TXT, JSON) |
| Runtime y empaquetado | Node.js 22 LTS (`node:22-alpine`), `pnpm` con Corepack y Docker multi-stage builds |
| Infraestructura | Docker Compose + red externa `proxy` + Nginx como Reverse Proxy |

## Estructura del proyecto

```text
novabank-ai-assistant/
├── backend-agent/                   # API NestJS 12
│   ├── Dockerfile                   # Build multi-etapa Node 22 + pnpm
│   └── src/agent/
│       ├── domain/                  # Interfaces y tipos base
│       ├── application/             # Casos de uso (AgentService, DTOs)
│       ├── infrastructure/          # Gemini, Ollama, Postgres, FS local, parsers, chat
│       └── controller/              # Endpoints HTTP (/agent, /knowledge)
├── frontend-chat/                   # Next.js 16
│   ├── Dockerfile                   # Build multi-etapa standalone Node 22 + pnpm
│   └── app/
│       ├── page.tsx                 # Landing page (ES/EN/PT, tema claro/oscuro)
│       ├── chat/page.tsx            # Dashboard: chat, documentos y monitoreo RAG
│       ├── components/              # ChatSection, KnowledgeSection, StatusSection
│       └── lib/                     # Config, contenido i18n, manejo de sesión
├── knowledge_base/                  # Documentos base montados en el contenedor
├── docker-compose.yml               # Desarrollo (expone puertos 3000 y 3001)
├── docker-compose.prod.yml          # Producción en homelab (detrás de Nginx central)
├── init.sql                         # DDL PostgreSQL + extensión vector + índice HNSW
├── nginx/conf.d/                    # Plantilla de referencia para Nginx Reverse Proxy
└── scripts/                         # Utilidades operativas
```

## Decisiones de arquitectura (y por qué)

- **PostgreSQL + `pgvector` con `pg.Pool` directo (sin ORM)**: tras migrar desde Oracle Cloud, usar `pg` puro da control exacto sobre el pool de conexiones, transacciones explícitas (`BEGIN` / `COMMIT` / `ROLLBACK`), parámetros posicionales (`$1, $2`) y consultas vectoriales con `<=>` e índice HNSW sin magia oculta de ORMs.
- **Separar Embeddings (Ollama) de Generación (Gemini)**: vectorizar documentos y preguntas con `nomic-embed-text` en local es gratuito, privado y siempre mantiene 768 dimensiones exactas, reservando la API de Gemini únicamente para redactar la respuesta final con el contexto recuperado.
- **Almacenamiento local manteniendo el mismo contrato**: `LocalStorageService` reemplazó a OCI Object Storage conservando la misma interfaz pública (`list`, `upload`, `download`, `delete`), evitando cambios invasivos en `KnowledgeService` y `DocumentsController`.
- **Rutas relativas en producción (`NEXT_PUBLIC_API_URL=""`)**: detrás de un Reverse Proxy que enruta `/` al frontend y `/agent/`, `/knowledge/` al backend, usar URLs relativas permite servir la app desde múltiples dominios (público o `.local`) sin errores de CORS ni recompilar por cada dominio.
- **Contexto RAG fresco e historial limpio**: en cada turno, solo la pregunta actual se envuelve con los 6 fragmentos más relevantes; el historial en `chat_sessions` guarda únicamente el diálogo limpio para evitar que el prompt crezca sin control.
- **Nginx centralizado fuera del Compose de producción**: `docker-compose.prod.yml` conecta únicamente `novabank_backend` y `novabank_frontend` a la red compartida `proxy`, evitando colisiones de puertos `:80/:443` con el Reverse Proxy central del servidor.

## Desafíos técnicos resueltos

- **Formato de vectores y tipos en `pg` + `pgvector`**: `pgvector` espera los vectores como texto con corchetes (`JSON.stringify(embedding)`), y PostgreSQL devuelve `COUNT(*)` (`BIGINT`) como `string`, requiriendo conversión explícita a `Number`.
- **Breaking change de `@google/genai` v3 con `systemInstruction`**: en `@google/genai@3.0.0`, el cliente usa por defecto la versión `v1` de la API (que rechaza `systemInstruction` en `chats.create` con `400 INVALID_ARGUMENT`), solucionado especificando `apiVersion: 'v1beta'` al instanciar `GoogleGenAI`.
- **Contexto seguro en navegador (`crypto.randomUUID()`)**: los navegadores deshabilitan `crypto.randomUUID()` cuando se accede por `http://` fuera de `localhost`; se añadió un fallback en `session.ts` para funcionar tanto en LAN HTTP como en HTTPS.
- **Interpolación de variables en Docker Compose vs `env_file:`**: Compose resuelve `${VAR}` desde el `.env` en la raíz del proyecto al parsear el YAML antes de arrancar los contenedores; además `NEXT_PUBLIC_*` en Next.js debe llegar como `ARG` de `build` para quedar en el bundle del navegador.
- **Comunicación interna en Docker vs *Hairpin NAT***: llamar a Ollama por su dominio público desde dentro del servidor provocaba timeouts; usar el DNS interno (`http://ollama:11434`) y ajustar `EMBEDDING_TIMEOUT_MS` a `90000` ms estabilizó la indexación inicial.

## Puesta en marcha

### Requisitos previos

- **Node.js 22 LTS** y **`pnpm`** (`corepack enable pnpm`)
- **Docker** y **Docker Compose**
- **PostgreSQL** con extensión **`pgvector`** habilitada (ejecutar `init.sql` en la base de datos destino)
- **Ollama** corriendo con el modelo de embeddings: `ollama pull nomic-embed-text`
- Una API Key de **Google AI Studio (Gemini)**

### Con Docker Compose (desarrollo o homelab)

1. Clona el repositorio y crea un archivo `.env` en la raíz (junto al `docker-compose.yml`):

```bash
git clone https://github.com/BrayanCLR/novabank-ai-assistant.git
cd novabank-ai-assistant
```

2. Asegúrate de tener una red Docker compartida llamada `proxy` (o créala en desarrollo):

```bash
docker network create proxy
```

3. Levanta backend y frontend:

```bash
# Desarrollo (expone localhost:3000 backend y localhost:3001 frontend)
docker compose up -d --build

# Producción detrás de Nginx central del homelab
docker compose -f docker-compose.prod.yml up -d --build
```

### En modo desarrollo directo (sin contenedores para la app)

```bash
# Backend (NestJS)
cd backend-agent
corepack enable pnpm
pnpm install
pnpm run start:dev

# Frontend (Next.js, en otra terminal)
cd frontend-chat
pnpm install
pnpm run dev
```

## Variables de entorno

| Variable | Descripción | Valor por defecto |
|---|---|---|
| `POSTGRES_HOST` | Host del servidor PostgreSQL | `postgres` |
| `POSTGRES_PORT` | Puerto de PostgreSQL | `5432` |
| `POSTGRES_DB` | Nombre de la base de datos | `novabank` |
| `POSTGRES_USER` | Usuario de PostgreSQL | `dev_admin` |
| `POSTGRES_PASSWORD` | Contraseña de PostgreSQL (requerida) | — |
| `OLLAMA_BASE_URL` | URL interna del servidor Ollama | `http://ollama:11434` |
| `EMBEDDING_MODEL` | Modelo de embeddings en Ollama (768 dims) | `nomic-embed-text` |
| `EMBEDDING_DIMENSIONS` | Dimensión esperada de vectores | `768` |
| `EMBEDDING_TIMEOUT_MS` | Timeout para generación de embeddings (ms) | `90000` |
| `GEMINI_API_KEY` | API Key de Google AI Studio (requerida) | — |
| `GEMINI_MODEL` | Modelo de generación de texto | `gemini-2.5-flash` |
| `LOCAL_STORAGE_PATH` | Ruta interna de almacenamiento de documentos | `/knowledge_base` |
| `PORT` | Puerto HTTP del backend NestJS | `3000` |
| `NEXT_PUBLIC_API_URL` | URL base del backend para el navegador (vacía `""` detrás de Nginx en el mismo dominio) | `http://localhost:3000` (local) / `""` (prod) |

## Referencia de la API

| Método | Ruta | Descripción |
|---|---|---|
| `POST` | `/agent/ask` | Envía una pregunta al agente (`{ mensaje, sessionId }`) |
| `GET` | `/agent/status` | Estado del sistema: documentos indexados, chunks y modelos activos |
| `GET` | `/knowledge/documents` | Lista los documentos de la base de conocimiento |
| `POST` | `/knowledge/upload` | Sube un documento nuevo (`multipart/form-data`, máx. 10 MB) |
| `GET` | `/knowledge/download/:fileName` | Descarga un documento |
| `DELETE` | `/knowledge/:fileName` | Elimina un documento y reindexa |

## Capturas de pantalla

| | |
|---|---|
| ![Landing page](docs/screenshots/landing-hero.png) | ![Dashboard de chat](docs/screenshots/chat-dashboard.png) |
| Landing page (tema oscuro) | Dashboard — conversación con citación de fuente |
| ![Base de conocimiento](docs/screenshots/knowledge-base.png) | ![Estado del sistema](docs/screenshots/system-status.png) |
| Gestión de documentos | Panel de estado del sistema |

## Roadmap

Evoluciones planeadas para iteraciones posteriores:

- Procesamiento en sub-lotes para escalar `embedBatch` a cientos de documentos
- Autenticación, autorización y protección de rutas de gestión documental (JWT / roles)
- Re-ranking de resultados recuperados antes de generar la respuesta
- Filtro estricto de archivos en `LocalStorageService.list()` y propagación de errores en transacciones fallidas
- Pipeline de CI con build, lint y typecheck automatizados

## Seguridad

- Consultas SQL 100% parametrizadas (`$1, $2`) con `pg` para prevenir SQL injection
- Validación de nombres de archivo (`path.basename` + regex estricto) para prevenir *path traversal* al leer, descargar o borrar del disco local
- Validación y saneamiento de entrada con `class-validator` (`ValidationPipe` con `whitelist: true` y `transform: true`)
- Límite de tamaño de subida (`10 MB` en el controlador / `50M` en Nginx) y whitelist de extensiones soportadas
- Base de datos y motor de embeddings aislados en red privada Docker sin exposición directa a Internet

## Autor

**Brayan López** — Proyecto full-stack con arquitectura RAG construido con NestJS, Next.js, PostgreSQL (`pgvector`), Ollama, Google Gemini y Docker.
