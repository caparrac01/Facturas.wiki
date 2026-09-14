
Para convertir este pipeline técnico en un **SaaS B2B (Software as a Service) rentable** por suscripción, el secreto no es solo vender la "extracción de datos" (que muchas empresas ven como un *commodity*), sino **resolver un dolor operativo financiero crítico**: el tiempo manual en digitación, los errores humanos en contabilidad y el riesgo de fraude tributario.

Dado tu perfil como **Data Architect**, tienes la ventaja competitiva de estructurar una plataforma robusta, segura y escalable.

A continuación, tienes la hoja de ruta estratégica y técnica para evolucionar este caso de uso hacia un producto comercializable por suscripción:

---

## 1. Evolución del Producto: De "Pipeline de Databricks" a "SaaS de Automatización Contable"

Ningún cliente corporativo o PYME va a interactuar con un Notebook de Databricks. La arquitectura debe evolucionar para ofrecer una experiencia sencilla de usuario (UI/UX) o una integración API invisibles.

```
                  ┌─────────────────────────────────────────┐
                  │          CAPA DE ENTRADA (SaaS)         │
                  │  (Web Portal / WhatsApp Bot / Email)    │
                  └────────────────────┬────────────────────┘
                                       │ (Subida de archivos / Webhooks)
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │        API GATEWAY / ORQUESTACIÓN       │
                  │         (FastAPI + Celery / Redis)      │
                  └────────────────────┬────────────────────┘
                                       │ (Procesamiento Serverless/Batch)
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │     DATABRICKS / BACKEND ANALÍTICO      │
                  │ (Llama Vision/OpenAI + Validation Engine)│
                  └────────────────────┬────────────────────┘
                                       │ (Exportación & Sync)
                                       ▼
                  ┌─────────────────────────────────────────┐
                  │           SISTEMAS DESTINO (ERP)        │
                  │  (Excel / Siigo / SAP / QuickBooks API) │
                  └─────────────────────────────────────────┘

```

---

## 2. Puntos Clave para Diferenciarte (Tu Propuesta de Valor)

Para que las empresas paguen una suscripción mensual en lugar de usar un convertidor gratuito de PDF a Excel de internet, debes incluir **reglas de negocio y valor añadido**:

### A. Validación y Reglas de Negocio en Tiempo Real

* **Validación Matemática:** Verifica automáticamente que `Subtotal + Impuestos = Total`. Si hay un centavo de diferencia, marca la factura para "Revisión Humana".
* **Validación Tributaria / Anti-Fraude:** Cruza el NIT del proveedor con listas de la DIAN / entidades tributarias locales para alertar si es una empresa ficticia o si el IVA/retención está mal calculado.
* **Detección de Duplicados:** Almacena el hash del archivo o el `Número de Factura + NIT` para evitar que la empresa pague la misma factura dos veces.

### B. Mapeo Inteligente a Catálogo de Cuentas (Categorización Automática)

* Las empresas no solo quieren los datos en Excel; quieren saber a qué **cuenta contable** imputar el gasto.
* Puedes entrenar o guiar al LLM con un prompt del estilo: *"Basado en los ítems de esta factura y la actividad económica del proveedor, clasifica este gasto en: [Materiales, Servicios Públicos, Viáticos, Mantenimiento]"*.

### C. Múltiples Canales de Ingesta (Cero Ficción)

* **Email Ingestion:** Asigna a cada cliente una dirección de correo (ej. `miempresa@tu-saas.com`). Cuando sus proveedores les envíen facturas por correo, el sistema las procesa automáticamente sin que nadie tenga que descargarlas ni subirlas.
* **WhatsApp Bot:** Ideal para viáticos y facturas en campo. El empleado le toma una foto a la factura del almuerzo/combustible, la envía por WhatsApp y el sistema la procesa al instante.

---

## 3. Estrategia de Monetización (Modelos de Suscripción)

