# Nova AI — Agente Conversacional de Voz Empresarial

Plataforma de voz inteligente multi-tenant construida sobre Google Gemini Live. Permite desplegar agentes conversacionales personalizados conectados a Odoo ERP, un PMS hotelero o inventario interno, con integración telefónica vía Asterisk.

---

## Arquitectura General

```
Usuario (voz / WebSocket)
    → Django + FastAPI (ASGI híbrido, Uvicorn)
        → GeminiLiveClient  (gemini-live-2.5-flash)
            → Function Calling (herramientas nativas de Gemini)
                → FunctionRegistry
                    ├─ OdooInventoryWorker   → Odoo JSON-2 ORM API
                    ├─ OdooVendorWorker      → Odoo (contactos, mailings)
                    ├─ PmsWorker            → PMS REST API + JWT
                    └─ lookup_inventory      → SQLite / PostgreSQL (FTS5)
```

### Modos de ejecución (`run_mode`)

| Modo | Descripción |
|---|---|
| `hybrid` | Admin (Django) + WebSocket de voz en un solo proceso (default) |
| `django` | Solo panel administrativo, sin llamadas de voz |
| `realtime` | Solo engine de voz WebSocket (microservicio) |

---

## Características

- **Voz en tiempo real** vía Google Gemini Live — audio bidireccional PCM con latencia mínima
- **Multi-tenant**: cada usuario tiene prompts, voz, y fuente de datos aislados por `user_id`
- **Agentes predefinidos**: ventas, soporte, finanzas, atención, técnico, Odoo sales, vendor support, PMS recepcionista, PMS concierge
- **Builder de agentes**: construye prompts dinámicos combinando personalidad, capacidades y reglas sin editar código
- **Integración Odoo** vía JSON-2 API (ORM, sin SQL directo): busca productos, crea clientes, genera cotizaciones y órdenes
- **Integración PMS hotelero**: consulta habitaciones, disponibilidad, reservas y crea reservaciones
- **Inventario interno** con búsqueda full-text FTS5 (SQLite / PostgreSQL)
- **Búsqueda semántica**: Gemini Flash expande automáticamente los términos de búsqueda en inventario Odoo
- **Circuit breaker de tokens**: cierra la sesión automáticamente si se supera el límite de costo
- **Telefonía Asterisk**: transferencia de llamadas, fin de llamada, lookup de extensiones vía AMI
- **Redis** para caché de configuraciones de prompt y estado de sesión
- **Panel administrativo** con historial de llamadas, tokens, costos y gestión de agentes

---

## Stack Tecnológico

### Backend
- **Python 3.11+**
- **Django 5** — admin panel y ORM (ASGI)
- **FastAPI** — WebSocket de voz y API REST
- **Uvicorn** — servidor ASGI
- **google-genai** — SDK oficial de Google para Gemini Live
- **httpx** — cliente HTTP asíncrono (llamadas a Odoo y PMS)
- **asyncpg** — driver PostgreSQL asíncrono
- **aiosqlite** — driver SQLite asíncrono
- **Redis** — caché de sesiones y prompts
- **Panoramisk** — cliente Asterisk AMI
- **Loguru** — logging avanzado
- **Pydantic Settings** — gestión de configuración por variables de entorno

### Frontend
- **HTML5 / CSS3 / JavaScript vanilla**
- **Web Audio API** — captura y reproducción de audio PCM
- **WebSocket** — comunicación bidireccional con el engine de voz
- **Canvas** — visualización de forma de onda y animación neural

---

## Estructura del Proyecto

