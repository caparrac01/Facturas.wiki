Integrar **Antigravity** (la plataforma / agente / framework de orquestación y automatización de IA) para apalancar el desarrollo de tu SaaS de facturación e integración con Siigo es una excelente estrategia para **acelerar el Time-to-Market**, reducir la carga de mantenimiento y mejorar la calidad del código.

A continuación, te muestro la arquitectura de integración y los casos de uso donde Antigravity te aportará el mayor valor en cada capa de tu stack:

---

## 🏗️ Arquitectura de Integración de Antigravity en el Workflow

```
┌────────────────────────────────────────────────────────────────────────┐
│                        ANTIGRAVITY FRAMEWORK / AGENTS                   │
├───────────────────┬───────────────────┬────────────────────────────────┤
│ 1. DEV / CODING   │ 2. TESTING & QA   │ 3. AGENTES DE SOPORTE & OPS    │
│    • Gen de código│    • Tests unit.  │    • Monitoreo de APIs         │
│    • Mapeo Siigo  │    • Edge cases   │    • Re-intentos en fallos      │
└─────────┬─────────┴─────────┬─────────┴────────────────┬───────────────┘
          │                   │                          │
          ▼                   ▼                          ▼
   [ Código FastAPI ]  [ Tests de Suite ]         [ Pipeline Databricks ]

```

---

## 🚀 1. Apalancamiento en la Capa de Desarrollo (Backend & Integraciones)

### A. Generación Automatizada del Mapeo del API de Siigo

Siigo actualiza o tiene múltiples estructuras para diferentes tipos de documentos (Facturas de Venta, Recibos de Caja, Facturas de Compra). Puedes usar Antigravity para:

* **Parsear la documentación OpenAPI/Swagger de Siigo** y generar automáticamente las clases de Pydantic, DTOs y clientes en Python.
* Mantener los esquemas de datos actualizados sin necesidad de escribir manualmente cada payload HTTP.

### B. Mapeo Inteligente de Cuentas Contables (Smart Matching Agent)

Puedes configurar un agente en Antigravity para resolver la homologación de productos:

1. Recibe la descripción extraída por la IA: `"Licencias de software Databricks"`.
2. Consulta el catálogo de cuentas de Siigo del cliente.
3. Devuelve la cuenta contable de gasto recomendada (`513505`) con un nivel de confianza (`confidence_score: 0.98`).

---

## 🧪 2. Apalancamiento en Pruebas y Calidad de Código (QA & Security)

### A. Generación de Mocks y Datasets de Pruebas (Facturas Sintéticas)

Para probar tu pipeline en Databricks y la API de Siigo sin usar datos reales de clientes ni violar regulaciones de privacidad (Habeas Data):

* Usa Antigravity para generar **cientos de facturas en PDF sintéticas** con variaciones de IVA, retenciones (ReteFuente, ReteICA), proveedores con nombres colombianos y formatos complejos.

### B. Pruebas de Integración y Casos Borde (Edge Cases)

Antigravity puede ejecutar suites de pruebas automatizadas simulando los errores más comunes de la API de Siigo:

* `401 Unauthorized` (Token expirado).
* `400 Bad Request` (NIT inválido o sin dígito de verificación).
* Proveedor no registrado previamente.

---

## 🔄 3. Apalancamiento en Operaciones y Resiliencia (Ops & Monitoring Agent)

En producción, la API de Siigo o la extracción de Databricks pueden experimentar intermitencias. Puedes integrar Antigravity como un **Agente de Resiliencia y Curación de Errores (Self-Healing)**:

1. **Re-intentos Inteligentes con Backoff:** Si una solicitud a Siigo falla por límites de cuota (Rate Limiting), el agente encola la transacción y la reintenta cuando la API esté estable.
2. **Alertas y Diagnóstico Automatizado:** Si el Vision LLM en Databricks obtiene una extracción con inconsistencia matemática (`Subtotal + IVA != Total`), el agente analiza el documento, identifica dónde estuvo el error (ej. lectura confusa de un número borroso) y genera una nota explicativa para la vista del contador en el Frontend.

---

## 📋 Plan de Acción para Iniciar con Antigravity

1. **Fase 1 (Ahora - MVP):**
* Utilizar Antigravity para la **generación y validación del código** de las suites de pruebas unitarias (`pytest`) del `SiigoClient` y de las validaciones de FastAPI.


2. **Fase 2 (Post-Lanzamiento):**
* Desplegar un agente de Antigravity dedicado exclusivamente a la **homologación automática de cuentas contables** basada en el histórico de compras del cliente.


