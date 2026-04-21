# L12 — Dependencias y Runtimes Concretos

## 1. Objetivo
Definir las tecnologías, runtimes, librerías base y estrategia de dependencias del proyecto, con foco en:
- reproducibilidad
- compatibilidad
- empaquetado futuro
- separación entre dependencias core y dependencias de inferencia

Este documento no pretende congelar cada detalle de IA desde el día 1, pero sí cerrar una base técnica suficientemente concreta para empezar bien.

---

## 2. Principios de selección tecnológica

Las dependencias del proyecto deben seguir estas reglas:

1. Priorizar estabilidad antes que novedad.
2. Evitar depender del entorno global de la computadora del desarrollador.
3. Separar dependencias de aplicación de dependencias pesadas de inferencia.
4. Facilitar desarrollo local y empaquetado futuro.
5. Permitir fallback CPU/GPU cuando corresponda.

---

## 3. Runtime del frontend

## 3.1 Java
### Versión oficial
- **Java 21**
- distribución recomendada: **Eclipse Temurin 21**

### Razón
- versión LTS
- moderna pero estable
- coherente con la preferencia del proyecto
- buena base para empaquetado profesional

---

## 3.2 Build tool
### Herramienta oficial
- **Maven**

### Razón
- preferencia del proyecto
- estructura clara
- reproducibilidad
- integración cómoda con JavaFX

---

## 3.3 JavaFX
### Decisión
- usar JavaFX como toolkit oficial del frontend desktop

### Nota
La versión concreta de JavaFX debe fijarse de manera compatible con Java 21 en el `pom.xml`.

---

## 4. Runtime del backend

## 4.1 Python
### Versión oficial
- **Python 3.11**

### Razón
- muy buena compatibilidad práctica
- suficientemente moderno
- menor riesgo que versiones demasiado nuevas para IA
- buen equilibrio entre estabilidad y soporte de librerías

---

## 4.2 Entorno Python
### Regla
El backend debe ejecutarse dentro de un entorno aislado.

### Estrategia recomendada
- usar `.venv/` en desarrollo
- no depender del Python global del sistema
- declarar dependencias en archivos de requirements separados

---

## 5. Estrategia de dependencias Python

Se recomienda separar dependencias en dos grupos:

### 5.1 `requirements-core.txt`
Contiene lo necesario para:
- backend HTTP
- validación
- audio base
- reportes
- logs y métricas

### 5.2 `requirements-ai.txt`
Contiene lo necesario para:
- STT
- LLM
- TTS
- integración con motores pesados

### Razón
Esto permite:
- controlar mejor el crecimiento del entorno
- aislar problemas de inferencia
- facilitar pruebas por fases

---

## 6. Dependencias base del backend (`requirements-core.txt`)

## 6.1 API local
- **fastapi**
- **uvicorn**
- **pydantic**

### Uso
- exponer backend local
- definir contratos
- validar requests/responses

---

## 6.2 Audio base
- **numpy**
- **sounddevice**

### Uso
- buffers de audio
- captura/reproducción base
- manejo de arrays de audio

---

## 6.3 Reportes
- **reportlab**
- **python-docx**

### Uso
- exportar PDF
- exportar DOCX
- generar reportes simples

---

## 6.4 Observabilidad y utilidades
- **psutil**
- **requests**

### Uso
- métricas simples de sistema
- llamadas auxiliares internas si hicieran falta
- inspección de recursos

---

## 6.5 Dependencias sugeridas (base)

```text
fastapi
uvicorn
pydantic
numpy
sounddevice
reportlab
python-docx
psutil
requests
```

---

## 7. Dependencias de inferencia (`requirements-ai.txt`)

## 7.1 Principio
Las dependencias de inferencia no deben mezclarse a ciegas con el core del backend.

Aquí deben vivir:
- librerías del STT
- librerías del LLM
- librerías del TTS
- runtimes pesados

---

## 7.2 Dependencias ya inferidas por el proyecto
Según lo investigado en la integración objetivo del TTS, es razonable esperar al menos:
- **torch**
- **huggingface_hub**

Y, según el motor final, dependencias adicionales provenientes del repositorio del TTS seleccionado.

---

## 7.3 Observación importante sobre `torch`
No conviene fijar desde ahora una única combinación rígida de PyTorch sin validar primero:
- CPU vs GPU
- sistema operativo final
- compatibilidad con el motor TTS/STT/LLM

Por eso, el pin exacto de `torch` debe decidirse durante la fase de integración real, no inventarse antes.

---

## 8. Estrategia del LLM

## 8.1 Decisión de arquitectura
El proyecto quiere evitar depender de herramientas externas visibles para el usuario final.

