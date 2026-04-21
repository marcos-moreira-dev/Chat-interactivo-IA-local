# L05 — Diseño Técnico Interno (Paquetes, Clases e Interfaces)

## 1. Objetivo
Definir la estructura interna del sistema a nivel de código:
- organización por paquetes
- clases principales
- interfaces
- responsabilidades
- patrones de diseño

Este documento es la base directa para implementación con IA.

---

# 2. FRONTEND — JavaFX (Java 21 + Maven)

## 2.1 Estructura de paquetes

```
com.marcos.chatvoz
 ├── presentation
 │    ├── view
 │    ├── controller
 │    └── component
 │
 ├── application
 │    ├── coordinator
 │    ├── state
 │    └── service
 │
 ├── domain
 │    ├── model
 │    └── enum
 │
 ├── infrastructure
 │    ├── client
 │    ├── dto
 │    └── mapper
 │
 └── config
```

---

## 2.2 Presentation Layer

### Clases principales

- `MainWindow`
- `ChatView`
- `ControlPanel`
- `StatusBar`
- `TechnicalPanel`
- `AboutDialog`

---

### Controllers

- `MainController`
- `ChatController`
- `ControlController`
- `StatusController`

Responsabilidad:
- manejar eventos UI
- delegar lógica a capa application

---

## 2.3 Application Layer

### Coordinadores (patrón Orchestrator)

- `ConversationCoordinator`
- `StartupCoordinator`
- `ShutdownCoordinator`

Responsabilidad:
- controlar flujo completo
- coordinar llamadas al backend
- sincronizar estados

---

### Gestión de estado (State Pattern)

- `AppStateManager`
- `AppState` (enum)

Estados:
- INIT
- LOADING
- READY
- LISTENING
- PROCESSING
- RESPONDING
- PLAYING
- ERROR

---

### Servicios de aplicación

- `AudioCaptureService`
- `AudioPlaybackService`
- `ConversationService`
- `UiUpdateService`

---

## 2.4 Domain Layer

### Modelos

- `Message`
- `ConversationTurn`
- `Session`
- `Transcript`
- `ResponseChunk`

---

### Enums

- `MessageType` (USER, AI)
- `ProcessingState`

---

## 2.5 Infrastructure Layer

### Cliente HTTP (Facade Pattern)

- `LocalAiApiClient`

Métodos:
- `startListening()`
- `stopListening()`
- `sendAudio()`
- `sendText()`
- `streamResponse()`
- `generateReport()`
- `getStatus()`

---

### DTOs

- `AudioRequestDto`
- `TextRequestDto`
- `ResponseChunkDto`
- `SystemStatusDto`

---

### Mapper

- `DtoMapper`

---

## 2.6 Config

- `AppConfig`
- `EndpointConfig`

---

# 3. BACKEND — Python (FastAPI)

## 3.1 Estructura de carpetas

```
backend/
 ├── api/
 ├── application/
 ├── domain/
 ├── infrastructure/
 ├── engines/
 ├── config/
 └── main.py
```

---

## 3.2 API Layer

Archivos:

- `health_controller.py`
- `conversation_controller.py`
- `report_controller.py`
- `system_controller.py`

Responsabilidad:
- endpoints HTTP
- validación
- respuestas

---

## 3.3 Application Layer (Orchestrator)

### Clases

- `ConversationOrchestrator`
- `SessionService`
- `AudioPipelineService`
- `StreamingCoordinator`
- `ReportService`

Responsabilidad:
- coordinar pipeline completo
- manejar sesión
- manejar estados

---

## 3.4 Domain Layer

### Entidades

- `ConversationTurn`
- `SessionContext`
- `TranscriptSegment`
- `ResponseChunk`
- `AudioChunk`

---

### Value Objects

- `DeviceMode`
- `ProcessingState`

---

## 3.5 Infrastructure Layer

### Audio

- `AudioInputAdapter`
- `AudioOutputAdapter`

---

### Hardware

- `HardwareDetectionService`
- `DeviceResolver`

---

### Modelos

- `ModelLoader`

---

## 3.6 Engines (Strategy Pattern)

### Interfaces

- `SttEngine`
- `LlmEngine`
- `TtsEngine`

---

### Implementaciones

- `WhisperSttEngine` (ejemplo)
- `LocalLlmEngine`
- `VibeVoiceTtsEngine`

---

## 3.7 Configuración

- `settings.py`
- `device_config.py`

---

# 4. Patrones de diseño aplicados

## Frontend

- MVC/MVVM híbrido
- State Pattern
- Facade
- Observer (bindings)

---

## Backend

- Strategy (engines)
- Orchestrator (pipeline)
- Factory (creación de engines)
- Adapter (librerías externas)
- Facade (servicios)

---

# 5. Flujo técnico resumido

1. JavaFX envía request
2. API recibe
3. Orchestrator procesa:
   - STT
   - LLM
   - TTS
4. StreamingCoordinator envía chunks
5. JavaFX renderiza y reproduce

---

# 6. Reglas técnicas

- No mezclar UI con lógica
- No mezclar engines entre sí
- Todo pasa por el orchestrator
- Engines deben ser reemplazables
- Configuración externa

---

# 7. Resumen

Este diseño permite:
- alta modularidad
- fácil mantenimiento
- escalabilidad
- aprendizaje profundo de arquitectura

Es una base profesional para implementación real.