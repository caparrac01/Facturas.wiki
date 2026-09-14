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