Por tanto, el backend Python debe quedar preparado para:
- cargar el LLM localmente
- controlarlo desde el propio sistema
- no depender de una aplicación separada tipo LM Studio en la distribución final

---

## 8.2 Consecuencia técnica
El LLM debe tratarse como un engine interno del backend, aunque al inicio se puedan hacer pruebas más simples.

---

## 9. Estrategia del TTS

## 9.1 Objetivo
Usar un motor de TTS capaz de trabajar en modo progresivo/streaming para reducir latencia percibida.

## 9.2 Observación
La integración objetivo sugiere el uso de un repositorio especializado de TTS realtime, con modelo descargado en carpeta local y dependencias propias.

## 9.3 Regla arquitectónica
El TTS debe quedar encapsulado detrás de una interfaz (`TtsEngine`) para no contaminar el resto del backend con detalles del runtime.

---

## 10. Estrategia del STT

## 10.1 Decisión
El STT debe tratarse como engine independiente.

## 10.2 Razón
Permite:
- reemplazo futuro
- fallback
- evolución por separado
- pruebas aisladas

---

## 11. CPU y GPU

## 11.1 Regla principal
El proyecto debe funcionar en CPU si hace falta, aunque con menor rendimiento.

## 11.2 Regla secundaria
Si existe GPU y el motor la soporta, debe poder aprovecharse.

## 11.3 Restricción práctica
No debe asumirse que STT, LLM y TTS caben todos simultáneamente en la misma GPU.

## 11.4 Diseño esperado
Cada motor puede tener asignación propia:
- `stt_device`
- `llm_device`
- `tts_device`

---

## 12. Separación entre desarrollo y distribución

## 12.1 En desarrollo
Se acepta:
- Maven
- Java 21 instalado
- Python 3.11 instalado
- `.venv`
- instalación manual controlada de dependencias

## 12.2 En distribución
Debe buscarse:
- runtime Java incluido o controlado
- backend Python autocontenido
- dependencias resueltas
- modelos incluidos
- no depender de instalaciones manuales del usuario final

---

## 13. Archivos de dependencia sugeridos

## 13.1 Backend Python

### `requirements-core.txt`
```text
fastapi
uvicorn
pydantic
numpy
sounddevice
reportlab
python-docx
psutil
requests
```

### `requirements-ai.txt`
```text
torch
huggingface_hub
# + dependencias reales del motor STT
# + dependencias reales del motor LLM
# + dependencias reales del motor TTS
```

---

## 13.2 Frontend Java
En el `pom.xml` deben declararse al menos:
- JavaFX
- librería HTTP cliente para consumir backend local
- librería JSON si hace falta separar serialización
- librería de logging si se desea una capa más formal

---

## 14. Logging y configuración

## 14.1 Backend
Debe usar configuración externa para:
- rutas de modelos
- device policy
- puerto local
- límites de respuesta
- rutas de logs

## 14.2 Frontend
Debe usar configuración externa o properties para:
- puerto backend
- nombre de app
- ruta de assets si corresponde
- flags visuales/técnicos

---

## 15. Scripts y reproducibilidad

Se recomienda preparar scripts para:
- crear entorno Python
- instalar dependencias core
- instalar dependencias AI
- descargar modelos
- ejecutar backend en desarrollo
- ejecutar frontend en desarrollo

Esto permite reducir errores de onboarding.

---

## 16. Recomendaciones de implementación inicial

### Frontend
- cerrar primero `pom.xml`
- fijar Java 21
- integrar JavaFX y cliente HTTP

### Backend
- crear `.venv`
- instalar `requirements-core.txt`
- levantar FastAPI primero
- no integrar inferencia pesada hasta validar estructura

### IA
- integrar primero un motor real a la vez
- evitar instalar de golpe todo el stack pesado si aún no se probó la base

---

## 17. Qué no hacer

- no depender del Python global del sistema
- no usar versiones aleatorias sin documentar
- no mezclar dependencias core y AI en un solo archivo desde el inicio
- no asumir CUDA/GPU como obligatoria
- no meter modelos dentro de `src/`
- no acoplar JavaFX directamente a librerías de IA

---

## 18. Resumen final

La base técnica concreta del proyecto queda así:

### Frontend
- Java 21
- Eclipse Temurin 21
- Maven
- JavaFX

### Backend
- Python 3.11
- `.venv`
- FastAPI
- Uvicorn
- Pydantic
- NumPy
- sounddevice
- ReportLab
- python-docx
- psutil
- requests

### Inferencia
- separación por engines
- dependencias pesadas en archivo aparte
- `torch` y `huggingface_hub` como base probable del stack de TTS/IA
- asignación CPU/GPU por motor

Este documento cierra la base de runtimes y dependencias para comenzar la implementación del proyecto con una estrategia técnica ordenada.

