Estimación de costos mensuales para la arquitectura **Decoupled Event-Driven Lakehouse & Microservices** descrita, parametrizada para una operación de volumen **inicial/medio en Colombia** (procesando un rango aproximado de 5.000 a 15.000 facturas/mes en Azure East US / South Central US).

---

### 📊 Cuadro de Costos Estimados (Mensual)

| Componente | Servicio de Nube / API | Configuración / Tier Sugerido | Costo Estimado (USD/mes) |
| --- | --- | --- | --- |
| **Capa Operativa** | Azure App Service (FastAPI) | B2 / B3 Basic (2 Cores, 4-7 GB RAM) | $55.00 - $75.00 |
| **Base de Datos Operativa** | Azure Database for PostgreSQL | Flexible Server (Burstable B1ms / B2s) | $25.00 - $65.00 |
| **Almacenamiento Crudo** | Azure Data Lake Storage Gen2 | Standard Hot (LRS) + Read/Write Operations | $5.00 - $15.00 |
| **Data & AI Engine** | Azure Databricks (Jobs Compute) | Jobs Light / Standard Cluster (2-4 worker nodes, Serverless Compute opcional) | $40.00 - $120.00 |
| **Inferencia Vision LLM** | Azure OpenAI (GPT-4o / GPT-4o-mini) | ~10.000 facturas/mes (~1.5K tokens entrada + 300 salida por PDF de 1-2 pág) | $30.00 - $180.00 |
| **Integración / Mensajería** | Azure Event Grid / Queue Storage | ~50.000 operaciones al mes | $0.50 - $2.00 |
| **API Siigo (ERP)** | API Siigo v1 | Licenciamiento Siigo API (depende del plan contratado) | *Variable por cliente* |
| **TOTAL ESTIMADO** |  |  | **$155.00 - $457.00 USD/mes** |

---

### 💡 Drivers Clave de Optimización de Costos

* **Substitución de Modelo Vision:** Si usas **GPT-4o-mini** en lugar de GPT-4o estándar para facturas con estructura clara o mediante un prompt bien ajustado, el costo por lectura de PDF se reduce hasta en un 80% (pasando de ~$0.015 USD por factura a ~$0.002 USD).
* **Databricks Jobs Compute vs. Interactive:** Ejecutar el pipeline de procesamiento mediante **Databricks Workflow Jobs** (apagar el cluster al terminar la ingesta o procesar en *micro-batches*) cuesta hasta un 3x menos que mantener un cluster interactivo encendido todo el día ($0.15/DBU vs $0.40+/DBU).
* **Postgres Burstable:** Iniciar con una instancia Flexible Server B1ms para desarrollo/MVP y escalar a General Purpose solo cuando el tráfico de peticiones en FastAPI requiera alta concurrencia.


Para mantener la estructura lista y escalar sin incurrir en costos fijos altos durante la fase de desarrollo, validación y MVP (pre-comercialización), la clave es adoptar una estrategia **Serverless & Pay-Per-Use**.

Esta estrategia reduce la factura mensual de un estimado de **~$155 - $457 USD/mes** a solo **~$15 - $50 USD/mes** mientras no haya tráfico constante de clientes.

---

### 📉 Estrategia de Reducción de Costos por Componente

| Componente | Opción Producción | Opción Pre-Comercialización (Ahorro) | Costo Estimado MVP | % Ahorro |
| --- | --- | --- | --- | --- |
| **Capa Operativa** | Azure App Service B2 ($55/mes) | **Render / Railway / Fly.io** (Free Tier / Starter) o **Azure Container Apps** (Scale-to-zero) | $0.00 - $5.00 USD | **~90%** |
| **Base de Datos** | Azure Postgres Flexible ($25-$65/mes) | **Neon.tech / Supabase** (PostgreSQL Serverless con auto-suspend) | $0.00 - $5.00 USD | **~90%** |
| **Databricks / ETL** | Cluster de Jobs encendido por horario | **Databricks Community / Local Development** + **Serverless Jobs** (pago estricto por segundo) | $0.00 - $10.00 USD | **~80%** |
| **Inferencia Vision LLM** | GPT-4o directo ($0.015/factura) | **GPT-4o-mini** o pipeline híbrido (OCR local + LLM solo para extracción) | $2.00 - $10.00 USD | **~80%** |
| **Storage / Queues** | ADLS Gen2 + Event Grid | Azure Blob Storage LRS Hot + Localstack para desarrollo local | $1.00 USD | **~80%** |

---

### 🛠️ Acciones Concretas para Implementar Hoy

**1. FastAPI & PostgreSQL en Entornos Gratuitos / Serverless**

* **Base de Datos:** Utiliza plataformas como **Neon.tech** o **Supabase**. Ofrecen PostgreSQL gestionado con un *tier* gratuito suficiente para el desarrollo y suspenden la base de datos automáticamente si no hay peticiones (Compute a $0 mientras duermes).
* **Backend:** Despliega FastAPI en **Azure Container Apps** configurado con `minReplicas = 0`. El contenedor se apaga totalmente cuando no recibe peticiones HTTP y solo cobra por segundo ejecutado durante las pruebas.

**2. Optimización de Databricks para Entornos de Pruebas**

* **Desarrollo 100% Local con Databricks Connect v2:** Desarrolla y prueba las transformaciones PySpark localmente en tu máquina usando VS Code o Jupyter Notebooks. Sube y ejecuta en el cluster de Databricks únicamente las pruebas de integración final.
* **Auto-Termination agresivo:** Si usas un cluster Single Node en Azure Databricks para pruebas manuales, configúralo con **Auto-Termination a los 10-15 minutos** de inactividad para evitar cobros residuales por descuido.
* **Databricks Community Edition / Local PySpark:** Para construir la lógica de la Medallion Architecture sin gastar DBUs de Azure, utiliza `pyspark` local con soporte Delta Lake en tu entorno virtual de Python.

**3. Optimización del Motor Vision LLM (Azure OpenAI)**

* **Model Routing (GPT-4o-mini):** Utiliza **GPT-4o-mini** para la fase de pruebas y extracción inicial. Su costo de entrada/salida es hasta **10 veces menor** que GPT-4o estándar y conserva un nivel de precisión excelente para estructurar JSON mediante Pydantic.
* **Preprocesamiento Local de Imágenes:** Realiza la conversión de PDF a PNG con `PyMuPDF` (`fitz`) y el recálculo/recorte del área de interés (header y tabla de ítems) de forma local antes de enviar la imagen al API, reduciendo la cantidad de *tokens* de visión consumidos.

**4. Mapeo y Mocks de Siigo API**

* **Mock Local de Siigo:** Desarrolla un servicio de simulación (*MockServer* con FastAPI) para probar todo el flujo de autenticación, renovación de JWT, creación de terceros y envío de facturas sin realizar llamadas reales a la API de producción o consumir cuotas de reintentos mientras depuras.