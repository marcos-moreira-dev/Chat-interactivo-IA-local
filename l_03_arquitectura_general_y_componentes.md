# L03 — Arquitectura General, Componentes y Responsabilidades

## 1. Objetivo de este documento

Definir la arquitectura lógica del sistema, separando claramente:
- frontend desktop
- backend local
- motores de inferencia
- comunicación entre procesos
- responsabilidades de cada módulo

Este documento sirve como base para diseñar paquetes, clases, interfaces y patrones de implementación.

---

## 2. Visión arquitectónica

El sistema se compone de **dos aplicaciones coordinadas localmente**:

### 2.1 Aplicación 1 — Frontend Desktop
Desarrollada en:
- Java 21
- JavaFX
- Maven

Responsabilidades:
- renderizar la interfaz gráfica
- gestionar interacción del usuario
- mostrar historial, estados y métricas
- habilitar o deshabilitar acciones según el estado
- iniciar y detener el backend local
- consumir la API HTTP local

---

### 2.2 Aplicación 2 — Backend Local de IA
Desarrollada en:
- Python 3.11
- FastAPI

Responsabilidades:
- inicializar modelos
- gestionar sesión conversacional
- procesar audio
- coordinar STT, LLM y TTS
- resolver uso de CPU/GPU
- exponer endpoints HTTP locales
- generar reportes
- registrar logs técnicos

---

## 3. Principio de diseño principal

La arquitectura debe seguir este principio:

> **La UI nunca debe contener lógica de inferencia, y el backend nunca debe depender de detalles de presentación.**

Traducción práctica:
- JavaFX controla experiencia y estado visual
- Python controla procesamiento e inferencia
- ambos se comunican mediante contratos explícitos

---

## 4. Estilo arquitectónico

## 4.1 Enfoque general
Se recomienda una arquitectura modular con separación por capas.

### Frontend JavaFX
Estilo recomendado:
- Presentation Layer
- Application Layer
- Infrastructure Client Layer

### Backend Python
Estilo recomendado:
- API Layer
- Application/Orchestration Layer
- Domain Layer
- Infrastructure/Inference Layer

---

## 5. Componentes del Frontend (JavaFX)

## 5.1 Presentation Layer
Responsable de:
- pantallas
- paneles
- controles visuales
- bindings
- animaciones simples
- eventos de usuario

Ejemplos de componentes:
- MainWindow
- ChatView
- StatusBar
- AudioControlsPanel
- TechnicalInfoPanel
- AboutDialog

---

## 5.2 Application Layer
Responsable de:
- traducir acciones del usuario en operaciones del sistema
- coordinar llamadas al backend
- controlar transiciones de estado en la UI
- decidir cuándo actualizar componentes visuales

Ejemplos:
- ConversationCoordinator
- AppStateManager
- SessionController
- StartupCoordinator

---

## 5.3 Infrastructure Client Layer
Responsable de:
- consumir HTTP local
- serializar/deserializar JSON
- manejar timeouts y errores de red local
- encapsular detalles de comunicación con Python

Ejemplos:
- LocalAiApiClient
- ReportClient
- HealthCheckClient

---

## 6. Componentes del Backend (Python)

## 6.1 API Layer
Responsable de:
- exponer endpoints
- validar requests
- mapear respuestas
- convertir errores internos a respuestas controladas

Ejemplos:
- `/health`
- `/startup/status`
- `/conversation/start-listening`
- `/conversation/stop-listening`
- `/conversation/message`
- `/conversation/stream`
- `/report/generate`
- `/system/status`

---

## 6.2 Application / Orchestration Layer
Responsable de:
- coordinar el flujo completo de conversación
- ejecutar pipeline STT → LLM → TTS
- manejar sesión
- administrar estados internos
- decidir fallbacks

Ejemplos:
- ConversationOrchestrator
- SessionService
- AudioCaptureCoordinator
- ResponseStreamingCoordinator
- ReportGenerationService

---

## 6.3 Domain Layer
Responsable de:
- representar el modelo conceptual del sistema
- encapsular reglas simples del negocio conversacional
- definir contratos internos y estados

Ejemplos:
- ConversationTurn
- SessionContext
- TranscriptSegment
- ResponseChunk
- AudioChunk
- ProcessingState
- DeviceMode
- ReportRequest
- ReportResult

---

## 6.4 Infrastructure / Inference Layer
Responsable de:
- interactuar con librerías reales
- cargar modelos
- ejecutar inferencia
- manejar hardware
- leer/escribir audio

