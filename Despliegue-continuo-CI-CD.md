Para controlar el despliegue continuo (CI/CD) de forma automatizada, desacoplada y segura entre los entornos de **DEV**, **QA** y **PROD**, la mejor alternativa es implementar **GitHub Actions** (o Azure DevOps Pipelines).

Esta estrategia permite validar el código con pruebas automatizadas (`pytest`), construir contenedores Docker y desplegar la infraestructura de Terraform según la rama en la que trabajes.

---

### 🔀 1. Estrategia de Ramificación (GitFlow Simplificado)

* **Rama `develop`:** Todo commit o Merge Request despliega automáticamente al entorno de **DEV**.
* **Rama `staging` / `qa`:** Los PRs aprobados a esta rama despliegan automáticamente al entorno de **QA** para pruebas de integración.
* **Rama `main`:** Los lanzamientos a `main` requieren aprobación manual y despliegan al entorno de **PROD**.

---

### 🛠️ 2. Flujo Integrado de CI/CD

```text
[ Developer Push ] 
       │
       ▼
 ┌────────────────────────────────────────────────────────┐
 │ GitHub Actions (CI - Integración Continua)            │
 │  • Linting & Formato (flake8 / black)                 │
 │  • Pruebas Unitarias PySpark & FastAPI (pytest)        │
 │  • Validación Pydantic Schemas                         │
 └───────────────────────────┬────────────────────────────┘
                             │ (Si las pruebas pasan)
                             ▼
 ┌────────────────────────────────────────────────────────┐
 │ GitHub Actions (CD - Despliegue Continuo)             │
 │  • Build & Push de Imagen Docker a Azure ACR           │
 │  • Despliegue en Azure Container Apps (FastAPI)       │
 │  • Sincronización de Scripts PySpark en Databricks DBFS│
 └────────────────────────────────────────────────────────┘

```

---

### ⚙️ 3. Configuración del Pipeline (`.github/workflows/deploy.yml`)

Crea este archivo en la raíz de tu repositorio para automatizar el despliegue del backend FastAPI y los scripts de Databricks:

```yaml
name: SaaS CI/CD Pipeline

on:
  push:
    branches: [ develop, staging, main ]
  pull_request:
    branches: [ develop, main ]

jobs:
  # ----------------------------------------------------------------
  # ETAPA 1: Pruebas y Calidad de Código (CI)
  # ----------------------------------------------------------------
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install pytest pytest-cov pydantic pymupdf pyspark

      - name: Run PyTest
        run: |
          pytest tests/ --cov=src --cov-report=term-missing

  # ----------------------------------------------------------------
  # ETAPA 2: Despliegue Automático (CD)
  # ----------------------------------------------------------------
  deploy:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/develop' || github.ref == 'refs/heads/main'
    
    steps:
      - uses: actions/checkout@v4

      # Definir ambiente dinámicamente según la rama
      - name: Set Environment Variables
        run: |
          if [ "${{ github.ref }}" == "refs/heads/main" ]; then
            echo "ENV_NAME=prod" >> $GITHUB_ENV
          else
            echo "ENV_NAME=dev" >> $GITHUB_ENV
          fi

      # Autenticación segura en Azure
      - name: Azure Login
        uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      # Actualizar Imagen Docker en Azure Container Apps
      - name: Build and Deploy FastAPI to Azure Container Apps
        uses: azure/container-apps-deploy-action@v1
        with:
          appSource: ${{ github.workspace }}
          containerAppName: app-fastapi-${{ env.ENV_NAME }}
          resourceGroup: rg-saas-invoices-${{ env.ENV_NAME }}

      # Sincronizar Scripts de Python / PySpark hacia Databricks Workspace
      - name: Deploy Databricks Scripts
        uses: databricks/run-notebook@v0
        with:
          local-notebook-path: 'src/databricks/'
          workspace-notebook-path: '/Shared/saas_pipelines_${{ env.ENV_NAME }}/'
          databricks-host: ${{ secrets.DATABRICKS_HOST }}
          databricks-token: ${{ secrets.DATABRICKS_TOKEN }}

```

---

### 🔐 4. Control de Secretos y Ambientes en GitHub

Para mantener la seguridad entre entornos, configura los **GitHub Secrets & Variables** (`Settings > Secrets and variables > Actions`):

**Secretos Compartidos / Por Ambiente:**