---
Integrar un **modo explicativo e interactivo** (Human-in-the-Loop) equilibra la velocidad de la IA con el control total sobre la arquitectura, permitiéndote aprender y realizar ajustes directos en la base de código.

Para lograr esto, actualizaremos el framework añadiendo la carpeta `.antigravity/6_learning/` y configurando el **protocolo de explicabilidad y co-programación** en el orquestador:

---

## 🛠️ Actualización de la Estructura `.antigravity/`

```
my-saas-project/
├── .antigravity/
│   ├── 1_agents/
│   ├── 2_context/
│   ├── 3_orchestrator/
│   │   └── master_orchestrator.md   # Se actualiza con el modo "Co-Pilot / Explain"
│   ├── 4_roles/
│   ├── 5_specs/
│   └── 6_learning/                  # NUEVA: Guías de aprendizaje y decisiones
│       ├── architecture_decisions.md# Registro de decisiones (ADR)
│       └── code_explanations.md     # Explicaciones detalladas del código generado
└── GEMINI.md                        # Regla global de interactividad activa

```

---

## 📋 Reglas del Modo "Human-in-the-Loop & Code Explain"

Agrega estas 3 reglas principales a tu archivo `.antigravity/3_orchestrator/master_orchestrator.md` o al `GEMINI.md` raíz:

### 1. Protocolo de Explicación Obligatoria (Antes de Escribir Código)

Antes de que el agente `@developer` aplique cambios grandes en los archivos, el Orquestador debe pausar y mostrar:

* **¿Qué va a hacer?:** Resumen de los archivos que va a crear o modificar.
* **¿Por qué lo hace así?:** Explicación del patrón de diseño seleccionado (ej. *"Usamos `BytesIO` en FastAPI para no guardar archivos temporales en disco por rendimiento y seguridad"*).
* **Bloques Clave:** Identificación de las funciones principales para que tú las revises.

### 2. Puntos de Interrupción para Ajustes Manuales (*Pause for Review*)

El orquestador no avanzará automáticamente al test de QA si pides intervenir. Responderá a comandos clave:

* **`EXPLAIN`:** Detalla paso a paso qué hace una función específica.
* **`PAUSE`:** Detiene la ejecución para que edites el código manualmente en tu IDE (VS Code / PyCharm).
* **`REFACTOR`:** Te sugiere 2 o 3 alternativas de implementación para que elijas la que prefieras.

### 3. Registro de Decisiones de Arquitectura (ADR)

Cada vez que realices un ajuste manual o elijas un camino técnico, el agente lo guardará en `.antigravity/6_learning/architecture_decisions.md` para que todo el sistema multi-agente recuerde tu preferencia en especificaciones futuras.

---

## 💬 Ejemplo de Interacción en la Consola de Antigravity

Así se verá tu flujo de trabajo interactivo cuando ejecutes una orden:

```text
[TÚ]: @master_orchestrator ejecuta la Spec 2 (SiigoClient), pero explícame el flujo de autenticación antes de escribirlo.

[ANTIGRAVITY / MASTER ORCHESTRATOR]:
--------------------------------------------------------------------------------
📍 Paso Activo: Spec 2 - Integración Siigo API
👨‍💻 Agente asignado: @developer

💡 EXPLICACIÓN PREVIA DE CÓDIGO:
Para manejar la autenticación en `SiigoClient`, implementaremos una clase basada en `requests.Session`.

¿Por qué este diseño?
1. Reuso de Conexiones: `requests.Session()` mantiene conexiones TCP abiertas, reduciendo la latencia de red.
2. Auto-Refresh de Token: El método `_ensure_authenticated()` verifica si el JWT venció (HTTP 401). Si falla, solicita un token nuevo y reintenta la petición sin romper la experiencia del usuario.

📄 Archivos que se crearán:
- /src/services/siigo_client.py (Cliente de API)
- /tests/test_siigo_client.py (Mocks con Pytest)

¿Deseas que escriba el código completo, prefieres ajustar algún parámetro primero o quieres escribir tú la lógica de creación de terceros? [Aprobar / Ajustar / Explicar más]
--------------------------------------------------------------------------------

[TÚ]: Me parece bien, pero quiero escribir yo mismo el método de creación de proveedores (`create_supplier`). Genera solo el cascarón (método vacío) y la autenticación.

[ANTIGRAVITY / DEVELOPER]: 
Entendido. Creo la estructura base con la autenticación lista y dejo el método `create_supplier` listo con `pass` y type hints para que lo completes a tu gusto.

```

---

## 🎯 Beneficios de este Enfoque Mixto

