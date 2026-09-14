Para la **Fase 1 (MVP de Lanzamiento)**, el objetivo es construir una arquitectura limpia, segura y de bajo costo que cumpla impecablemente la promesa central: **recibir facturas (PDF/Imagen), extraer los datos con IA, permitir una aprobación humana rápida y registrar la compra en Siigo**.

En esta fase inicial, la arquitectura prioriza la **simplicidad operativa** y la **alta precisión en la extracción**, evitando sobreingeniería pero dejando las bases listas para escalar a la Fase 2.

---

## 🏗️ Diagrama de Arquitectura - Fase 1 (MVP)

```
[ USUARIO / CONTADOR ]
        │
        ▼ (HTTPS / REST)
┌────────────────────────────────────────────────────────────────────────┐
│                        1. CAPA WEB & FRONTEND                          │
│  • Next.js / React (Dashboard de carga, vista previa y aprobación)     │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼ (API REST)
┌────────────────────────────────────────────────────────────────────────┐
│                        2. CAPA DE API & CONTROL                        │
│  • FastAPI (Python)                                                    │
│  • Supabase Auth (Manejo de usuarios y sesiones)                       │
│  • Secret Manager / Fernet (Descifrado temporal de API Key de Siigo)    │
└──────────────────┬────────────────────────────────┬────────────────────┘
                   │                                │
                   ▼ (Subida de Archivos)           ▼ (Cálculos & Prompts)
┌──────────────────────────────────────┐  ┌──────────────────────────────┐
│  3. ALMACENAMIENTO DE ARCHIVOS       │  │ 4. BASE DE DATOS TRANSACCIONAL│
│  • Azure Blob Storage / AWS S3       │  │ • PostgreSQL (Supabase / RDS)│
│    /tenants/{org_id}/raw/invoice.pdf │  │   (Usuarios, Invoices, Mappings)│
└──────────────────┬───────────────────┘  └──────────────▲───────────────┘
                   │                                     │
                   ▼ (Lectura de Bytes)                  │ (Guardado de JSON)
┌────────────────────────────────────────────────────────┴───────────────┐
│              5. MOTOR DE INTELIGENCIA DE DATOS & IA                    │
│  • Databricks Serverless / Notebook Service                            │
│    ├── PDF Sanitization (pdf2image -> Rasterización PNG)               │
│    ├── Vision LLM (Azure OpenAI GPT-4o / Llama 3.2 Vision)             │
│    └── Math & Tax Guardrails (Validación Subtotal + IVA = Total)       │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
                                    ▼ (JSON Validado + Clic de Aprobación)
┌────────────────────────────────────────────────────────────────────────┐
│                   6. INTEGRACIÓN Y EJECUCIÓN SIIGO                     │
│  • Siigo API Client (Python Requests)                                  │
│    ├── POST /auth (Token JWT)                                          │
│    ├── GET/POST /v1/customers (Crear/Buscar Proveedor por NIT)        │
│    └── POST /v1/purchases (Contabilizar Factura de Compra)             │
└────────────────────────────────────────────────────────────────────────┘

```

---

## 💻 Componentes Detallados de la Fase 1

### 1. Capa Web & Frontend (Next.js / React)

Es la pantalla donde interactúa el cliente (el contador o la PYME).

* **Pantalla de Carga (Drag & Drop):** Permite arrastrar 1 o múltiples archivos PDF/Imágenes.
* **Visor Dividido (Split View):** A la izquierda muestra el PDF renderizado; a la derecha muestra los campos extraídos (Número de factura, NIT, Proveedor, Subtotal, IVA, Total).
* **Botón de Acción Directa:** "Aprobar y Enviar a Siigo".

### 2. Capa de API & Control (FastAPI + Supabase Auth)

El backend ligero que coordina las operaciones:

* **Autenticación:** Valida el token del usuario y asegura a qué `organization_id` pertenece.
* **Gestión de Archivos:** Recibe los PDFs y los sube a Azure Blob Storage.
* **Orquestador Siigo:** Ejecuta las llamadas hacia los endpoints de Siigo cuando el usuario aprueba la factura.

