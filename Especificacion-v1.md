# Especificación Técnica y Funcional del SaaS: Motor de Facturación y Sync ERP

**Versión:** 1.0

**Estado:** Borrador de Arquitectura & Specs

**Entorno de Despliegue:** Azure + Databricks + Siigo API

---

## 1. Resumen Ejecutivo

El sistema es una plataforma SaaS B2B multi-tenant diseñada para automatizar el procesamiento de facturas de compra en PDF mediante modelos de visión por inteligencia artificial (**Vision LLMs**) en **Azure Databricks**, validar su consistencia contable/matemática y sincronizarlas de forma idempotente con la **API v1 de Siigo**.

La arquitectura adopta un enfoque **Decoupled Event-Driven**, separando las operaciones transaccionales y de gestión de usuarios (API Rest en FastAPI) del procesamiento intensivo de datos e inteligencia artificial (Lakehouse en Databricks).

---

## 2. Alcance del Sistema

* **Ingesta:** Recepción de facturas en formato PDF vía API Rest / Carga manual.
* **Procesamiento AI:** Rasterización en memoria y extracción de metadata estructurada mediante Azure OpenAI (GPT-4o / GPT-4o-mini).
* **Validación de Negocio:** Guardrails con Pydantic para verificación matemática ($Subtotal + IVA = Total$) y reglas contables.
* **Integración ERP:** Creación/consulta automática de proveedores (terceros) y registro de comprobantes de compra en Siigo API v1.
* **Gobernanza y Persistencia:** Almacenamiento desacoplado en PostgreSQL (metadata transaccional) y Delta Lake / Unity Catalog (auditoría y analítica).

---

## 3. Arquitectura de Solución y Componentes

```
┌────────────────────────────────────────────────────────────────────────┐
│ FRONTEND / CLIENTE FINAL                                               │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ (HTTPS / Bearer JWT)
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ CAPA OPERATIVA (FastAPI + PostgreSQL)                                  │
│  • Autenticación & Autorización Multi-Tenant                           │
│  • Cifrado de Credenciales Siigo (KMS / AES-256)                       │
│  • Control de Estado de Procesamiento (PENDING, EXTRACTED, SYNCED)     │
└───────────────────┬────────────────────────────────┬───────────────────┘
                    │                                │
      (Publica PDF / Evento)                   (Sincroniza Factura)
                    │                                │
                    ▼                                ▼
┌──────────────────────────────────────┐ ┌───────────────────────────────┐
│ STORAGE & MESSAGING                  │ │ ERP CONNECTOR (Siigo Client)  │
│  • ADLS Gen2 / Azure Blob (Bronze)   │ │  • Auth JWT + Auto-Refresh    │
│  • Azure Event Grid / Local Queues   │ │  • Get/Create Proveedores     │
└───────────────────┬──────────────────┘ └───────────────────────────────┘
                    │
                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│ DATA & AI ENGINE (Azure Databricks)                                    │
│  • PySpark & Medallion Architecture (Bronze -> Silver)                 │
│  • PyMuPDF (Rasterización a PNG en memoria)                            │
│  • Inferencia Vision LLM + Pydantic Validation                         │
│  • Delta Lake + Unity Catalog                                          │
└────────────────────────────────────────────────────────────────────────┘

```

---

## 4. Requisitos Funcionales y Casos de Uso

### 4.1 Ingesta de Documentos

* La API debe recibir archivos PDF y asignarle un `invoice_id` único y asociarlo al `tenant_id`.
* Almacenar el documento crudo en la capa **Bronze** de ADLS Gen2.

### 4.2 Extracción e Inferencia

* Convertir las páginas del PDF a imágenes PNG en memoria mediante `PyMuPDF` (`fitz`), evitando I/O innecesario en disco.
* Enviar la imagen codificada en Base64 a GPT-4o / GPT-4o-mini para mapear los campos clave del JSON de respuesta.

### 4.3 Validación y Reglas de Negocio (Guardrails)