* `AZURE_CREDENTIALS`: Service Principal de Azure con permisos para desplegar en el Resource Group.
* `DATABRICKS_HOST`: URL de tu Workspace de Azure Databricks.
* `DATABRICKS_TOKEN`: Personal Access Token para la API de Databricks.
* `DATABASE_URL_DEV` / `DATABASE_URL_PROD`: Cadenas de conexión a Neon/Supabase.

---

### 🛡️ 5. Reglas de Protección de Ramas (Branch Protection Rules)

Para garantizar estabilidad antes de llevar código a producción:

1. Ve a `Settings > Branches` en GitHub.
2. Añade una regla para la rama `main`:
* **Require a pull request before merging:** Exige al menos 1 revisión/aprobación.
* **Require status checks to pass before merging:** Fuerza a que el Job de `test` en GitHub Actions pase exitosamente antes de hacer el Merge.

---
Para implementar este pipeline de **CI/CD continuo e automatizado** utilizando **GitHub Actions**, **Azure**, **Databricks** y **FastAPI**, es necesario configurar los permisos en la nube, estructurar el repositorio de código y definir los workflows de automatización.

---

### 1. Preparación de Seguridad en Azure (Service Principal)

Para que GitHub pueda desplegar recursos en Azure sin usar contraseñas personales, debes crear un **Service Principal** (Identidad de Aplicación) con permisos sobre tus Resource Groups (`rg-saas-invoices-dev`, `rg-saas-invoices-qa`, `rg-saas-invoices-prod`).

Ejecuta este comando en la consola de Azure CLI local:

```bash
az ad sp create-for-rbac --name "github-actions-saas-invoices" \
  --role contributor \
  --scopes /subscriptions/<TU_AZURE_SUBSCRIPTION_ID> \
  --sdk-auth

```

El resultado será un objeto JSON. Cópielo completo, ya que lo guardarás en GitHub.

---

### 2. Configuración de Secretos en GitHub

1. En tu repositorio de GitHub, ve a **Settings > Secrets and variables > Actions**.
2. Agrega los siguientes **Repository Secrets**:

* **`AZURE_CREDENTIALS`**: Pasta el JSON completo generado en el paso anterior.
* **`DATABRICKS_HOST`**: URL de tu workspace de Databricks (ej. `[https://adb-123456789.azuredatabricks.net](https://adb-123456789.azuredatabricks.net)`).
* **`DATABRICKS_TOKEN`**: Personal Access Token (PAT) generado desde *Databricks > User Settings > Access Tokens*.
* **`DATABASE_URL_DEV`** / **`DATABASE_URL_PROD`**: Cadenas de conexión a PostgreSQL (Neon/Supabase) según el entorno.

---

### 3. Estructura del Repositorio de Código

Organiza las carpetas de tu proyecto para separar el backend, los pipelines de Databricks, la infraestructura y las pruebas unitarias:

```text
.
├── .github/
│   └── workflows/
│       ├── ci-tests.yml        # Workflow 1: Pruebas automatizadas (PRs)
│       └── cd-deploy.yml       # Workflow 2: Despliegue automático (Pushes)
├── src/
│   ├── api/                    # Código de FastAPI (Capa Operativa)
│   ├── databricks/             # Scripts PySpark y Vision Engine
│   └── schemas/                # Modelos Pydantic (Validación de facturas)
├── tests/
│   ├── test_api.py             # Pruebas para FastAPI
│   └── test_vision_engine.py   # Pruebas unitarias para Pydantic y PySpark
├── infrastructure/             # Código de Terraform
├── Dockerfile                  # Empaquetado del backend FastAPI
└── requirements.txt

```

---

### 4. Creación de los Workflows de GitHub Actions

#### Workflow 1: Integración Continua (CI) — Pruebas Automáticas

Crea el archivo `.github/workflows/ci-tests.yml`. Se ejecuta automáticamente en cada Pull Request para garantizar que ningún código roto llegue a `develop` o `main`.

```yaml
name: CI - Test & Quality Check

on:
  pull_request:
    branches: [ develop, staging, main ]

jobs:
  code-quality:
    name: Run PyTest & Validation
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Python 3.11
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
          cache: 'pip'

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest pytest-cov

      - name: Run Unit Tests
        run: |
          pytest tests/ --cov=src --cov-report=term-missing

```

---

#### Workflow 2: Despliegue Continuo (CD) — Entornos DEV y PROD

Crea el archivo `.github/workflows/cd-deploy.yml`. Este pipeline detecta a qué rama se hizo `push` y despliega dinámicamente los recursos al ambiente correspondiente.