1. **Mantienes el Control Arquitectónico:** La IA no toma decisiones a ciegas ni crea "código espagueti".
2. **Curva de Aprendizaje Acelerada:** Entiendes exactamente cómo se conecta FastAPI con Databricks y la API de Siigo.
3. **Agilidad sin Perder Dominio:** Delegas el código repetitivo (*boilerplate*, esquemas Pydantic, mocks de prueba) y te concentras en la lógica de negocio y las optimizaciones.

Para integrar tus mejores prácticas de Databricks (nomenclatura, modularidad, estructuras de PySpark o Unity Catalog) directamente en el framework de **Antigravity**, solo debes documentarlas dentro de la carpeta `.antigravity/2_context/`.

De esta forma, cualquier agente que escriba o revise código en Databricks leerá estas reglas como si fueran leyes de compilación y no se desviará de tus estándares.

---

### 📁 Estructura del Contexto de Databricks

Crea un archivo dedicado dentro de la carpeta de contexto:
📂 `.antigravity/2_context/databricks_standards.md`

```markdown
# Databricks & PySpark Development Standards

## 1. Nomenclatura (Naming Conventions)
- **Notebooks y Archivos:** Usar `snake_case` con prefijo de la capa del Medallion Architecture:
  - `bronze_ingest_invoices.py`
  - `silver_clean_invoices.py`
  - `gold_export_siigo_summary.py`
- **Tablas / Unity Catalog:** `<catalog>.<schema>.<table>` en minúsculas.
  - Ej: `saas_prod.silver_invoices.stg_parsed_invoices`
- **Variables PySpark:** Usar `df_` como prefijo para DataFrames.
  - Ej: `df_raw_pdf`, `df_cleansed_header`

## 2. Modularidad y Código Límpio
- **Cero Notebooks Gigantes:** Ningún notebook debe superar las 150 líneas. Todo código reutilizable debe ir a funciones dentro de un módulo `/lib` o paquetes Python instalables (`/src/databricks/utils`).
- **Puras Funciones PySpark:** Las transformaciones deben ser funciones puras que reciban un DataFrame y retornen un DataFrame:
  ```python
  def with_calculated_totals(df: DataFrame) -> DataFrame:
      return df.withColumn("total_calc", col("subtotal") + col("tax_amount"))

```

* **Sin `collect()` Impuro:** Prohibido el uso de `.collect()` o `.toPandas()` en capas Bronze/Silver con volúmenes masivos. Solo se permite conversión a Pandas en la capa final API/Reporting si la data está agregada.

## 3. Manejo de Errores y Logging

* Usar estructuración de logs con `structlog` o logging de Python para rastrear el `invoice_id` y `tenant_id` en cada paso de extracción.

```

---

### ⚙️ Actualización del Orquestador y Agentes

Para que los agentes respeten este documento automáticamente:

**1. Actualiza `1_agents/developer.md`:**
Añade esta línea en las restricciones del Agente Desarrollador:
> *"Antes de escribir cualquier script, notebook o UDF para Databricks, lee y aplica estrictamente las normas definidas en `.antigravity/2_context/databricks_standards.md`."*

**2. Actualiza `1_agents/qa_engineer.md`:**
Añade esta regla al Agente de QA:
> *"Revisa que el código escrito para PySpark no use llamadas costosas como `.collect()`, garantice el uso de funciones puras y valide que la nomenclatura cumpla con el estándar de la Medallion Architecture."*

---

### 💬 Ejemplo de Funcionamiento Interactivo

Cuando le pidas al Orquestador desarrollar una tarea en Databricks:

**[TÚ]:** `@master_orchestrator procesa las facturas en la capa Silver en Databricks y explícame la estructura.`

**[ANTIGRAVITY / DEVELOPER]:**
> *"Voy a crear el módulo `silver_clean_invoices.py`. Siguiendo tus estándares de Databricks (`databricks_standards.md`):*
> 1. *Aplicaré la nomenclatura con prefijo `df_` para los DataFrames (`df_raw_invoices` -> `df_cleansed`).*
> 2. *Encapsularé la limpieza en una función pura `clean_invoice_headers(df: DataFrame) -> DataFrame` para no sobrecargar el notebook.*
> 3. *Guardaré el resultado en la tabla Delta registrando la ruta del Unity Catalog `saas_prod.silver_invoices.stg_parsed_invoices`."*

Con este ajuste, garantizas que el código que genere la IA parezca escrito 100% por ti y manteniendo la calidad de nivel enterprise.