```
TestV1_Speech/
├── main.py                        # Entry point — inicia Uvicorn (hybrid/django)
├── realtime_main.py               # Entry point alternativo — solo WebSocket (port 8001)
├── requirements.txt
├── Dockerfile
├── .env                           # Variables de entorno (no commitear)
│
├── ai/                            # Motor de IA
│   ├── gemini_live.py            # Gestión de sesión Gemini Live (audio in/out, tool calls)
│   ├── function_registry.py      # Registro y ejecución de funciones (Function Calling)
│   ├── prompt_loader.py          # Carga dinámica de prompts con builder y presets
│   ├── router.py                 # Router local Tier 0/1 (saludos, FAQs)
│   ├── inventory_worker.py       # Worker inventario interno
│   ├── odoo_worker.py            # Worker Odoo — inventario y ventas
│   ├── odoo_vendor_worker.py     # Worker Odoo — soporte interno a vendedores
│   └── pms_worker.py             # Worker PMS hotelero
│
├── actions/                       # Handlers de Function Calling
│   ├── lookup_extension.py       # Buscar extensión en directorio
│   ├── lookup_inventory.py       # Buscar producto (interno u Odoo)
│   ├── create_odoo_order.py      # Crear cotización/orden en Odoo
│   ├── create_odoo_mailing.py    # Crear mailing borrador en Odoo
│   ├── search_odoo_contacts.py   # Buscar contactos/clientes en Odoo
│   ├── pms_hotel.py              # Operaciones hoteleras (habitaciones, reservas)
│   ├── transfer_call.py          # Transferir llamada (Asterisk AMI)
│   └── end_call.py               # Terminar llamada
│
├── core/                          # Servicios centrales
│   ├── session.py                # CallSession — estado de sesión activa
│   ├── audio_processor.py        # Resampleo PCM (8kHz ↔ 16kHz ↔ 24kHz)
│   ├── odoo_client.py            # Cliente HTTP async para Odoo JSON-2 API
│   ├── exchange_updater.py       # Actualizador de tipo de cambio MXN/USD
│   ├── vad.py                    # Voice Activity Detection (Silero ONNX)
│   ├── events.py                 # Bus de eventos async
│   └── security.py               # Validación y prevención de inyección SQL
│
├── database/                      # Persistencia
│   ├── manager.py                # Abstracción SQLite / PostgreSQL
│   ├── models.py                 # Schema SQL (tablas, FTS5, índices, triggers)
│   └── seed.py                   # Datos iniciales de demostración
│
├── django_project/                # Configuración Django ASGI
│   ├── asgi.py                   # App ASGI (monta Django + FastAPI)
│   ├── settings.py               # Django settings
│   ├── urls.py                   # Rutas principales
│   ├── views.py                  # Servir HTML
│   └── state.py                  # Estado global compartido (DB, session manager, Redis)
│
├── realtime/                      # Engine WebSocket de voz
│   ├── app.py                    # FastAPI app con lifespan
│   └── voice_ws.py               # Handler WebSocket /ws/voice
│
├── api/                           # Endpoints REST
│   ├── admin.py                  # CRUD extensiones, inventario, prompts, data sources
│   ├── auth.py                   # Login / logout
│   └── health.py                 # Health check
│
├── telephony/                     # Integración Asterisk
│   ├── ami_client.py             # Cliente AMI (transferencias, hangup)
│   └── audiosocket_server.py     # Servidor AudioSocket (audio Asterisk ↔ Gemini)
│
├── config/
│   ├── settings.py               # Configuración global (Pydantic Settings + .env)
│   ├── prompts/                  # System prompts por rol (YAML / Markdown)
│   │   ├── nova_default_base.yaml
│   │   ├── nova_ventas.yaml
│   │   ├── nova_soporte.yaml
│   │   ├── nova_finanzas.yaml
│   │   ├── nova_atencion.yaml
│   │   ├── nova_tecnico.yaml
│   │   ├── nova_odoo_sales.yaml
│   │   ├── nova_odoo_vendor_support.yaml
│   │   ├── nova_pms_receptionist.yaml
│   │   ├── nova_pms_concierge.yaml
│   │   └── nova_custom_*.yaml / *.md  (agentes personalizados por usuario)
│   └── tools/                    # Schemas de herramientas para Gemini (JSON)
│       ├── default_tools.json
│       ├── odoo_sales_tools.json
│       ├── odoo_vendor_tools.json
│       └── pms_hotel_tools.json
│
├── templates/                     # HTML base (Django templates)
│
├── web/                           # Frontend
│   ├── index.html                # Interfaz de llamada de voz
│   ├── admin.html                # Panel administrativo
│   ├── login.html                # Login (canvas animado)
│   ├── js/
│   │   ├── app.js               # Cliente WebSocket de voz + visualización
│   │   ├── admin.js             # Lógica del panel admin
│   │   └── neural-bg.js         # Animación de red neuronal (canvas)
│   └── css/
│       └── styles.css
│
└── data/                          # Datos en runtime (no commitear)
    ├── nova.db                   # Base de datos SQLite
    ├── prompt_config.json        # Config de prompt por usuario
    ├── exchange_rates.json       # Caché de tipo de cambio
    └── silero_vad.onnx           # Modelo VAD
```

---

## Instalación

### Requisitos
- Python 3.11+
- Redis (para producción; opcional en desarrollo)
- PostgreSQL (opcional; SQLite en desarrollo)
- API Key de Google Gemini con acceso a Gemini Live
- Asterisk (opcional; solo para telefonía)

### Pasos

```bash
# 1. Clonar el proyecto
cd TestV1_Speech

# 2. Crear entorno virtual
python -m venv .venv
.venv\Scripts\activate       # Windows
source .venv/bin/activate    # Linux / Mac

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Configurar variables de entorno
cp .env.example .env
# Editar .env con tus valores

# 5. Iniciar el servidor
python main.py
```

---

## Configuración (.env)

