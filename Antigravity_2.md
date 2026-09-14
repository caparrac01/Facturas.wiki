ntegrar un **modo explicativo e interactivo** (Human-in-the-Loop) equilibra la velocidad de la IA con el control total sobre la arquitectura, permitiéndote aprender y realizar ajustes directos en la base de código.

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