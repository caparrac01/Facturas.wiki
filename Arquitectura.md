Para el alcance definido en tu proyecto —un **SaaS multi-tenant** que procesa facturas en formato PDF mediante **Vision LLM en Azure Databricks**, las expone en un **Backend en FastAPI** y las sincroniza automáticamente con la **API de Siigo v1**—, la arquitectura recomendada es un modelo **Decoupled Event-Driven Lakehouse & Microservices Architecture**.

Esta arquitectura separa el procesamiento pesado de datos (asíncrono) de la API operativa que interactúa con el usuario y Siigo, garantizando escalabilidad, resiliencia y aislamiento por tenant.

---

### 🏗️ Diagrama de Arquitectura de Solución

```
                                [ CLIENTE / FRONTEND ]
                                          │
                                          ▼ (HTTPS / REST)
┌─────────────────────────────────────────────────────────────────────────────────┐
│ API GATEWAY & CAPA OPERATIVA (FastAPI + PostgreSQL)                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│  • FastAPI (Autenticación, Gestión Multi-Tenant, Webhooks)                      │
│  • PostgreSQL / Supabase (Tenants, Credenciales Siigo Cifradas, Logs)          │
└───────────────────┬─────────────────────────────────────────┬───────────────────┘
                    │                                         │
       (Publica PDF / Evento)                           (Carga Proveedor /
                    │                                    Registra Compra)
                    ▼                                         ▼
┌──────────────────────────────────────┐       ┌──────────────────────────────────┐
│ INGESTION & EVENT BUS                │       │ INTEGRACIÓN ERP (Siigo API v1)   │
├──────────────────────────────────────┤       ├──────────────────────────────────┤
│  • Azure Blob / ADLS Gen2 (Bronze)   │       │  • SiigoClient (Python SDK)      │
│  • Message Queue / Event Grid        │       │  • Refresh Token (JWT) + Retry   │
└───────────────────┬──────────────────┘       └──────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────────────────────────────────────────────┐
│ DATABRICKS DATA & AI ENGINE (Processing Lakehouse)                              │
├─────────────────────────────────────────────────────────────────────────────────┤
│  • Medallion Architecture (Bronze ➔ Silver Delta Tables)                        │
│  • Inferencia Vision LLM (Azure OpenAI GPT-4o + Pydantic Guardrails)            │
│  • Auto-Loader & PySpark (Procesamiento en lote o streaming)                    │
│  • Unity Catalog (Gobernanza de Datos y Control de Acceso)                      │
└─────────────────────────────────────────────────────────────────────────────────┘

```

---

### 🧩 Componentes de la Arquitectura

**1. Capa Operativa y Gestor Multi-Tenant (FastAPI + PostgreSQL)**

* **Rol:** Atiende las solicitudes del usuario o del sistema origen, autentica mediante JWT y gestiona la configuración de los clientes.
* **Seguridad:** Almacena las claves de API de Siigo y credenciales cifradas (AES-256 / KMS).
* **Persistencia Operativa:** PostgreSQL guarda el estado de procesamiento de cada factura (`PENDING`, `EXTRACTED`, `SYNCED_SIIGO`, `ERROR`).

**2. Capa de Ingesta y Procesamiento de IA (Azure Databricks Lakehouse)**

* **Arquitectura Medallion (Delta Lake):**
* **Bronze:** Almacena el PDF crudo y los metadatos de ingesta recibidos del contenedor de almacenamiento (`ADLS Gen2`).
* **Silver:** Contiene el JSON estructurado resultante de la extracción de GPT-4o, tras pasar las validaciones con Pydantic ($Subtotal + IVA = Total$).


* **Gobernanza:** Organizado bajo **Unity Catalog** para aislar entornos y esquemas por cliente o entorno (`catalog.schema.table`).

**3. Capa de Integración ERP (Siigo Client / Adapter)**

* **Rol:** Módulo aislado encargando del intercambio seguro de datos con Siigo.
* **Resiliencia:** Maneja reintentos con *Exponential Backoff*, renovación automática del token JWT cuando se recibe un error `401 Unauthorized` y búsqueda/creación idempotente de terceros (`get_or_create_supplier`).

---

### ⚡ Patrones de Diseño Aplicados

* **Event-Driven Processing (Procesamiento Asíncrono):** El frontend o cliente sube el PDF y recibe inmediatamente un `invoice_id` con estado `PROCESSING`. Databricks procesa en segundo plano y notifica vía webhook o websockets a FastAPI cuando la extracción está lista.
* **Circuit Breaker & Retry Loop (Self-Healing):** Si la API de Siigo alcanza su límite de peticiones (*Rate Limit* - `429 Too Many Requests`), la tarea se reencola automáticamente sin perder la información ya extraída en Databricks.
* **Human-in-the-Loop Validation:** Si la confianza de extracción del Vision LLM es menor al umbral (o falla la validación matemática de impuestos), la factura no se envía directamente a Siigo; pasa a un estado `REQUIRES_REVIEW` en la interfaz de usuario.

---