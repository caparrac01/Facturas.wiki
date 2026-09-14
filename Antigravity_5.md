¡Excelente! Vamos a estructurar la **Spec 1 completa** para dejarla lista en tu carpeta `.antigravity/5_specs/`.

Esta especificación cubre la **extracción, validación matemática y formateo de datos** usando Azure Databricks, PySpark y GPT-4o (Vision LLM), respetando todas tus reglas de negocio y estándares de desarrollo.

---

### 📄 Archivo: `.antigravity/5_specs/step_1_databricks_vision_engine.md`

```markdown
# Spec 1: Motor de Extracción con Vision LLM en Azure Databricks

## 🎯 Objetivo
Desarrollar un pipeline modular en Azure Databricks que reciba facturas de compra en formato PDF, las rasterice a imágenes PNG en memoria y extraiga la información estructurada mediante GPT-4o, garantizando validaciones matemáticas estrictas antes de enviar los datos al cliente de Siigo.

---

## 🛠️ Requisitos de Arquitectura y Estándares
1. **Nomenclatura y Limpieza:** Cumplir estrictamente con `.antigravity/2_context/databricks_standards.md` (funciones puras, prefijos `df_`, uso de Unity Catalog).
2. **Infraestructura:** Databricks Runtime 14.3+ LTS / PySpark.
3. **Modelos y Schemas:** Uso de `pydantic` v2 para forzar la salida estructurada del LLM.

---

## 📐 Contrato de Datos (Pydantic Schema)

El Agente Arquitecto (`@architect`) debe validar que la salida del modelo cumpla con esta estructura exacta en `/src/schemas/invoice.py`:

```python
from pydantic import BaseModel, Field, field_validator
from typing import List, Optional

class InvoiceItem(BaseModel):
    account_code: Optional[str] = Field(description="Código de cuenta contable de gasto sugerido")
    description: str = Field(description="Descripción del producto o servicio")
    quantity: float = Field(default=1.0)
    price: float = Field(description="Precio unitario antes de impuestos")
    tax_id: Optional[int] = Field(default=None, description="ID de tarifa de IVA en Siigo")

class VendorInfo(BaseModel):
    nit: str = Field(description="NIT o cédula del proveedor sin puntos ni guiones")
    name: str = Field(description="Razón social o nombre del proveedor")
    email: Optional[str] = Field(default=None)

class ExtractedInvoice(BaseModel):
    invoice_number: str
    prefix: Optional[str] = Field(default="")
    issue_date: str = Field(description="Fecha de emisión en formato YYYY-MM-DD")
    due_date: str = Field(description="Fecha de vencimiento YYYY-MM-DD")
    vendor: VendorInfo
    items: List[InvoiceItem]
    subtotal: float
    tax_amount: float
    total: float

    @field_validator("total")
    def validate_math(cls, v, values):
        """Regla de Negocio: Subtotal + IVA debe ser igual al Total (Tolerancia $1 COP)"""
        subtotal = values.data.get("subtotal", 0.0)
        tax = values.data.get("tax_amount", 0.0)
        calculated = subtotal + tax
        if abs(calculated - v) > 1.0:
            raise ValueError(f"Inconsistencia matemática: Subtotal ({subtotal}) + IVA ({tax}) != Total ({v})")
        return v

```

---

## 💻 Flujo de Implementación (`@developer`)

El código debe vivir en `/src/databricks/bronze_to_silver_invoices.py` y estructurarse en 3 capas puras:

1. **Rasterización en Memoria (`pdf_to_images`):**
* Convertir las páginas del PDF a imágenes PNG usando `PyMuPDF` (`fitz`) sin guardar archivos temporales en el File System (DBFS/UC Volumes).


2. **Inferencia Vision LLM (`extract_invoice_data`):**
* Enviar las imágenes codificadas en Base64 a Azure OpenAI (GPT-4o) con `response_format=ExtractedInvoice`.


3. **Escritura en Delta Table (`write_to_silver`):**
* Registrar la factura procesada en la tabla Delta de Unity Catalog: `saas_prod.silver_invoices.stg_parsed_invoices`.



---

## 🧪 Pruebas de Calidad (`@qa_engineer`)

El Agente QA debe ejecutar en terminal:

```bash
pytest tests/test_vision_engine.py --cov=src/databricks --cov-report=term-missing

```

**Escenarios obligatorios a probar:**

1. **Factura Correcta:** Subtotal + IVA = Total pasa la validación sin errores.
2. **Inconsistencia Matemática:** Inyección de un total alterado que dispara el `ValueError` de Pydantic.
3. **NIT Formato:** Extracción limpia de NIT descartando caracteres especiales o dígito de verificación mal ubicado.

---

## 🚨 Manejo de Errores y Self-Healing Loop

Si la extracción falla o rompe la validación matemática:

1. El error se captura y la factura se marca con estado `REQUIRES_HUMAN_REVIEW` en la tabla Delta.
2. Se genera un registro de auditoría con la razón exacta del fallo (ej. *"Lectura borrosa del subtotal"*).

```

---

### 🚀 Siguiente Paso sugerido

¡Tu carpeta `.antigravity` ya tiene todos sus cimientos listos! 

Puedes abrir tu entorno de desarrollo, copiar la estructura y ejecutar tu primer prompt interactivo en Antigravity:

> *"@master_orchestrator lee la Spec 1 en `.antigravity/5_specs/step_1_databricks_vision_engine.md`. Explícame la arquitectura propuesta antes de empezar a crear los archivos en `/src`."*

```