* **Validación Matemática:** Forzar la regla $Subtotal + IVA = Total$ con una tolerancia máxima de $1.0 COP.
* **Estado de Error:** Si la suma falla o la confianza es baja, marcar el registro como `REQUIRES_HUMAN_REVIEW` en PostgreSQL y Delta Lake para su edición manual.

### 4.4 Sincronización con Siigo API

* **Autenticación:** Gestión de token JWT con refresco automático ante errores HTTP 401.
* **Terceros:** Buscar al proveedor por NIT. Si no existe en Siigo, crearlo dinámicamente antes de enviar el comprobante de compra.
* **Idempotencia:** Evitar duplicación de comprobantes validando el número de factura y prefijo del proveedor.

---

## 5. Especificación de Datos y Schemas

### Modelo Pydantic para Extracción (`ExtractedInvoice`)

```python
from pydantic import BaseModel, Field, field_validator
from typing import List, Optional

class InvoiceItem(BaseModel):
    account_code: Optional[str] = Field(description="Código de cuenta contable sugerido")
    description: str = Field(description="Descripción del producto o servicio")
    quantity: float = Field(default=1.0)
    price: float = Field(description="Precio unitario antes de impuestos")
    tax_id: Optional[int] = Field(default=None, description="ID de tarifa de IVA en Siigo")

class VendorInfo(BaseModel):
    nit: str = Field(description="NIT o cédula del proveedor sin caracteres especiales")
    name: str = Field(description="Razón social o nombre completo")
    email: Optional[str] = Field(default=None)

class ExtractedInvoice(BaseModel):
    invoice_number: str
    prefix: Optional[str] = Field(default="")
    issue_date: str = Field(description="Fecha de emisión YYYY-MM-DD")
    due_date: str = Field(description="Fecha de vencimiento YYYY-MM-DD")
    vendor: VendorInfo
    items: List[InvoiceItem]
    subtotal: float
    tax_amount: float
    total: float

    @field_validator("total")
    def validate_math(cls, v, values):
        subtotal = values.data.get("subtotal", 0.0)
        tax = values.data.get("tax_amount", 0.0)
        calculated = subtotal + tax
        if abs(calculated - v) > 1.0:
            raise ValueError(f"Error de cálculo: Subtotal ({subtotal}) + IVA ({tax}) != Total ({v})")
        return v

```

---

## 6. Estándares de Desarrollo y Calidad (Databricks & PySpark)

1. **Nomenclatura:**
* Archivos y Notebooks: `snake_case` con prefijo de capa (`bronze_ingest_invoices.py`, `silver_clean_invoices.py`).
* Tablas Delta / Unity Catalog: `<catalog>.<schema>.<table>` (ej. `saas_prod.silver_invoices.stg_parsed_invoices`).
* Variables de DataFrames PySpark: Uso de prefijo `df_` (`df_raw`, `df_cleansed`).


2. **Modularidad:**
* Las transformaciones PySpark deben escribirse como **funciones puras** que aceptan y retornan un `DataFrame`.
* Prohibido el uso de `.collect()` o `.toPandas()` en capas de procesamiento masivo.


3. **Flujo Interactivo (Human-in-the-Loop):**
* El agente generador de código debe solicitar aprobación y explicar las decisiones de diseño antes de modificar módulos existentes o generar más de 50 líneas de código.



---

## 7. Estimación de Costos e Infraestructura

| Entorno | Estrategia de Costo | Estimación Mensual (USD) |
| --- | --- | --- |
| **Fase MVP / Pre-Comercialización** | Serverless (Neon/Supabase + Azure Container Apps + GPT-4o-mini + Databricks Auto-Termination) | **$15.00 - $50.00 USD** |
| **Fase Escalado / Producción** | Dedicated (Azure App Service B2 + Postgres Flexible + Databricks Jobs Compute + GPT-4o) | **$155.00 - $457.00 USD** |


Se adiciona la capacidad de exportar las facturas procesadas a un archivo Excel estructurado (compatible con la plantilla de carga masiva de compras de Siigo), permitiendo al usuario realizar el cargue manual en el ERP mientras se habilita la sincronización automática por API.