```yaml
name: CD - Continuous Deployment

on:
  push:
    branches: [ develop, main ]

jobs:
  deploy:
    name: Deploy to Azure & Databricks
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      # 1. Configurar variables según la rama
      - name: Set Environment Context
        run: |
          if [ "${{ github.ref }}" == "refs/heads/main" ]; then
            echo "ENV_NAME=prod" >> $GITHUB_ENV
            echo "DB_URL=${{ secrets.DATABASE_URL_PROD }}" >> $GITHUB_ENV
          else
            echo "ENV_NAME=dev" >> $GITHUB_ENV
            echo "DB_URL=${{ secrets.DATABASE_URL_DEV }}" >> $GITHUB_ENV
          fi

      # 2. Login en Azure
      - name: Azure Login
        uses: azure/login@v2
        with:
          creds: ${{ secrets.AZURE_CREDENTIALS }}

      # 3. Despliegue del Backend FastAPI en Azure Container Apps
      - name: Build and Deploy FastAPI Container
        uses: azure/container-apps-deploy-action@v1
        with:
          appSource: ${{ github.workspace }}
          containerAppName: app-fastapi-${{ env.ENV_NAME }}
          resourceGroup: rg-saas-invoices-${{ env.ENV_NAME }}
          environmentVariables: |
            DATABASE_URL=${{ env.DB_URL }}
            ENV=${{ env.ENV_NAME }}

      # 4. Sincronizar Scripts de PySpark en Databricks Workspace
      - name: Sync PySpark Scripts to Databricks
        uses: databricks/upload-dbfs-temp@v0
        with:
          local-path: 'src/databricks/'
          workspace-path: '/Shared/saas_pipelines_${{ env.ENV_NAME }}/'
          databricks-host: ${{ secrets.DATABRICKS_HOST }}
          databricks-token: ${{ secrets.DATABRICKS_TOKEN }}

```

---

### 5. Configuración de Reglas de Protección en GitHub

Para cerrar la brecha de seguridad y evitar despliegues directos no revisados en producción:

1. Ve a **Settings > Branches** en tu repositorio de GitHub.
2. Haz clic en **Add branch protection rule** e ingresa `main`.
3. Activa las siguientes opciones:
* **Require a pull request before merging:** Exige que los cambios pasen por revisión.
* **Require status checks to pass before merging:** Selecciona el check `Run PyTest & Validation`. Si las pruebas unitarias fallan, GitHub bloqueará el botón de Merge.

---
Para lograr este mismo flujo de **CI/CD continuo e automatizado** en **Azure DevOps**, reemplazaremos los *GitHub Actions* por **Azure Pipelines** (`azure-pipelines.yml`).

Azure DevOps se integra de forma nativa con Azure y Databricks, lo que facilita la gestión de credenciales a través de **Service Connections** en lugar de manejar claves JSON manualmente.

---

### 🔀 1. Arquitectura del Pipeline en Azure DevOps

```text
               [ Push / Pull Request en Azure Repos ]
                                 │
                                 ▼
         ┌─────────────────────────────────────────────────┐
         │ Azure Pipeline (Integración Continua - CI)       │
         │  • Linting & Validaciones Pydantic              │
         │  • Pruebas Unitarias PySpark & FastAPI (PyTest) │
         │  • Publicación de Cobertura de Código           │
         └───────────────────────┬─────────────────────────┘
                                 │ (Si la etapa de CI es exitosa)
                                 ▼
         ┌─────────────────────────────────────────────────┐
         │ Azure Pipeline (Despliegue Continuo - CD)       │
         │  • Condición por Rama (develop -> DEV / main -> PROD)
         │  • Container Build -> Azure Container Registry  │
         │  • Update Container App (FastAPI)               │
         │  • Deploy PySpark Scripts a Databricks Workspace│
         └─────────────────────────────────────────────────┘

```

---

### 🔌 2. Configuración Previa de Permisos (Service Connections)

Antes de crear el pipeline, debes conectar Azure DevOps con tu suscripción de Azure y tu workspace de Databricks:

1. **Conexión a Azure (Azure Resource Manager):**
* Ve a **Project Settings > Service connections > New service connection**.
* Selecciona **Azure Resource Manager** $\rightarrow$ **Service Principal (automatic)**.
* Selecciona tu suscripción y el Resource Group (`rg-saas-invoices-dev` o `rg-saas-invoices-prod`).
* Nombra la conexión: **`sc-azure-saas-dev`** (y crea otra para PROD **`sc-azure-saas-prod`**).