El esquema ideal para B2B en procesamiento de documentos es **Suscripción Fija + Pago por Uso (Tiered Usage)**:

| Plan | Tarifa Mensual (Sugerida) | Incluye | Dirigido a |
| --- | --- | --- | --- |
| **Starter** | ~$30 USD / mes (~$120.000 COP) | Hasta 150 facturas/mes + Exportación a Excel | Pequeños negocios, firmas de contadores independientes. |
| **Pro** | ~$90 USD / mes (~$360.000 COP) | Hasta 600 facturas/mes + Email Ingest + Validación DIAN/Tributaria | PYMES, empresas con departamento de compras. |
| **Enterprise** | Custom ($250+ USD / mes) | Volumen ilimitado + Integración API directa con ERP (Siigo, SAP, Zoho) | Grandes empresas, cadenas de restaurantes, constructoras. |

> **Cálculo de rentabilidad:**
> * El costo de procesar 1 factura con un LLM de Visión (vía API) oscila entre **$0.002 y $0.01 USD** (~$8 a $40 COP).
> * Un plan de 150 facturas te cuesta en infraestructura de procesamiento menos de **$1.5 USD**.
> * Tu margen de ganancia bruto supera el **85 - 90%**.
> 
> 

---

## 4. Hoja de Ruta de Ejecución (Paso a Paso)

### Fase 1: Creación del MVP Comercial (2 a 3 Semanas)

1. **Frontend Sencillo:** Crea un panel básico con Streamlit o Next.js donde un usuario pueda registrarse, subir 10 archivos PDF/imágenes arrastrándolos y descargar el Excel consolidado con el formato impecable de tu plantilla.
2. **Sistema de Créditos:** Implementa Stripe o MercadoPago para gestionar cobros recurrentes y el conteo de facturas procesadas.

### Fase 2: Estrategia de Aceleración y Ventas (Go-To-Market)

1. **Ataca a los "Multiplicadores" (Contadores y Firmas Contables):**
* En lugar de venderle a 100 empresas individuales, vende tu SaaS a **firmas de contabilidad**. Un solo contador maneja entre 10 y 30 clientes. Si le ahorras 20 horas de digitación manual a la semana, te pagará la suscripción sin dudarlo.


2. **Demo Comparativo:** Crea un video corto de 45 segundos comparando:
* *A la izquierda:* Una persona digitando una factura a mano en Excel (tarda ~3 minutos).
* *A la derecha:* Tu plataforma procesando 50 facturas en 10 segundos y entregando el reporte consolidado.



### Fase 3: Integración Ecosistema (Skins & APIs)

1. Desarrolla plugins o exportadores directos hacia los software contables más usados en la región (por ejemplo, exportadores compatibles con la plantilla de carga masiva de Siigo, World Office o QuickBooks).


**¡Totalmente posible!** Y este es precisamente el paso que convierte una herramienta útil en un **SaaS B2B imprescindible** por el que las empresas pagarán una suscripción alta sin pensarlo.

Escribir las facturas directamente en **Siigo Nube** elimina por completo la digitación manual del departamento de contabilidad.

La integración técnica se realiza utilizando la **API oficial de Siigo Nube** (`Siigo API v1`), conectando la salida estructurada de tu pipeline en Databricks con la contabilidad del cliente.

---

## 🏗️ Arquitectura de Integración con Siigo

En lugar de generar solo un archivo Excel, tu sistema se encargará de realizar llamadas HTTP autenticadas hacia los endpoints de Siigo del cliente.

```
┌──────────────────────────┐
│ Factura (PDF / Imagen)   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Databricks + Vision LLM  │ ──> Extrae JSON (NIT, Items, Total, Retenciones)
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ API Wrapper / Integrador │ ──> 1. Autentica token de Siigo del cliente
└────────────┬─────────────┘     2. Busca o crea el Tercero (Proveedor)
             │                   3. Mapea ítems/gastos a cuentas contables
             ▼                   4. POST /v1/purchases (Crear Factura de Compra)
┌──────────────────────────┐
│  Siigo Nube del Cliente  │ ──> Factura causada automáticamente en contabilidad
└──────────────────────────┘

```

