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