---

### 📄 Adición a la Spec v1.0: Módulo de Exportación a Excel (Cargue Manual Siigo)

#### 1. Requisito Funcional Adicional (RF-1.5)

* **Generación de Plantilla Excel:** El sistema debe permitir descargar los datos extraídos y validados en formato `.xlsx`.
* **Compatibilidad con Siigo:** La estructura del archivo generado debe coincidir exactamente con los campos requeridos por la plantilla de *Importación de Compras / Facturas de Proveedor* de Siigo (Fecha de elaboración, NIT Proveedor, Nombre Proveedor, Prefijo, Factura No., Código Producto/Cuenta, Cantidad, Valor Unitario, IVA, Total).

#### 2. Arquitectura de Generación de Excel

```
[ Databricks Silver Layer ] ──> ( Pandas / OpenPyXL ) ──> [ FastAPI Endpoint ]
                                                                  │
                                                                  ▼
                                                      (.xlsx Stream / Download)

```

#### 3. Especificación Técnica de Implementación (`/src/services/excel_exporter.py`)

Se utiliza `pandas` y `openpyxl` en la capa del backend (FastAPI) o directamente en Databricks para formatear el DataFrame resultante:

```python
import pandas as pd
from io import BytesIO
from typing import List
from src.schemas.invoice import ExtractedInvoice

def generate_siigo_excel_template(invoices: List[ExtractedInvoice]) -> BytesIO:
    """
    Transforma la lista de facturas validadas al formato de plantilla plana para Siigo ERP.
    """
    rows = []
    for inv in invoices:
        for item in inv.items:
            rows.append({
                "Encabezado - Comprobante": "Factura de Compra",
                "Encabezado - Prefijo": inv.prefix or "",
                "Encabezado - Consecutivo": inv.invoice_number,
                "Encabezado - Fecha de Elaboración": inv.issue_date,
                "Tercero - Identificación": inv.vendor.nit,
                "Tercero - Sucursal": 0,
                "Detalle - Código Cuenta/Producto": item.account_code or "513595", # Cuenta por defecto
                "Detalle - Descripción": item.description,
                "Detalle - Cantidad": item.quantity,
                "Detalle - Valor Unitario": item.price,
                "Detalle - % Impuesto IVA": item.tax_id or 0,
                "Encabezado - Total Factura": inv.total
            })
    
    df_excel = pd.DataFrame(rows)
    
    output = BytesIO()
    with pd.ExcelWriter(output, engine="openpyxl") as writer:
        df_excel.to_excel(writer, index=False, sheet_name="Cargue_Siigo")
    
    output.seek(0)
    return output

```

#### 4. Endpoint en FastAPI para Descarga (`/api/v1/invoices/export/excel`)

```python
from fastapi import APIRouter, Response
from src.services.excel_exporter import generate_siigo_excel_template

router = APIRouter()

@router.get("/invoices/export/excel")
async def download_invoices_excel(batch_id: str):
    # 1. Obtener facturas validadas de la BD o Tabla Delta
    invoices = await get_validated_invoices_by_batch(batch_id)
    
    # 2. Generar archivo en memoria
    excel_stream = generate_siigo_excel_template(invoices)
    
    # 3. Retornar archivo de descarga
    headers = {
        'Content-Disposition': f'attachment; filename="cargue_siigo_lote_{batch_id}.xlsx"'
    }
    return Response(
        content=excel_stream.getvalue(),
        media_type="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        headers=headers
    )

```

---

### 🎯 Beneficios de esta Adición en la v1.0

1. **Adopción Inmediata sin Depender de Credenciales API:** Si un cliente aún no tiene habilitada su API Key en Siigo v1, puede usar el SaaS desde el día 1 descargando el Excel y cargándolo manualmente en el ERP.
2. **Plan de Respaldo (Fallback):** Ante cualquier indisponibilidad de la API de Siigo, el usuario no se detiene en su operación contable.

---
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