```env
# ── Gemini ────────────────────────────────────────────────────────
GEMINI_API_KEY=tu_api_key
GEMINI_MODEL=gemini-live-2.5-flash
GEMINI_WORKER_MODEL=gemini-2.5-flash

# ── Servidor ──────────────────────────────────────────────────────
NOVA_HOST=0.0.0.0
NOVA_PORT=8000
NOVA_DEBUG=false
RUN_MODE=hybrid                 # hybrid | django | realtime

# ── Base de datos ─────────────────────────────────────────────────
DB_PATH=./data/nova.db          # SQLite (desarrollo)
DATABASE_URL=postgresql://user:pass@host/db   # PostgreSQL (producción)

# ── Redis ─────────────────────────────────────────────────────────
REDIS_URL=redis://localhost:6379/0

# ── Asterisk AMI (opcional) ───────────────────────────────────────
AMI_HOST=127.0.0.1
AMI_PORT=5038
AMI_USERNAME=nova_agent
AMI_SECRET=tu_secreto
AUDIOSOCKET_HOST=0.0.0.0
AUDIOSOCKET_PORT=9092

# ── Odoo ERP (opcional) ───────────────────────────────────────────
ODOO_BASE_URL=https://tu-empresa.odoo.com
ODOO_DB=nombre_base_de_datos
ODOO_API_KEY=tu_api_key_de_odoo

# ── Tipo de cambio ────────────────────────────────────────────────
USD_EXCHANGE_RATE=17.37         # Pesos por dólar
```

---

## Acceso

| URL | Descripción |
|---|---|
| `http://localhost:8000/` | Interfaz de llamada de voz (público) |
| `http://localhost:8000/login` | Login del panel admin |
| `http://localhost:8000/admin` | Panel administrativo (requiere auth) |
| `ws://localhost:8000/ws/voice` | WebSocket de voz |

### Credenciales por defecto

| Usuario | Contraseña |
|---|---|
| `admin` | `admin123` |

> **Cambiar inmediatamente en producción.**

---

## Integración con Odoo

La conexión usa la **External JSON-2 API** de Odoo (ORM, sin SQL directo).

**Autenticación:** `Authorization: bearer {ODOO_API_KEY}`

**Operaciones disponibles:**

| Operación | Modelo Odoo |
|---|---|
| Buscar productos | `product.product` |
| Buscar contactos/clientes | `res.partner` |
| Crear cliente | `res.partner` |
| Crear cotización / orden de venta | `sale.order` |
| Crear mailing borrador | `mail.mailing` |
| Consultar impuestos | `account.tax` |

**Tipos de agente Odoo:**
- `odoo_sales` — Agente de ventas al cliente final (busca inventario, crea cotizaciones)
- `odoo_vendor_support` — Asistente interno para vendedores (busca clientes, filtra por historial, crea mailings)

---

## Integración con PMS Hotelero

Conexión vía REST API con autenticación JWT (token de 24h con caché compartido).

**Operaciones disponibles:**
- Consultar habitaciones disponibles (por tipo)
- Ver estado de una habitación específica (minibar, inventario)
- Listar reservas activas
- Crear reservación

**Agentes PMS:**
- `pms_receptionist` — Recepcionista con flujo de reserva secuencial
- `pms_concierge` — Concierge con foco en consultas de disponibilidad y servicios

---

## Sistema de Prompts

Cada usuario puede configurar su agente en uno de tres modos:

| Modo | Descripción |
|---|---|
| `builder` | Configura identidad, tono, personalidad, capacidades y reglas — el sistema genera el prompt |
| `agent` | Selecciona un preset o agente custom existente |
| `raw` | System prompt en texto libre completo |

**Prioridad de carga:** memoria caché → Redis → Base de datos → archivo JSON → YAML

**Voces disponibles:** `Aoede`, `Charon`, `Fenrir`, `Kore`, `Puck`

---

## Base de Datos

### Tablas principales

| Tabla | Contenido |
|---|---|
| `extensions` | Directorio telefónico (nombre, extensión, departamento) |
| `inventory` | Productos internos (nombre, precio, stock, categoría) |
| `call_logs` | Historial de llamadas (duración, tokens, costo, acciones) |
| `token_usage_daily` | Agregados diarios de uso y costo |
| `admin_users` | Usuarios administradores |
| `admin_sessions` | Tokens de sesión activos |
| `agent_data_source` | Conexiones Odoo / PMS por usuario |
| `prompt_config` | Configuración de agente por usuario |
| `admin_agents` | Agentes custom guardados |

Soporta **SQLite** (desarrollo) y **PostgreSQL** (producción). Incluye índices FTS5 para búsqueda full-text multilingüe en inventario y extensiones.

---

## Seguridad

- Tokens JWT para autenticación del panel admin
- Rutas públicas: `/`, `/login`, `/ws/voice`
- Rutas protegidas: `/admin`, `/api/extensions`, `/api/inventory`, `/api/prompts/*`, `/api/settings/*`
- Validación de entrada con `SecurityGuard` (prevención de SQL injection)
- Voice Activity Detection: filtra silencio antes de enviar a Gemini (reduce costos)
- Circuit breaker de tokens: límite configurable por sesión
- Variables de entorno para todas las credenciales (nunca en código)
- HTTPS recomendado en producción

---

## Modelos de IA

| Variable | Modelo | Uso |
|---|---|---|
| `GEMINI_MODEL` | `gemini-live-2.5-flash` | Conversación de voz en tiempo real |
| `GEMINI_WORKER_MODEL` | `gemini-2.5-flash` | Expansión semántica de búsqueda en inventario |

---

**Nova AI v2.0** — Agente conversacional de voz empresarial
