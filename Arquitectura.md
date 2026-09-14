Para transformar tu pipeline de procesamiento de facturas con Databricks e integración con **Siigo** en un **SaaS multi-inquilino (Multi-tenant)** robusto, necesitamos diseñar una arquitectura que gestione la subida de archivos, la orquestación del procesamiento de IA, la seguridad de las credenciales de cada cliente y las llamadas a las APIs externas.

A continuación, tienes el diseño de la **Arquitectura Enterprise SaaS B2B** modular, segura y altamente escalable.

---

## 🏗️ Vista General de la Arquitectura (Nube + SaaS)

```
[ FRONTEND WEB / CANALES ]
  ├── Web App (Next.js / React) ──> Carga manual & Aprobación humana
  ├── Webhooks (Email Ingest) ────> Facturas recibidas por correo
  └── Bot WhatsApp / Mobile ──────> Fotos de facturas en campo
          │
          ▼  HTTPS / REST
┌─────────────────────────────────────────────────────────────────────────┐
│                          1. CAPA DE API & GATEWAY                       │
│  FastAPI (Python) + Supabase Auth / Auth0                               │
│  • Gestión de Usuarios, Organizaciones y Suscripciones (Stripe/MercadoPago)│
└────────────────────┬────────────────────────────────────┬───────────────┘
                     │                                    │
                     ▼ (Subida de Archivo)                ▼ (Encolado de Tareas)
┌────────────────────────────────────────┐  ┌─────────────────────────────┐
│  2. STORAGE RAW & METADATOS            │  │ 3. COLA DE MENSAJES         │
│  • Storage (ADLS Gen2 / AWS S3)        │  │ • Redis / Celery (o RabbitMQ)│
│  • Database (PostgreSQL / Supabase)    │  └──────────────┬──────────────┘
└────────────────────┬───────────────────┘                 │
                     │                                     │
                     └──────────────────┬──────────────────┘
                                        │
                                        ▼ (Disparo de Jobs)
┌─────────────────────────────────────────────────────────────────────────┐
│                  4. CAPA ANALÍTICA & IA (DATABRICKS)                    │
│  • Databricks Auto Loader (Ingesta desde Storage)                       │
│  • Vision LLM Engine (Llama 3.2 Vision / Azure OpenAI GPT-4o)           │
│  • Validation Engine (Reglas matemáticas, tributarias y duplicados)     │
└───────────────────────────────────────┬─────────────────────────────────┘
                                        │
                                        ▼ (JSON Estructurado con datos)
┌─────────────────────────────────────────────────────────────────────────┐
│                5. MOTOR DE INTEGRACIÓN Y HOMOLOGACIÓN (SIIGO)          │
│  • Secret Manager (Recupera Access Key del cliente de forma segura)     │
│  • Service Mapper (Asocia ítems de la factura a cuentas contables Siigo)│
│  • Siigo API Client (Manejo de Tokens JWT, Creación de Terceros y Compras)│
└─────────────────────────────────────────────────────────────────────────┘

```

---

## 💾 Modelo de Datos Relacional (PostgreSQL / Supabase)

Para gestionar múltiples clientes (empresas) y mantener aisladas sus reglas de negocio y credenciales de Siigo, este es el esquema de base de datos fundamental:

```
+------------------+       +-------------------------+       +--------------------------+
|  organizations   |       |    siigo_credentials    |       |       users_org          |
+------------------+       +-------------------------+       +--------------------------+
| id (PK)          |<──┐   | id (PK)                 |       | user_id (PK)             |
| name             |   └───| organization_id (FK)    |   ┌───| organization_id (FK)    |
| nit              |       | siigo_username          |   │   | role (admin, accountant) |
| plan_type        |       | siigo_access_key (Enc)  |   │   +--------------------------+
| created_at       |       | token_cache             |   │
+------------------+       +-------------------------+   │
         │                                               │
         ├───────────────────────────────────────────────┘
         │
         ├───> +--------------------------+
         │     |    account_mappings     |  (Aprende cómo clasificar los gastos)
         │     +--------------------------+
         │     | id (PK)                  |
         │     | organization_id (FK)     |
         │     | supplier_nit             |
         │     | raw_item_keyword         |  (Ej: "Servicio Cloud")
         │     | siigo_account_code       |  (Ej: "513505")
         │     | siigo_tax_id             |
         │     +--------------------------+
         │
         └───> +--------------------------+       +--------------------------+
               |        invoices          |       |      invoice_items       |
               +--------------------------+       +--------------------------+
               | id (PK)                  |       | id (PK)                  |
               | organization_id (FK)     |<─────┐| invoice_id (FK)          |
               | file_url                 |      || description              |
               | status (PENDING/APPROVED) |      || quantity                 |
               | supplier_nit             |      || unit_price               |
               | total_amount             |      || total_line               |
               | siigo_purchase_id        |      |+--------------------------+
               +--------------------------+      |
                                                 └───────────────────────────┘

```

---

## 🔄 El Flujo de Trabajo Detallado (End-to-End)

1. **Ingesta:** El cliente sube una imagen o PDF a la Web App (o llega por correo/WhatsApp).
2. **Almacenamiento:** El archivo se guarda en Azure Blob Storage en una estructura aislada: `/tenants/{organization_id}/landing/{file_id}.pdf`.
3. **Procesamiento de IA (Databricks):**
* Databricks lee el archivo y ejecuta el **Vision LLM**.
* Extrae cabecera e ítems y los guarda en la tabla `invoices` y `invoice_items` de PostgreSQL con estado `PENDING_REVIEW` (Pendiente de Aprobación).


4. **Homologación Automática (Smart Mapping):**
* El sistema consulta la tabla `account_mappings`. Si el proveedor o el texto de la línea ya ha sido categorizado antes para esa organización, le asigna automáticamente la cuenta contable correspondiente de Siigo.


5. **Revisión y Aprobación (UI):**
* El contador abre la Web App, ve la factura escaneada al lado izquierdo y los datos extraídos/mapeados al lado derecho.
* Hace ajustes si es necesario y presiona **"Aprobar y Registrar en Siigo"**.


6. **Ejecución API Siigo:**
* El backend recupera de forma segura la `access_key` del cliente, obtiene un Token JWT fresco de Siigo.
* Valida si el proveedor existe en Siigo (`GET /v1/customers`). Si no, lo crea (`POST /v1/customers`).
* Crea la Factura de Compra (`POST /v1/purchases`).
* Actualiza el estado en tu base de datos a `PROCESSED_IN_SIIGO` guardando el ID de comprobante devuelto por Siigo.


---

## 🔒 Seguridad e Aislamiento de Datos (Multi-tenancy)

Dado que manejarás datos financieros sensibles y credenciales de acceso a los ERPs de tus clientes:

1. **Cifrado en Reposo (Encryption at Rest):** Las `siigo_access_key` de los clientes **nunca** deben almacenarse en texto plano en la base de datos. Utiliza cifrado simétrico (como `Fernet` en Python o la integración nativa con **Azure Key Vault** / **AWS KMS**).
2. **Aislamiento por Organización:** Todas las consultas SQL en el backend deben incluir obligatoriamente el filtro `WHERE organization_id = :current_user_org` o usar **Row Level Security (RLS)** en PostgreSQL para garantizar que ningún cliente pueda ver las facturas o credenciales de otro.

---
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