### 3. Almacenamiento de Archivos (Azure Blob Storage / AWS S3)

* Almacena los PDFs/Imágenes organizados por inquilino: `/tenants/{org_id}/raw/2026/08/{file_id}.pdf`.
* Utiliza **URLs firmadas (SAS Tokens / Pre-signed URLs)** de corta duración (15 min) para que el frontend pueda desplegar la imagen en pantalla de forma segura sin hacer público el bucket.

### 4. Base de Datos Transaccional (PostgreSQL)

Mantiene el estado operacional de las facturas. Para la Fase 1 solo necesitas 4 tablas principales:

* `organizations`: Datos de las PYMEs registradas.
* `siigo_credentials`: `username` y `access_key` cifradas con Fernet (AES-128).
* `invoices`: Registro de cada factura procesada, su estado (`PENDING`, `APPROVED`, `ERROR_SIIGO`), los totales y el ID devuelto por Siigo.
* `account_mappings`: Reglas sencillas guardadas por cliente (ej: *"Las facturas de AWS van a la cuenta contable 513505"*).

### 5. Motor de IA y Extracción (Databricks + Vision LLM)

Es el núcleo de procesamiento. En la Fase 1 se encarga de tres tareas críticas:

1. **Sanitización del PDF:** Convierte el PDF a imágenes PNG estériles (`pdf2image`) para mitigar cualquier inyección de código o scripts maliciosos.
2. **Inferencia de Visión:** Envía la imagen al modelo de visión (Azure OpenAI GPT-4o o Llama 3.2 Vision en Databricks Model Serving) con un prompt estructurado.
3. **Validación de Reglas (Guardrails):**
* Verifica matemáticamente: `Subtotal + Impuestos == Total`.
* Si la diferencia es mayor a $1 COP, marca la factura con la bandera `REQUIRES_MANUAL_CHECK`.



### 6. Integrador con Siigo Nube (`Siigo API Client`)

Modulo Python integrado en el backend que ejecuta la secuencia transaccional:

1. Pide token a `[https://api.siigo.com/auth](https://api.siigo.com/auth)`.
2. Consulta el NIT del proveedor en `GET /v1/customers?identification={NIT}`.
3. Si el proveedor no existe en el Siigo del cliente, lo crea automáticamente vía `POST /v1/customers`.
4. Crea la compra vía `POST /v1/purchases`.

---

## ⏱️ Flujo de Datos Paso a Paso (Paso del Documento)

```
[1. Usuario sube factura.pdf]
           │
           ▼
[2. FastAPI guarda en Storage y registra registro PENDING en Postgres]
           │
           ▼
[3. Databricks lee archivo ➔ Rasteriza PNG ➔ Llama Vision LLM]
           │
           ▼
[4. LLM devuelve JSON ➔ Validaciones matemáticas aprueban los montos]
           │
           ▼
[5. Se actualiza Postgres ➔ Frontend muestra los datos al Contador]
           │
           ▼
[6. Contador da clic en "Aprobar y Registrar en Siigo"]
           │
           ▼
[7. FastAPI recupera clave Siigo ➔ Crea Tercero ➔ Registra Compra POST /v1/purchases]
           │
           ▼
[8. Estado cambia a PROCESSED_IN_SIIGO y se guarda Comprobante ID]

```

---

## 🎯 Criterios de Éxito del MVP (Fase 1)

* **Tiempo de Extracción:** Menos de 5 a 8 segundos desde que se sube el PDF hasta que aparece en pantalla.
* **Precisión de IA:** > 95% de precisión en la extracción de campos cabecera (NIT, Fecha, Total).
* **Cero Digitación:** El contador solo debe hacer clic en "Aprobar" sin necesidad de corregir números manualmente en el 90% de los casos.
* **Integración Exitosa:** Registro correcto del comprobante contable dentro del software Siigo Nube del cliente.

---