Ejemplos:
- SttEngine
- LlmEngine
- TtsEngine
- AudioInputAdapter
- AudioOutputAdapter
- HardwareDetectionService
- DeviceResolver
- ModelLoader

---

## 7. Separación por motores de IA

El sistema debe tratar cada motor como un componente intercambiable.

## 7.1 STT Engine
Responsable de:
- recibir audio bruto
- convertir audio a texto
- detectar errores de transcripción

Contrato esperado:
- input: audio
- output: texto transcrito

---

## 7.2 LLM Engine
Responsable de:
- recibir prompt
- generar respuesta textual
- hacerlo en modo streaming cuando sea posible

Contrato esperado:
- input: prompt + contexto
- output: texto o chunks de texto

---

## 7.3 TTS Engine
Responsable de:
- recibir texto
- generar audio por partes
- permitir reproducción progresiva

Contrato esperado:
- input: texto o chunks de texto
- output: chunks de audio

---

## 8. Comunicación Java ↔ Python

## 8.1 Estilo de integración
La integración será mediante:
- HTTP local (`localhost`)
- JSON para contratos normales
- streaming controlado para texto/audio si aplica

---

## 8.2 Razón de esta decisión
Ventajas:
- desacopla tecnologías
- permite depuración más fácil
- facilita pruebas independientes
- hace más limpia la separación de responsabilidades
- es una arquitectura común y profesional

Desventajas aceptadas:
- complejidad adicional de arranque
- latencia local mínima por serialización

---

## 9. Ciclo de vida del sistema

## 9.1 Startup
1. JavaFX inicia
2. JavaFX lanza backend Python
3. JavaFX espera health check
4. Python detecta hardware
5. Python carga modelos
6. Python expone estado READY
7. UI habilita interacción

---

## 9.2 Ejecución
- usuario interactúa
- JavaFX consume backend
- Python orquesta inferencia
- JavaFX representa estado y resultados

---

## 9.3 Shutdown
1. usuario cierra app
2. JavaFX envía señal de cierre
3. backend libera recursos
4. JavaFX espera terminación limpia
5. ambos procesos finalizan

---

## 10. Política de CPU/GPU

## 10.1 Principio
El sistema no debe asumir que todos los motores caben al mismo tiempo en GPU.

## 10.2 Regla
Cada motor debe poder decidir su dispositivo de ejecución de forma independiente:
- STT → CPU o GPU
- LLM → CPU o GPU
- TTS → CPU o GPU

## 10.3 Consecuencia arquitectónica
Se requiere un componente que resuelva:
- hardware disponible
- memoria aproximada
- compatibilidad
- fallback

Ejemplos:
- HardwareDetectionService
- InferenceDevicePolicy
- RuntimeAssignmentResolver

---

## 11. Observabilidad y trazabilidad

El sistema debe registrar eventos importantes, por ejemplo:
- inicio de backend
- carga de modelos
- dispositivo elegido
- comienzo de captura
- fin de captura
- duración de STT
- duración de LLM
- duración de TTS
- errores y fallbacks

Esto permitirá:
- depuración
- medición de latencia
- crecimiento profesional del proyecto

---

## 12. Patrones de diseño recomendados

## 12.1 En frontend
- MVC/MVP/MVVM simplificado (según convenga a JavaFX)
- State Pattern para estados de UI
- Facade para cliente HTTP
- Observer / binding para sincronizar UI

## 12.2 En backend
- Strategy para motores STT/LLM/TTS
- Facade para exponer servicios de inferencia
- Orchestrator para pipeline conversacional
- Factory para crear engines
- Adapter para librerías externas

---

## 13. Reglas arquitectónicas importantes

1. Ninguna vista JavaFX debe invocar librerías de IA directamente.
2. Ningún endpoint debe contener lógica pesada incrustada.
3. La orquestación debe vivir en servicios dedicados.
4. Los motores deben esconder detalles de implementación.
5. La política de CPU/GPU debe ser configurable y observable.
6. El cierre del sistema debe liberar procesos y recursos.
7. El historial de sesión debe estar desacoplado de la UI.

---

## 14. Resumen final

La arquitectura del proyecto se basa en una **separación fuerte entre interfaz y procesamiento**, usando JavaFX para presentación y Python para backend de inferencia local.

El diseño debe priorizar:
- modularidad
- reemplazo de motores
- control de estados
- observabilidad
- empaquetado autocontenido
- posibilidad de evolución futura

Este documento establece la base para pasar al diseño detallado de paquetes, clases y contratos.