---

## 💻 Paso a Paso Técnico para Integrar con Siigo

### 1. Gestión de Credenciales y Autenticación

Cada cliente te proporcionará desde su cuenta de Siigo Nube dos datos:

* `Username` (Correo del usuario API)
* `Access Key` (Llave API generada en Siigo)

Tu sistema genera un Token JWT para autenticar cada petición:

```python
import requests

def get_siigo_token(username, access_key):
    url = "https://api.siigo.com/auth"
    payload = {
        "username": username,
        "access_key": access_key
    }
    headers = {"Content-Type": "application/json"}
    
    response = requests.post(url, json=payload, headers=headers)
    if response.status_code == 200:
        return response.json().get("access_token")
    else:
        raise Exception(f"Error de autenticación Siigo: {response.text}")

```

---

### 2. Verificar/Crear el Proveedor (Tercero)

Antes de causar la factura de compra, debes validar si el proveedor (extraído por tu LLM) ya existe en Siigo usando su **NIT/RUT**. Si no existe, lo creas automáticamente mediante la API.

* **Buscar tercero:** `GET [https://api.siigo.com/v1/customers?identification=](https://api.siigo.com/v1/customers?identification=){NIT}`
* **Crear tercero:** `POST [https://api.siigo.com/v1/customers](https://api.siigo.com/v1/customers)`

---

### 3. Registrar la Factura de Compra (`POST /v1/purchases`)

Una vez extraídos los datos del PDF/imagen, tu pipeline enviará el payload JSON exacto que requiere Siigo para registrar una **Factura de Compra / Gasto**:

```python
def crear_factura_compra_siigo(token, datos_factura, proveedor_id):
    url = "https://api.siigo.com/v1/purchases"
    
    headers = {
        "Content-Type": "application/json",
        "Authorization": f"Bearer {token}"
    }
    
    # Payload estructurado de acuerdo a la API de Siigo
    payload = {
        "document": {
            "id": 2450  # ID del tipo de comprobante (Factura de Compra) en el Siigo del cliente
        },
        "date": datos_factura["fecha_emision"],
        "supplier": {
            "identification": proveedor_id
        },
        "cost_center": 1, # Opcional: Centro de costos
        "items": [
            {
                "code": "GASTO01",  # Código del servicio/producto mapeado
                "description": item["descripcion"],
                "quantity": item["cantidad"],
                "price": item["precio_unitario"],
                "taxes": [
                    {
                        "id": 1234, # ID del impuesto (IVA 19%, Retefuente, etc.)
                    }
                ]
            } for item in datos_factura["items"]
        ],
        "payments": [
            {
                "id": 5678, # ID de la forma de pago (Crédito Proveedores / Caja)
                "value": datos_factura["total"],
                "due_date": datos_factura["fecha_emision"]
            }
        ]
    }
    
    response = requests.post(url, json=payload, headers=headers)
    return response.json()

```

---

## ⚡ El "Secreto" del Producto para que sea Comercializable

Conectar la API es la parte técnica. Para que las empresas se enamoren de tu plataforma, debes resolver los **3 dolores de cabeza** que ocurren en la vida real:

### A. Pantalla de Homologación / Mapeo de Cuentas (Mapping UI)

En las facturas de los proveedores los ítems vienen con cualquier texto (ej: *"Servicio de hosting y servidores cloud"*). En el Siigo del cliente, eso debe registrarse en la cuenta de gasto `"513505 - Servicios Tecnológicos"`.

* **Solución:** Crea una pantalla muy sencilla en tu plataforma donde, la primera vez que aparezca un ítem nuevo, el usuario elija a qué cuenta o producto de Siigo corresponde. El sistema aprende esa regla y las siguientes facturas las asocia **100% automático**.

