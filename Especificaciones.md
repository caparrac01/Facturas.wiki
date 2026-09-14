# Documento de Especificación del SaaS: Evolución de Versiones

**Versión:** 2.0

**Estado:** Definición de Hoja de Ruta Técnico-Funcional

**Arquitectura Base:** Decoupled Event-Driven Lakehouse & Microservices

---

## 📄 Versión 2.0 — MVP Operativo & Onboarding Multi-Tenant (SaaS Basado en Eventos)

### 1. Objetivo y Alcance

Evolucionar la arquitectura base hacia un SaaS multi-tenant operativo con procesamiento asíncrono en tiempo real. Se introducen la gestión de cuentas de usuario, el cifrado de credenciales de Siigo y la cola de mensajería para desacoplar FastAPI de Azure Databricks.

### 2. Arquitectura de Ingesta Asíncrona (Event-Driven)

```
[ App Frontend ] ──> ( POST /api/v1/invoices )
                           │
                           ▼
                 [ FastAPI Gateway ] ──> Cifrado KMS ──> [ PostgreSQL ]
                           │
             (Sube PDF a ADLS Gen2 Bronze)
                           │
                           ▼
                  [ Azure Event Grid ] ──> Evento: "BlobCreated"
                           │
                           ▼
              [ Databricks Auto-Loader ] ──> Trigger Inferencia Vision LLM

```

### 3. Requisitos Funcionales Adicionales

* **Gestión Multi-Tenant:**
* Registro e inicio de sesión de empresas (`tenant_id`).
* Almacenamiento seguro de credenciales de Siigo (`partner_id` y `api_key`) cifradas con AES-256 en PostgreSQL.


* **Procesamiento Basado en Eventos:**
* Uso de **Databricks Auto-Loader** (`cloudFiles`) escuchando Azure Event Grid para procesar facturas al momento en que el PDF llega al Storage, eliminando ejecuciones manuales.


* **Webhook de Notificaciones:**
* FastAPI expone un endpoint (`/api/v1/webhooks/status`) para que Databricks notifique cuando la factura cambie a estado `EXTRACTED` o `REQUIRES_HUMAN_REVIEW`.



### 4. Cambios en Persistencia (PostgreSQL Schema)

* **Tabla `tenants`:** Almacena la razón social, NIT y plan activo.
* **Tabla `tenant_credentials`:** Guarda credenciales de Siigo e integraciones externas.
* **Tabla `invoice_tasks`:** Mantiene la trazabilidad del estado (`PENDING`, `PROCESSING`, `EXTRACTED`, `FAILED`, `SYNCED`).

---

## 📄 Versión 3.0 — Interfaz de Consola "Human-in-the-Loop" & Self-Healing Loop

### 1. Objetivo y Alcance

Permitir la intervención humana cuando las validaciones matemáticas o reglas de negocio fallen, introduciendo una consola web interactiva de corrección rápida y un motor de auto-corrección de errores.

### 2. Diagrama de Flujo del Manejo de Excepciones

```
                       [ Inferencia Vision LLM ]
                                  │
                  ¿Pasa Pydantic (Subtotal + IVA = Total)?
                                 / \
                           SI /   \ NO
                             /     \
    [ Estado: EXTRACTED ] ◄─┘       └─► [ Estado: REQUIRES_HUMAN_REVIEW ]
             │                                        │
             ▼                                        ▼
    (Listo para Sync Siigo)               (Aparece en Consola Web)
                                                      │
                                          (Usuario corrige datos)
                                                      │
                                                      ▼
                                       (Re-validación & Envió a Siigo)

```

### 3. Requisitos Funcionales Adicionales

* **Panel de Revisión de Facturas (UI):**
* Visualización del PDF original en paralelo con los datos extraídos por el LLM.
* Edición manual de valores numéricos, proveedores o ítems cuando la regla de Pydantic ($Subtotal + IVA \neq Total$) detecte inconsistencias superiores a $1.0 COP.


* **Self-Healing Loop (Reintentos Inteligentes):**
* Si la API de Siigo responde con error `400 Bad Request` por catálogo de impuestos inexistente, el sistema re-solicita automáticamente la lista de tarifas a Siigo, mapea el `tax_id` correcto y reintenta el envío sin requerir soporte técnico.


* **Auditoría de Errores (Delta Lake):**
* Mantenimiento de la tabla `saas_prod.silver_invoices.error_logs` para registrar la tasa de acierto del modelo de visión por proveedor.



---

## 📄 Versión 4.0 — Mapeo Contable Automático, Reglas Avanzadas y Analítica FinTech

### 1. Objetivo y Alcance

Evolucionar la herramienta de un integrador de facturas a una plataforma de inteligencia financiera y automatización contable avanzada.

### 2. Componentes de Arquitectura Avanzada

```
┌────────────────────────────────────────────────────────────────────────┐
│ DATABRICKS GOLD LAYER (Analítica Financiera)                           │
│  • Mapeo Contable de Gastos con ML / Embeddings                        │
│  • Detección de Anomalías y Duplicidad de Facturas                     │
│  • Databricks SQL Warehouse ──> Dashboards de Gastos por Categoría      │
└────────────────────────────────────────────────────────────────────────┘

```

### 3. Requisitos Funcionales Adicionales

* **Auto-Clasificación de Cuentas Contables (Pug-in LLM / ML):**
* Sugerencia automática del código de cuenta contable de gasto en Siigo basado en la descripción del producto/servicio e historial de compras anteriores del tenant.


* **Motor Anti-Duplicidad & Fraude:**
* Verificación en la capa **Gold** de facturas duplicadas cruzando el número de factura, NIT del proveedor y monto total antes de la inserción en Siigo.


* **Análisis de Oportunidades de Compra:**
* Métricas agregadas de variación de precios por insumo/proveedor a lo largo del tiempo exponiendo tableros en **Databricks SQL**.



---

## 📊 Matriz Comparativa de Evolución de Versiones

| Característica | v1.0 (MVP Core) | v2.0 (Event-Driven SaaS) | v3.0 (Human-in-the-Loop) | v4.0 (Enterprise FinTech) |
| --- | --- | --- | --- | --- |
| **Ingesta** | REST API Manual | Asíncrona (Auto-Loader) | Asíncrona + Manual UI | Multi-canal (Email, API, Storage) |
| **Procesamiento** | Lote / Script PySpark | Event Grid Trigger | Event Grid + Manual Review | Micro-batches + ML Categorization |
| **Modelos AI** | GPT-4o / GPT-4o-mini | GPT-4o-mini (Optimizado) | GPT-4o-mini + Prompt Refinement | Vision LLM + RAG Contable |
| **Excepciones** | Error Log | Error Log + Notification | Interface UI de Corrección | Auto-Corrección por Embeddings |
| **Persistencia** | Delta Lake (Silver) | Postgres + Delta Silver | Postgres + Delta Silver/Gold | Unity Catalog + Databricks SQL |