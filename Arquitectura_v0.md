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