### B. Manejo de Retenciones e Impuestos (ReteFuente, ReteICA, IVA)

En Colombia, las facturas de compra requieren calcular retenciones según la actividad del proveedor o el monto.

* Tu backend puede usar el LLM para leer los totales de retención del PDF o calcularlas automáticamente antes de enviarlas a la API de Siigo.

### C. Flujo de Aprobación Human-in-the-Loop (Revisar antes de contabilizar)

Las empresas le tienen miedo a que un bot contabilice algo mal automáticamente.

* **Flujo ideal:**
1. El bot procesa el archivo.
2. Muestra una vista previa: *"Factura de AWS por $500.000 COP lista para subir a Siigo"*.
3. El contador hace **un solo clic en "Aprobar y Enviar a Siigo"**.
4. La API de Siigo responde con el número de documento contabilizado.

---

## 💰 ¿Cuánto puedes cobrar por esta solución?

Cuando pasas de entregar un **Excel** a entregar la **factura contabilizada en Siigo**, el valor percibido se multiplica por 5.

* **Suscripción PYME:** ~$80 - $150 USD/mes (~$300.000 a $600.000 COP) por procesar hasta 300 facturas/mes e integrarlas directo a su Siigo.
* **Suscripción Contadores / Firmas:** ~$250 - $400 USD/mes por conectar múltiples cuentas de Siigo de diferentes clientes.

---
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

Para incorporar la **descarga de un reporte en Excel o CSV** en la **Fase 1 (MVP)**, adaptamos la arquitectura para que el usuario pueda exportar los datos contables extraídos, ya sea para auditoría interna, revisión previa a la contabilización o para importar masivamente en sistemas que no usen la API directa.

---

## 🏗️ Actualización de la Arquitectura - Fase 1 (Con Exportación)

Añadimos un **módulo generador de reportes** en el Backend (FastAPI) y una acción directa en la interfaz del Frontend (Next.js):

```
                                    ┌────────────────────────────────────┐
                                    │      FRONTEND (Next.js)            │
                                    │  • Vista de Tabla de Facturas      │
                                    │  • [Botón] "Descargar Excel / CSV" │
                                    └─────────────────┬──────────────────┘
                                                      │
                                                      ▼ (GET /invoices/export?format=xlsx)
┌─────────────────────────────────────────────────────┴──────────────────────────────────────────────────────┐
│                                             FASTAPI BACKEND                                                │
│                                                                                                            │
│  ┌───────────────────────────────┐      ┌───────────────────────────────┐     ┌─────────────────────────┐  │
│  │ 1. Consulta SQL en Postgres   │ ───> │ 2. Generación en Memoria      │ ───>│ 3. Respuesta Streaming  │  │
│  │    (Filtrado por Org y Fecha) │      │    (Pandas / OpenPyXL)        │     │    (FileResponse / Blob)│  │
│  └───────────────────────────────┘      └───────────────────────────────┘     └─────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

```

---

## 📌 Modificaciones Específicas por Componente

### 1. Frontend (Next.js / React)

* **Acciones en Lote (Bulk Actions):** En la tabla de facturas procesadas, se agrega una casilla para seleccionar múltiples facturas y un menú desplegable: **"Exportar Selección" -> [ Excel (.xlsx) | CSV (.csv) ]**.
* **Filtros por Fecha y Estado:** Permite exportar, por ejemplo, *"Todas las facturas aprobadas del mes de agosto 2026"*.

### 2. Capa de API Backend (FastAPI)

Se crea un endpoint dedicado que genera el archivo **al vuelo en memoria** (usando `BytesIO`) para evitar escribir archivos temporales en el disco del servidor, garantizando máxima velocidad y seguridad de los datos:

* **Endpoint:** `GET /api/v1/invoices/export`
* **Parámetros:** `format` (`excel` o `csv`), `start_date`, `end_date`, `status` (`PENDING`, `APPROVED`, `PROCESSED_IN_SIIGO`).
* **Librerías sugeridas en Python:** `pandas` y `openpyxl`.

