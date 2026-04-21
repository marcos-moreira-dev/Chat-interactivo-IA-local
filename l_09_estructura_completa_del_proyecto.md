# L09 — Estructura Completa del Proyecto

## 1. Objetivo
Definir la estructura física del proyecto, incluyendo:
- carpetas raíz
- módulos principales
- organización del frontend JavaFX
- organización del backend Python
- ubicación de modelos, logs, exports y assets
- separación entre desarrollo y distribución

Este documento sirve como guía de scaffolding real para que la implementación empiece con orden.

---

## 2. Principios de organización

La estructura debe cumplir estas reglas:

1. Separar claramente frontend y backend.
2. Separar código fuente, configuración, modelos y artefactos generados.
3. Permitir empaquetado autocontenido.
4. Facilitar lectura y navegación del proyecto.
5. Evitar mezclar archivos temporales con código.

---

## 3. Estructura raíz sugerida

```text
chat-voz-local/
├── README.md
├── .gitignore
├── docs/
├── app-desktop-javafx/
├── app-local-ai-service/
├── models/
├── assets/
├── config/
├── logs/
├── exports/
├── scripts/
└── packaging/
```

---

## 4. Descripción de carpetas raíz

### `docs/`
Documentación funcional y técnica del proyecto.

Ejemplos:
- L01_vision_producto.md
- L02_flujo_conversacional.md
- L03_arquitectura_general.md
- L04_ui_ux.md
- L05_diseno_tecnico.md
- L06_pipeline_ia.md
- L07_no_funcionales.md
- L08_contratos_http.md

---

### `app-desktop-javafx/`
Proyecto Maven de la aplicación de escritorio.

---

### `app-local-ai-service/`
Servicio local Python para inferencia, audio y orquestación.

---

### `models/`
Modelos locales del sistema.

Subcarpetas sugeridas:
```text
models/
├── llm/
├── stt/
└── tts/
```

Ejemplos:
- `models/llm/qwen/...`
- `models/tts/vibevoice/...`

---

### `assets/`
Recursos visuales de la aplicación.

Ejemplos:
- íconos
- foto del desarrollador
- logos
- imágenes de AboutDialog

---

### `config/`
Configuración externa del sistema.

Ejemplos:
- `app-config.json`
- `backend-settings.json`
- `device-policy.json`

---

### `logs/`
Archivos de log generados en ejecución.

Ejemplos:
- `app.log`
- `backend.log`

---

### `exports/`
Archivos generados por la aplicación.

Ejemplos:
- reportes `.txt`
- reportes `.pdf`
- reportes `.docx`

---

### `scripts/`
Scripts auxiliares para desarrollo o empaquetado.

Ejemplos:
- iniciar backend
- descargar modelos
- preparar entorno
- empaquetar build

---

### `packaging/`
Archivos relacionados al instalador o distribución final.

Ejemplos:
- recursos del instalador
- plantillas de empaquetado
- definición de build final

---

## 5. Estructura del frontend JavaFX

```text
app-desktop-javafx/
├── pom.xml
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/marcos/chatvoz/
│   │   │       ├── presentation/
│   │   │       │   ├── view/
│   │   │       │   ├── controller/
│   │   │       │   └── component/
│   │   │       ├── application/
│   │   │       │   ├── coordinator/
│   │   │       │   ├── service/
│   │   │       │   └── state/
│   │   │       ├── domain/
│   │   │       │   ├── model/
│   │   │       │   └── enum/
│   │   │       ├── infrastructure/
│   │   │       │   ├── client/
│   │   │       │   ├── dto/
│   │   │       │   └── mapper/
│   │   │       ├── config/
│   │   │       └── MainApp.java
│   │   └── resources/
│   │       ├── fxml/
│   │       ├── css/
│   │       ├── images/
│   │       └── application.properties
│   └── test/
│       └── java/
└── target/
```

---

## 6. Estructura del backend Python

```text
app-local-ai-service/
├── requirements-core.txt
├── requirements-ai.txt
├── pyproject.toml
├── main.py
├── api/
│   ├── health_controller.py
│   ├── conversation_controller.py
│   ├── report_controller.py
│   └── system_controller.py
├── application/
│   ├── orchestrator/
│   ├── service/
│   └── state/
├── domain/
│   ├── model/
│   └── value_objects/
├── infrastructure/
│   ├── audio/
│   ├── hardware/
│   ├── model/
│   ├── persistence/
│   └── logging/
├── engines/
│   ├── stt/
│   ├── llm/
│   └── tts/
├── config/
│   ├── settings.py
│   └── device_config.py
├── tests/
└── .venv/
```

---

## 7. Ubicación conceptual de recursos importantes

## 7.1 Modelos
No deben mezclarse dentro del código fuente.

Ubicación recomendada:
```text
models/
├── llm/
├── stt/
└── tts/
```

---

## 7.2 Logs
Fuera del código fuente.

Ubicación recomendada:
```text
logs/
├── app.log
└── backend.log
```

---

## 7.3 Exportaciones
Fuera del código fuente.

Ubicación recomendada:
```text
exports/
├── reporte_001.pdf
├── reporte_002.docx
└── resumen_001.txt
```

---

## 8. Estructura para empaquetado final

En distribución, el producto puede verse conceptualmente así:

```text
ChatVozLocal/
├── ChatVozLocal.exe
├── app/
│   ├── java-runtime/
│   ├── backend/
│   ├── models/
│   ├── config/
│   ├── assets/
│   └── logs/
└── exports/
```

Esto mantiene la filosofía de:
- una sola aplicación visible
- múltiples componentes internos autocontenidos

---

## 9. Desarrollo vs distribución

## 9.1 Entorno de desarrollo
Separación explícita por proyectos:
- `app-desktop-javafx/`
- `app-local-ai-service/`

Esto facilita:
- debugging
- pruebas aisladas
- mantenimiento

---

## 9.2 Distribución final
Todo se empaqueta en un producto único para el usuario final.

---

## 10. Scripts sugeridos

### `scripts/`
Ejemplos:

```text
scripts/
├── run-backend-dev.bat
├── run-frontend-dev.bat
├── run-full-dev.bat
├── download-models.bat
└── package-app.bat
```

Esto ayuda a:
- desarrollo rápido
- automatización
- reproducibilidad

---

## 11. README mínimo esperado

El `README.md` raíz debería explicar:
- qué es el proyecto
- requisitos
- estructura general
- cómo levantar frontend
- cómo levantar backend
- dónde van los modelos
- cómo empacar la app

---

## 12. Reglas de organización

1. No guardar modelos dentro de `src/`.
2. No guardar logs dentro del código fuente.
3. No guardar archivos exportados dentro de módulos de código.
4. No mezclar configuración con clases Java/Python cuando pueda externalizarse.
5. La estructura debe reflejar las capas arquitectónicas definidas en L03 y L05.
6. Todo archivo temporal debe estar fuera del código principal.

---

## 13. Resumen final

La estructura física del proyecto debe reflejar la arquitectura lógica previamente definida.

Este documento organiza el proyecto de forma que:
- el desarrollo sea ordenado
- la implementación con IA no destruya la coherencia
- el empaquetado final sea viable
- el sistema sea entendible como producto profesional

Con esta base, el siguiente paso natural es definir:
- prompt base del agente
- plan de implementación por fases
- dependencias y runtimes concretos