2. **Conexión a Databricks:**
* Crea una Service Connection tipo **Databricks** o usa una variable de entorno con el **Personal Access Token (PAT)** de Databricks.



---

### 📦 3. Grupo de Variables (Variable Groups)

Para no exponer las cadenas de conexión a PostgreSQL ni tokens en el código:

1. Ve a **Pipelines > Library > + Variable Group**.
2. Crea un grupo llamado `saas-variables-dev`:
* `DATABASE_URL`: `postgresql://user:pass@ep-cool-db.neon.tech/neondb_dev`
* `DATABRICKS_HOST`: `[https://adb-xxxx.azuredatabricks.net](https://adb-xxxx.azuredatabricks.net)`
* `DATABRICKS_TOKEN`: `<PAT_TOKEN>` (marcar como secreto 🔒).


3. Repite para `saas-variables-prod`.

---

### 📄 4. Pipeline Completo (`azure-pipelines.yml`)

Crea este archivo en la raíz de tu repositorio en Azure Repos:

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
# ETAPA 1: CI - PRUEBAS AUTOMATIZADAS Y CALIDAD DE CÓDIGO
# -------------------------------------------------------------------
- stage: BuildAndTest
  displayName: "CI - Pruebas & Calidad"
  jobs:
  - job: RunPyTest
    displayName: "Ejecutar PyTest & Cobertura"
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
        pip install pytest pytest-cov pytest-azurepipelines
      displayName: 'Instalar Dependencias'

    - script: |
        pytest tests/ --cov=src --cov-report=xml --doctest-modules
      displayName: 'Ejecutar Pruebas Unitarias'

    - task: PublishCodeCoverageResults@1
      inputs:
        codeCoverageTool: 'Cobertura'
        summaryFileLocation: '$(System.DefaultWorkingDirectory)/coverage.xml'
      displayName: 'Publicar Reporte de Cobertura'

# -------------------------------------------------------------------
# ETAPA 2: CD - DESPLIEGUE A ENTORNO DEV (Rama develop)
# -------------------------------------------------------------------
- stage: DeployDEV
  displayName: "CD - Despliegue a DEV"
  dependsOn: BuildAndTest
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/develop'))
  variables:
  - group: saas-variables-dev
  jobs:
  - job: DeployAppAndDatabricksDEV
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: AzureCLI@2
      displayName: 'Desplegar FastAPI en Azure Container Apps (DEV)'
      inputs:
        azureSubscription: 'sc-azure-saas-dev'
        scriptType: 'bash'
        scriptLocation: 'inlineScript'
        inlineScript: |
          az containerapp update \
            --name app-fastapi-dev \
            --resource-group rg-saas-invoices-dev \
            --set-env-vars DATABASE_URL="$(DATABASE_URL)" ENV="dev"

    - script: |
        pip install databricks-cli
        echo "$(DATABRICKS_TOKEN)" | databricks configure --token --host $(DATABRICKS_HOST)
        databricks workspace import_dir ./src/databricks /Shared/saas_pipelines_dev --overwrite
      displayName: 'Sincronizar Scripts PySpark a Databricks (DEV)'

# -------------------------------------------------------------------
# ETAPA 3: CD - DESPLIEGUE A ENTORNO PROD (Rama main)
# -------------------------------------------------------------------
- stage: DeployPROD
  displayName: "CD - Despliegue a PROD"
  dependsOn: BuildAndTest
  condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
  variables:
  - group: saas-variables-prod
  jobs:
  - deployment: DeployAppPROD
    environment: 'production' # Permite aprobaciones manuales desde Azure DevOps UI
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureCLI@2
            displayName: 'Desplegar FastAPI en Azure Container Apps (PROD)'
            inputs:
              azureSubscription: 'sc-azure-saas-prod'
              scriptType: 'bash'
              scriptLocation: 'inlineScript'
              inlineScript: |
                az containerapp update \
                  --name app-fastapi-prod \
                  --resource-group rg-saas-invoices-prod \
                  --set-env-vars DATABASE_URL="$(DATABASE_URL)" ENV="prod"

          - script: |
              pip install databricks-cli
              echo "$(DATABRICKS_TOKEN)" | databricks configure --token --host $(DATABRICKS_HOST)
              databricks workspace import_dir ./src/databricks /Shared/saas_pipelines_prod --overwrite
            displayName: 'Sincronizar Scripts PySpark a Databricks (PROD)'

