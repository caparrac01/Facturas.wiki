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