---

## 💻 Implementación del Endpoint de Exportación (FastAPI)

Aquí tienes el código listo para integrar en tu servicio de FastAPI:

```python
import io
from fastapi import APIRouter, Depends, Query, HTTPException
from fastapi.responses import StreamingResponse
import pandas as pd
from typing import Optional
from datetime import date

router = APIRouter(prefix="/api/v1/invoices", tags=["Invoices"])

@router.get("/export")
async def export_invoices(
    export_format: str = Query("xlsx", regex="^(xlsx|csv)$"),
    start_date: Optional[date] = None,
    end_date: Optional[date] = None,
    # db: Session = Depends(get_db),
    # current_user: User = Depends(get_current_user)
):
    """
    Exporta las facturas procesadas a un archivo Excel (.xlsx) o CSV (.csv).
    """
    # 1. Recuperar facturas desde PostgreSQL (filtrado por tenant/organización)
    # Ejemplo de estructura de datos obtenida de la BD:
    data = [
        {
            "ID Factura": "INV-001",
            "Fecha Emisión": "2026-08-15",
            "NIT Proveedor": "900123456-1",
            "Proveedor": "Servicios Cloud S.A.S.",
            "Concepto / Ítem": "Suscripción Servidores Databricks",
            "Cuenta Contable Sugerida": "513505",
            "Subtotal (COP)": 1500000.0,
            "IVA (COP)": 285000.0,
            "Total (COP)": 1785000.0,
            "Estado Siigo": "PROCESSED_IN_SIIGO",
            "ID Comprobante Siigo": "CC-2026-89"
        },
        {
            "ID Factura": "INV-002",
            "Fecha Emisión": "2026-08-20",
            "NIT Proveedor": "800987654-3",
            "Proveedor": "Papelería Nacional LTDA",
            "Concepto / Ítem": "Resmas de Papel y Papelería",
            "Cuenta Contable Sugerida": "519530",
            "Subtotal (COP)": 200000.0,
            "IVA (COP)": 38000.0,
            "Total (COP)": 238000.0,
            "Estado Siigo": "PENDING",
            "ID Comprobante Siigo": "N/A"
        }
    ]

    if not data:
        raise HTTPException(status_code=404, detail="No hay facturas disponibles para exportar.")

    df = pd.DataFrame(data)
    stream = io.BytesIO()

    # 2. Generación según el formato solicitado
    if export_format == "xlsx":
        with pd.ExcelWriter(stream, engine="openpyxl") as writer:
            df.to_excel(writer, index=False, sheet_name="Facturas Procesadas")
        
        stream.seek(0)
        filename = f"reporte_facturas_{date.today().strftime('%Y%m%d')}.xlsx"
        media_type = "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"

    else:  # CSV
        # Se usa codificación utf-8-sig para que Excel abra correctamente los caracteres especiales (ñ, acentos)
        stream.write(df.to_csv(index=False, encoding="utf-8-sig").encode("utf-8-sig"))
        stream.seek(0)
        filename = f"reporte_facturas_{date.today().strftime('%Y%m%d')}.csv"
        media_type = "text/csv"

    # 3. Retornar respuesta de descarga
    headers = {
        "Content-Disposition": f"attachment; filename={filename}"
    }
    return StreamingResponse(stream, media_type=media_type, headers=headers)

```

---

## 🎯 Beneficios de esta Adición en la Fase 1

1. **Flexibilidad para el Contador:** Si el cliente prefiere validar en Excel antes de enviar a Siigo, o si usa un software contable distinto temporalmente, no queda bloqueado.
2. **Plantilla de Carga Masiva a Siigo:** Puedes adaptar las columnas del Excel/CSV exportado para que coincidan exactamente con el **formato oficial de importación por archivo plano de Siigo**, sirviendo como plan de respaldo si la API de Siigo experimenta caídas o intermitencias.

---