```

---

### 🛡️ 5. Control de Calidad y Políticas de Protección (Branch Policies)

Para obligar a que nadie pueda subir código directo a `main` o `develop` sin pasar las pruebas de PyTest:

1. Ve a **Repos > Branches**.
2. Selecciona la rama `main` $\rightarrow$ **Branch policies**.
3. Configura las siguientes reglas:
* **Require a minimum number of reviewers:** Actívalo y requiere mínimo **1 aprobación**.
* **Build Validation:** Añade una nueva validación:
* Selecciona el pipeline recién creado (`azure-pipelines.yml`).
* Trigger: **Automatic**.
* Requirement: **Required**.


Con esto, cada vez que alguien cree un Pull Request hacia `main`, Azure DevOps ejecutará automáticamente la etapa `BuildAndTest`. Si los test fallan, el PR quedará bloqueado automáticamente.

---

Para esta arquitectura en particular, **Azure DevOps se puede utilizar de forma 100% gratuita** si te mantienes dentro del nivel gratuito (*Free Tier*). Sin embargo, la respuesta se compone de **dos partes**: los costos del orquestador (**Azure DevOps**) y los costos de la infraestructura que vas a desplegar (**recursos de Azure y Databricks**).

---

### 1. Costo de Azure DevOps (Nivel Gratuito)

Microsoft ofrece un plan gratuito bastante generoso en Azure DevOps Services para proyectos individuales o equipos pequeños:

| Concepto | Nivel Gratuito (*Free Tier*) | Costo si te pasas del límite |
| --- | --- | --- |
| **Usuarios** | **5 usuarios "Basic" gratis** (Acceso completo a Repos, Pipelines, Boards). | **$6 USD / mes** por usuario adicional. |
| **Tiempo de Pipelines (CI/CD)** | **1,800 minutos al mes** en Microsoft-Hosted Agents (suficiente para ~60 a 90 ejecuciones/mes). | **$40 USD / mes** por trabajo en paralelo adicional sin límite de minutos. |
| **Ejecuciones simultáneas** | 1 trabajo en paralelo gratis. | Se paga si necesitas ejecutar 2 o más desplegados al mismo tiempo. |
| **Azure Artifacts** (Opcional) | 2 GB gratis (para paquetes Python, etc.). | **$2 USD / GB / mes** adicional. |

> ⚠️ **Nota sobre la primera configuración:** Para evitar abusos en minería de criptomonedas, Microsoft exige en organizaciones nuevas solicitar la habilitación gratuita de los minutos de ejecuciones (*Parallel Jobs*) completando un formulario de verificación simple desde la interfaz de Azure DevOps.

---

### 2. Costos de los Recursos Desplegados (Azure & Databricks)

Azure DevOps en sí **no te cobra por ejecutar las tareas**, pero sí pagas por los recursos informáticos que el pipeline crea, actualiza o consume en tu suscripción de Azure:

1. **Azure Container Apps (Backend FastAPI):**
* **Nivel gratuito mensual:** Las primeras 180,000 vCPU-segundos y 2 millones de peticiones son gratuitas al mes. Para entornos de desarrollo o pruebas ligeras, suele salir en **$0 USD**.


2. **Databricks Workspace (Pipelines PySpark):**
* El pipeline únicamente sube/sincroniza los scripts `.py` o notebooks al workspace de Databricks. Subir el código es **gratis** (no consume compute DBU).
* Solo pagas minutos de clúster (*DBUs*) si dentro del pipeline agregas un paso para **ejecutar un Job de PySpark** inmediatamente como prueba funcional.


3. **PostgreSQL (Base de datos Externa):**
* Si usas servicios como **Neon.tech** o **Supabase**, cuentan con niveles gratuitos (*Free Tier*).
* Si usas **Azure Database for PostgreSQL Flexible Server**, se factura de acuerdo al tamaño de la instancia seleccionada.



---

### 💡 Recomendación para mantener el costo en $0 USD

1. Mantén la cantidad de desarrolladores en la organización en **5 o menos usuarios**.
2. Si agotas los **1,800 minutos mensuales** de los agentes hospedados por Microsoft, puedes configurar un **Self-Hosted Agent** (un agente propio corriendo en una máquina local o VM pequeña), el cual es totalmente gratuito y te otorga minutos ilimitados.
3. Configura las instancias de Azure Container Apps en el entorno DEV para que escalen a **0 réplicas** (`minReplicas = 0`) cuando no reciban tráfico, evitando cobros cuando no estés probando la API.

---
