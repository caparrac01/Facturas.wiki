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