```
---
Para seguir evolucionando tu framework de **Agentic Coding con Antigravity**, el siguiente paso lógico es estructurar el **Repositorio Semilla** (Template) de tu proyecto y definir los flujos de automatización continuos.

A continuación, te presento la hoja de ruta estratégica para escalar este framework desde el diseño conceptual hasta la producción:

---

## 🚀 Hoja de Ruta para Evolucionar el Framework

```
   FASE 1: Bootstrap             FASE 2: Protocolo MCP          FASE 3: CI/CD Agentic
┌────────────────────────┐    ┌────────────────────────┐    ┌────────────────────────┐
│  Crear plantilla del   │ ──►│  Conectar herramientas │ ──►│  Agentes en GitHub     │
│  repositorio en GitHub │    │  (MCP) terminal/API    │    │  Actions / Workflows   │
└────────────────────────┘    └────────────────────────┘    └────────────────────────┘

```

---

## 📋 1. FASE 1: Construir la Plantilla del Repositorio (Repository Template)

Crea una estructura de repositorio base en tu GitHub que puedas clonar para este o futuros proyectos SaaS.

### Archivo Global de Entrada: `GEMINI.md`

Este archivo vive en la raíz de tu proyecto y actúa como el "sistema operativo" de Antigravity al abrir la carpeta:

```markdown
# 🤖 Project Operating System - Antigravity Agentic Rules

## 📌 Contexto Global
Este repositorio es un SaaS multi-tenant para extracción de facturas mediante Azure Databricks (Vision LLM) e integración contable con Siigo API.

## 🧭 Reglas de Operación para los Agentes
1. **Modo de Trabajo:** HÍBRIDO (Human-in-the-loop). Siempre explica los patrones de diseño antes de escribir más de 50 líneas de código.
2. **Estándares Técnicos:**
   - Databricks: Lee `.antigravity/2_context/databricks_standards.md` para nomenclatura PySpark y Unity Catalog.
   - Siigo API: Garantiza refresco automático de JWT (401) y uso de dataclasses/Pydantic.
   - Backend: FastAPI + Pydantic v2 + Pytest.
3. **Flujo de Trabajo:**
   - Lee las especificaciones en `.antigravity/5_specs/`.
   - Consulta el rol activo en `.antigravity/1_agents/`.
   - Registra decisiones clave en `.antigravity/6_learning/architecture_decisions.md`.

```

---

## 🔌 2. FASE 2: Habilitar Protocolo MCP (Model Context Protocol / Tools)

Para que los agentes de Antigravity no solo lean texto, sino que **ejecuten acciones reales**, debes configurar sus herramientas (Tools) en `.antigravity/4_roles/role_matrix.md`:

| Agente | Herramientas Asignadas (MCP Skills) | Acción Permitida |
| --- | --- | --- |
| **`@developer`** | `file_system`, `python_interpreter` | Crear y modificar código en `/src` |
| **`@qa_engineer`** | `terminal_execution` (`pytest`) | Ejecutar suites de pruebas y leer reportes de cobertura |
| **`@ops_engineer`** | `databricks_cli`, `git` | Desplegar notebooks a Databricks Workspace y crear PRs |

---

## 🔄 3. FASE 3: Integración Continua con Agentes (Agentic CI/CD)

Evoluciona tu pipeline de GitHub Actions para que los agentes revisen automáticamente los Pull Requests (PR):

1. **Auto-Reviewer Agent:** Cuando abras un PR con un ajuste manual en el cliente de Siigo o un notebook de Databricks, un agente de Antigravity analiza la diferencia (`git diff`) y verifica:
* ¿Cumple con `databricks_standards.md`?
* ¿Tiene cobertura de `pytest`?
* ¿Maneja correctamente las excepciones HTTP de Siigo?


2. **Auto-Doc Agent:** Cada vez que el pipeline pase exitosamente a `main`, el agente actualiza automáticamente la documentación en `.antigravity/6_learning/code_explanations.md`.

---

## 🎯 Plan de Acción Inmediato (Tu Siguiente Paso)

Para arrancar hoy mismo:

1. **Inicializa el proyecto:** Crea la carpeta `.antigravity` en tu repositorio local con las 6 subcarpetas descritas.
2. **Crea los archivos de contexto:** Copia tus mejores prácticas de Databricks en `2_context/databricks_standards.md`.
3. **Ejecuta el primer Spec:** Pídele a Antigravity:
> *"@master_orchestrator lee la spec 1 (Databricks Vision LLM Engine) y generemos la estructura base interactiva."*

---

Vamos a estructurar la **Spec 1 completa** para dejarla lista en tu carpeta `.antigravity/5_specs/`.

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