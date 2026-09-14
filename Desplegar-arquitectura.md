Para desplegar la arquitectura optimizada de bajo costo (**Serverless / MVP**) que soporte tu SaaS, la opción más eficiente es utilizar **Terraform** como Infraestructura como Código (IaC) para Azure y plataformas Serverless.

A continuación tienes la guía paso a paso con los módulos clave para levantar esta infraestructura.

---

### 🧱 1. Componentes y Herramientas a Desplegar

* **Base de Datos:** Neon.tech o Supabase (PostgreSQL Serverless) para el tier gratuito / auto-suspend.
* **Backend:** Azure Container Apps (FastAPI con `minReplicas = 0`).
* **Almacenamiento:** Azure Data Lake Storage Gen2 (Contenedor `bronze` para los PDFs).
* **AI & Engine:** Azure Databricks Workspace + Azure OpenAI Service (GPT-4o-mini).

---

### 📄 2. Script de Terraform (`main.tf`)

Crea un directorio `infrastructure/` en la raíz de tu proyecto con el siguiente código:

```hcl
terraform {
  required_version = ">= 1.5.0"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.90.0"
    }
  }
}

provider "azurerm" {
  features {}
}

# 1. Grupo de Recursos
resource "azurerm_resource_group" "rg" {
  name     = "rg-saas-invoices-dev"
  location = "eastus"
}

# 2. Storage Account (ADLS Gen2 para facturas crudas)
resource "azurerm_storage_account" "adls" {
  name                     = "stsaasinvoicesdev"
  resource_group_name      = azurerm_resource_group.rg.name
  location                 = azurerm_resource_group.rg.location
  account_tier             = "Standard"
  account_replication_type = "LRS"
  account_kind             = "StorageV2"
  is_hns_enabled           = true # Habilita Data Lake Storage Gen2
}

resource "azurerm_storage_container" "bronze" {
  name                  = "bronze"
  storage_account_name  = azurerm_storage_account.adls.name
  container_access_type = "private"
}

# 3. Azure OpenAI (para Inferencia Vision LLM con GPT-4o-mini)
resource "azurerm_cognitive_account" "openai" {
  name                = "oai-saas-invoices-dev"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  kind                = "OpenAI"
  sku_name            = "S0"
}

resource "azurerm_cognitive_deployment" "gpt4o_mini" {
  name                 = "gpt-4o-mini"
  cognitive_account_id = azurerm_cognitive_account.openai.id
  model {
    format  = "OpenAI"
    name    = "gpt-4o-mini"
    version = "2024-07-18"
  }
  sku {
    name     = "Standard"
    capacity = 10
  }
}

# 4. Azure Databricks Workspace
resource "azurerm_databricks_workspace" "dbx" {
  name                = "dbx-saas-invoices-dev"
  resource_group_name = azurerm_resource_group.rg.name
  location            = azurerm_resource_group.rg.location
  sku                 = "premium" # Requerido para Unity Catalog
}

# 5. Azure Container Apps Environment (Capa Operativa FastAPI)
resource "azurerm_log_analytics_workspace" "logs" {
  name                = "log-saas-invoices-dev"
  location            = azurerm_resource_group.rg.location
  resource_group_name = azurerm_resource_group.rg.name
  sku                 = "PerGB2018"
}

resource "azurerm_container_app_environment" "env" {
  name                       = "env-saas-invoices-dev"
  location                   = azurerm_resource_group.rg.location
  resource_group_name        = azurerm_resource_group.rg.name
  log_analytics_workspace_id = azurerm_log_analytics_workspace.logs.id
}

# 6. Despliegue de FastAPI (Scale-to-Zero)
resource "azurerm_container_app" "fastapi" {
  name                         = "app-fastapi-backend"
  container_app_environment_id = azurerm_container_app_environment.env.id
  resource_group_name          = azurerm_resource_group.rg.name
  revision_mode                = "Single"

  template {
    container {
      name   = "fastapi"
      image  = "mcr.microsoft.com/azuredocs/aci-helloworld:latest" # Cambiar por tu imagen de Docker Hub / ACR
      cpu    = 0.5
      memory = "1.0Gi"

      env {
        name  = "DATABASE_URL"
        value = "postgresql://user:pass@ep-cool-db.neon.tech/neondb" # Tu URL de Neon/Supabase
      }
    }
  }

  ingress {
    allow_insecure_connections = false
    external_enabled           = true
    target_port                = 8000
    traffic_weight {
      percentage      = 100
      latest_revision = true
    }
  }
}

```

---

### 🚀 3. Paso a Paso para la Creación

**Paso 1: Configurar la Base de Datos Transaccional (PostgreSQL Serverless)**

1. Crea una cuenta gratuita en **Neon.tech** o **Supabase**.
2. Crea un proyecto llamado `saas-invoices-db`.
3. Copia la cadena de conexión (`DATABASE_URL`) con la contraseña cifrada.

**Paso 2: Autenticación en Azure y Despliegue con Terraform**

1. Instala Azure CLI (`az`) y Terraform en tu terminal local.
2. Inicia sesión en tu suscripción de Azure:
```bash
az login

```


3. Inicializa y aplica la infraestructura:
```bash
cd infrastructure/
terraform init
terraform apply

```



**Paso 3: Configuración Inicial de Databricks & PySpark Local**

1. Entra al portal de Azure Databricks creado y genera un **Personal Access Token (PAT)**.
2. Configura en tu entorno local el CLI de Databricks para desplegar tus lib/scripts:
```bash
databricks configure --token

```


