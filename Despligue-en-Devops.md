**guía paso a paso definitiva** para configurar y desplegar toda la arquitectura (Terraform, PostgreSQL Migrations, FastAPI y Azure Databricks Bundles) utilizando **Azure DevOps**.

---

### 📂 1. Estructura Sugerida del Repositorio

Para que los pipelines reconozcan las rutas automáticamente, organiza tu proyecto de la siguiente forma:

```text
mi-saas-facturacion/
├── .azure-pipelines/
│   └── azure-pipelines.yml       # Definición del CI/CD
├── infrastructure/               # Código de Terraform (IaC)
│   ├── main.tf
│   ├── variables.tf
│   └── environments/
│       ├── dev.tfvars
│       └── prod.tfvars
├── migrations/                   # Scripts DDL para PostgreSQL
│   ├── 0001_create_tenants.sql
│   └── 0002_create_invoices.sql
├── src/
│   ├── api/                      # Código FastAPI
│   │   ├── Dockerfile
│   │   └── main.py
│   └── databricks/               # Scripts PySpark
│       └── bronze_to_silver_invoices.py
├── tests/                        # Pruebas unitarias
│   └── test_api.py
├── databricks.yml                # Configuración de Databricks Asset Bundles
├── requirements.txt
└── yoyo.ini                      # Configuración de migraciones

```

---

### 🔑 2. Configurar Permisos y Secretos en Azure DevOps

#### Paso 2.1: Crear Service Connections

1. Ve a tu proyecto en Azure DevOps $\rightarrow$ **Project Settings > Service connections > New service connection**.
2. Selecciona **Azure Resource Manager** $\rightarrow$ **Service Principal (automatic)**.
3. Elige tu suscripción de Azure y el Resource Group de desarrollo.
4. Nombra la conexión: **`sc-azure-saas-dev`**.
5. Repite el proceso para el entorno de producción (**`sc-azure-saas-prod`**).

#### Paso 2.2: Crear los Grupos de Variables (Variable Groups)

1. Ve a **Pipelines > Library > + Variable Group**.
2. Crea el grupo `saas-variables-dev` y agrega las siguientes variables:
* `DATABASE_URL`: Cadenas de conexión a PostgreSQL (ej. `postgresql://user:pass@ep-cool.neon.tech/neondb_dev`).
* `DATABRICKS_HOST`: URL de tu workspace de Databricks (ej. `[https://adb-xxxx.azuredatabricks.net](https://adb-xxxx.azuredatabricks.net)`).
* `DATABRICKS_TOKEN`: Personal Access Token o Token de Service Principal de Databricks (marca el icono de candado 🔒).
* `ENV_NAME`: `dev`


3. Guarda y crea un segundo grupo llamado `saas-variables-prod` con las credenciales correspondientes a producción.

---

### ⚙️ 3. Archivo de Configuración de Databricks (`databricks.yml`)

Crea el archivo `databricks.yml` en la raíz de tu proyecto para gestionar workflows y código mediante **Databricks Asset Bundles (DABs)**:

```yaml
bundle:
  name: saas_invoice_engine

targets:
  dev:
    mode: development
    workspace:
      host: https://adb-xxxx.azuredatabricks.net

  prod:
    mode: production
    workspace:
      host: https://adb-yyyy.azuredatabricks.net

resources:
  jobs:
    process_invoices_job:
      name: "Invoice_Processing_Pipeline_${bundle.target}"
      tasks:
        - task_key: bronze_to_silver
          spark_python_task:
            python_file: "src/databricks/bronze_to_silver_invoices.py"
          new_cluster:
            spark_version: "14.3.x-scala2.12"
            node_type_id: "Standard_DS3_v2"
            num_workers: 1

```

---

### 🚀 4. Creación del Pipeline Multietapa (`azure-pipelines.yml`)

Crea el archivo de pipeline dentro de la carpeta `.azure-pipelines/azure-pipelines.yml`:

```yaml
trigger:
  branches:
    include:
      - develop
      - main

pr:
  branches:
    include:
      - develop
      - main

stages:
# -------------------------------------------------------------------
# STAGE 1: CI - PRUEBAS Y CALIDAD DE CÓDIGO
# -------------------------------------------------------------------
- stage: CI_Build_And_Test
  displayName: "1. CI - Pruebas Unitarias"
  jobs:
  - job: RunTests
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: UsePythonVersion@0
      inputs:
        versionSpec: '3.11'
      displayName: 'Configurar Python 3.11'

    - script: |
        python -m pip install --upgrade pip
        pip install -r requirements.txt
        pip install pytest pytest-cov
      displayName: 'Instalar Dependencias'

    - script: |
        pytest tests/ --cov=src --cov-report=xml
      displayName: 'Ejecutar PyTest'

    - task: PublishCodeCoverageResults@1
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: '$(System.DefaultWorkingDirectory)/coverage.xml'
      displayName: 'Publicar Cobertura'

# -------------------------------------------------------------------
# STAGE 2: CD - DESPLIEGUE A ENTORNO DEV
# -------------------------------------------------------------------
- stage: Deploy_DEV
  displayName: "2. CD - Despliegue en DEV"
  dependsOn: CI_Build_And_Test
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
  variables:
  - group: saas-variables-dev
  jobs:
  - job: DeployAllComponentsDEV
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    # 2.1 Terraform (Infraestructura)
    - task: HashiCorpTerraform@1
      displayName: 'Terraform Init & Apply'
      inputs:
        command: 'init'
        workingDirectory: '$(System.DefaultWorkingDirectory)/infrastructure'
        backendServiceArm: 'sc-azure-saas-dev'

    - task: HashiCorpTerraform@1
      displayName: 'Terraform Apply'
      inputs:
        command: 'apply'
        workingDirectory: '$(System.DefaultWorkingDirectory)/infrastructure'
        backendServiceArm: 'sc-azure-saas-dev'
        args: '-var-file=environments/dev.tfvars -auto-approve'

    # 2.2 Migraciones de Base de Datos (PostgreSQL)
    - script: |
        pip install yoyo-migrations psycopg2-binary
        yoyo apply --batch --database "$(DATABASE_URL)" ./migrations/
      displayName: 'Ejecutar Migraciones en PostgreSQL'

    # 2.3 Backend API (Azure Container Apps)
    - task: AzureCLI@2
      displayName: 'Desplegar FastAPI en Azure Container Apps'
      inputs:
        azureSubscription: 'sc-azure-saas-dev'
        scriptType: 'bash'
        scriptLocation: 'inlineScript'
        inlineScript: |
          az containerapp update \
            --name app-fastapi-dev \
            --resource-group rg-saas-invoices-dev \
            --set-env-vars DATABASE_URL="$(DATABASE_URL)" ENV="dev"

    # 2.4 Databricks Asset Bundles
    - script: |
        curl -fsSL https://raw.githubusercontent.com/databricks/setup-cli/main/install.sh | sh
        databricks bundle deploy --target dev
      env:
        DATABRICKS_HOST: $(DATABRICKS_HOST)
        DATABRICKS_TOKEN: $(DATABRICKS_TOKEN)
      displayName: 'Desplegar Jobs & Scripts en Databricks'

# -------------------------------------------------------------------
# STAGE 3: CD - DESPLIEGUE A ENTORNO PROD
# -------------------------------------------------------------------
- stage: Deploy_PROD
  displayName: "3. CD - Despliegue en PROD"
  dependsOn: CI_Build_And_Test
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  variables:
  - group: saas-variables-prod
  jobs:
  - deployment: DeployAllComponentsPROD
    environment: 'production' # Habilita puertas de aprobación manual
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          # Repite los pasos 2.1 a 2.4 apuntando a 'sc-azure-saas-prod' y '--target prod'
          - script: echo "Desplegando en Producción..."

```

---

### 🛡️ 5. Proteger Ramas con Branch Policies

Para garantizar la estabilidad del código en tu repositorio de Azure Repos:

1. Ve a **Repos > Branches**.
2. Haz clic en los tres puntos al lado de la rama `main` (y luego en `develop`) $\rightarrow$ **Branch policies**.
3. Activa **Require a minimum number of reviewers** (por ejemplo, 1 aprobación).
4. En **Build Validation**, haz clic en **+ Add build policy**:
* Selecciona la ruta de tu pipeline (`.azure-pipelines/azure-pipelines.yml`).
* Establece el desencadenador en **Automatic**.
* Guarda los cambios.