3. Para desarrollar localmente a costo $0, instala las dependencias de PySpark en tu entorno de Python:
```bash
pip install pyspark delta-spark pymupdf pydantic openai

```



**Paso 4: Despliegue del Backend (FastAPI)**

1. Empaqueta la aplicación FastAPI en una imagen Docker:
```bash
docker build -t tu_usuario_docker/saas-backend:v1 .
docker push tu_usuario_docker/saas-backend:v1

```


2. Actualiza el nombre de la imagen en Terraform y ejecuta `terraform apply` para actualizar el Azure Container App.

---
Para estructurar los ambientes de **Desarrollo (DEV)**, **Pruebas/Staging (QA)** y **Producción (PROD)** de forma limpia, escalable y sin disparar costos innecesarios, aplicaremos la estrategia de **aislamiento de recursos a nivel de Azure Resource Groups y esquemas en PostgreSQL/Databricks**.

Esta estructura te permite probar con tranquilidad en local/DEV sin riesgo de afectar datos de clientes o llamadas reales a la API de Siigo en PROD.

---

### 🏗️ 1. Estrategia de Aislamiento por Ambiente

| Componente | Ambiente DEV (Local / Sandbox) | Ambiente QA / Staging (Pruebas) | Ambiente PROD (Producción) |
| --- | --- | --- | --- |
| **Azure Resource Group** | `rg-saas-invoices-dev` | `rg-saas-invoices-qa` | `rg-saas-invoices-prod` |
| **PostgreSQL DB** | Neon/Supabase Tier Gratis (`db_dev`) | Neon/Supabase Branch (`db_qa`) | Azure Postgres / Neon Tier de Pago (`db_prod`) |
| **Data Lake Storage** | Contenedor `bronze-dev` | Contenedor `bronze-qa` | Contenedor `bronze-prod` |
| **Unity Catalog (Databricks)** | Catalogo `saas_dev` | Catalogo `saas_qa` | Catalogo `saas_prod` |
| **FastAPI Backend** | Local (`localhost:8000`) | Azure Container Apps (`app-qa`) | Azure Container Apps (`app-prod`) |
| **API Siigo Target** | **Mock Server** / Sandbox Siigo | Sandbox Siigo API | Producción Siigo API |

---

### 🛠️ 2. Implementación con Terraform (Workspace / Directorios)

La forma más mantenible de manejar múltiples ambientes en Terraform es mediante **directorios por ambiente** compartiendo un módulo reutilizable.

**Estructura del Proyecto de Infraestructura:**

```text
infrastructure/
├── modules/
│   └── saas_stack/         # Código base de Terraform (Storage, Databricks, Container App)
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── environments/
    ├── dev/
    │   ├── main.tf         # Llama al módulo con var.environment = "dev"
    │   └── terraform.tfvars
    ├── qa/
    │   ├── main.tf         # Llama al módulo con var.environment = "qa"
    │   └── terraform.tfvars
    └── prod/
        ├── main.tf         # Llama al módulo con var.environment = "prod"
        └── terraform.tfvars

```

**Ejemplo de llamada en `environments/dev/main.tf`:**

```hcl
module "saas_dev" {
  source      = "../../modules/saas_stack"
  environment = "dev"
  location    = "eastus"
  
  # Limites bajos para DEV (Scale-to-Zero)
  min_replicas = 0
  max_replicas = 1
}

```

---

### 📂 3. Aislamiento en Azure Databricks (Unity Catalog)

En Azure Databricks, **un solo Workspace** (en fase MVP) puede gobernar los 3 ambientes usando la jerarquía de **Catalogs** de Unity Catalog:

```sql
-- Ambiente de Desarrollo
CREATE CATALOG IF NOT EXISTS saas_dev;
CREATE SCHEMA IF NOT EXISTS saas_dev.silver_invoices;

-- Ambiente de QA
CREATE CATALOG IF NOT EXISTS saas_qa;
CREATE SCHEMA IF NOT EXISTS saas_qa.silver_invoices;

-- Ambiente de Producción
CREATE CATALOG IF NOT EXISTS saas_prod;
CREATE SCHEMA IF NOT EXISTS saas_prod.silver_invoices;

```

> **Regla de Desarrollo:** En los scripts PySpark, la variable `ENVIRONMENT` definirá a qué catálogo escribir:
> `df.write.format("delta").saveAsTable(f"saas_{ENV}.silver_invoices.stg_parsed_invoices")`

---

### 🔐 4. Manejo de Variables de Entorno en FastAPI (`.env`)

En el repositorio del backend, gestiona la configuración dinámicamente usando `pydantic-settings`:

```python
# src/config.py
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    ENV: str = "dev"  # dev, qa, prod
    DATABASE_URL: str
    AZURE_OPENAI_KEY: str
    SIIGO_API_URL: str = "https://api.siigo.com/v1" # En DEV se cambia por el MockServer
    
    class Config:
        env_file = ".env"

settings = Settings()

```

---

### ⚡ Resumen para Ejecutar Hoy

1. **DEV:** Trabajas localmente en tu equipo con PySpark local, una base de datos gratis en Neon/Supabase (`saas_dev`) y ejecutando FastAPI en `localhost`.
2. **QA / STAGING:** Te sirve para probar cargas reales de facturas PDF en Azure y verificar que el Excel o la API de Siigo responda adecuadamente sin alterar datos de producción.
3. **PROD:** Se despliega únicamente cuando vas a conectar a los primeros clientes reales, activando el escalado y alertas en Azure Log Analytics.
