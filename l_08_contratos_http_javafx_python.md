# L08 — Contratos HTTP entre JavaFX y Backend Python

## 1. Objetivo
Definir los contratos HTTP locales entre la aplicación JavaFX y el backend Python para que:
- exista desacoplamiento claro
- los DTOs puedan implementarse sin ambigüedad
- la integración sea estable y testeable
- el flujo del sistema quede explícito

Este documento no define la implementación interna, sino la interfaz de comunicación entre procesos.

---

## 2. Principios generales

### 2.1 Alcance
- Comunicación solo en `localhost`
- Sin exposición pública a red externa
- JSON para requests/responses estándar
- Streaming para respuesta progresiva cuando aplique

### 2.2 Convención general de respuesta
Se recomienda una envoltura consistente:

```json
{
  "ok": true,
  "data": {},
  "meta": {},
  "error": null
}
```

En error:

```json
{
  "ok": false,
  "data": null,
  "meta": {},
  "error": {
    "code": "ERROR_CODE",
    "message": "Mensaje amigable o técnico controlado"
  }
}
```

---

## 3. Base URL

```text
http://127.0.0.1:{port}
```

Ejemplo V1:

```text
http://127.0.0.1:8787
```

El puerto debe quedar configurable.

---

## 4. Endpoints principales

## 4.1 Health Check
### `GET /health`

### Objetivo
Confirmar que el backend está vivo.

### Response
```json
{
  "ok": true,
  "data": {
    "status": "UP"
  },
  "meta": {},
  "error": null
}
```

---

## 4.2 Estado de arranque del sistema
### `GET /startup/status`

### Objetivo
Consultar si el backend ya terminó de cargar modelos y está listo.

### Response
```json
{
  "ok": true,
  "data": {
    "startupState": "READY",
    "models": {
      "stt": "loaded",
      "llm": "loaded",
      "tts": "loaded"
    },
    "devices": {
      "stt": "cpu",
      "llm": "gpu",
      "tts": "cpu"
    }
  },
  "meta": {},
  "error": null
}
```

Valores posibles de `startupState`:
- `INIT`
- `LOADING`
- `READY`
- `ERROR`

---

## 4.3 Estado del sistema
### `GET /system/status`

### Objetivo
Obtener estado técnico resumido para UI/panel técnico.

### Response
```json
{
  "ok": true,
  "data": {
    "appState": "READY",
    "models": {
      "stt": "loaded",
      "llm": "loaded",
      "tts": "loaded"
    },
    "devices": {
      "stt": "cpu",
      "llm": "gpu",
      "tts": "cpu"
    },
    "latency": {
      "lastSttMs": 210,
      "lastLlmMs": 640,
      "lastTtsMs": 380,
      "lastEndToEndMs": 1410
    }
  },
  "meta": {},
  "error": null
}
```

---

## 4.4 Listar micrófonos disponibles
### `GET /audio/input-devices`

### Objetivo
Permitir selección de micrófono desde JavaFX.

### Response
```json
{
  "ok": true,
  "data": {
    "devices": [
      {
        "id": "default",
        "name": "Micrófono predeterminado",
        "isDefault": true
      },
      {
        "id": "usb-mic-1",
        "name": "USB Microphone",
        "isDefault": false
      }
    ]
  },
  "meta": {},
  "error": null
}
```

---

## 4.5 Iniciar captura
### `POST /conversation/start-listening`

### Objetivo
Iniciar sesión de captura de audio.

### Request
```json
{
  "inputDeviceId": "default"
}
```

### Response
```json
{
  "ok": true,
  "data": {
    "conversationState": "LISTENING",
    "captureSessionId": "cap_001"
  },
  "meta": {},
  "error": null
}
```

---

## 4.6 Detener captura
### `POST /conversation/stop-listening`

### Objetivo
Detener captura y dejar audio listo para procesamiento.

### Request
```json
{
  "captureSessionId": "cap_001"
}
```

### Response
```json
{
  "ok": true,
  "data": {
    "conversationState": "PROCESSING",
    "audioReady": true
  },
  "meta": {},
  "error": null
}
```

---

## 4.7 Procesar turno completo
### `POST /conversation/process-turn`

### Objetivo
Procesar el último audio capturado y generar respuesta.

### Request
```json
{
  "captureSessionId": "cap_001",
  "showTranscript": true
}
```

### Response inicial sugerida
```json
{
  "ok": true,
  "data": {
    "conversationState": "RESPONDING",
    "streamId": "stream_001"
  },
  "meta": {},
  "error": null
}
```

---

## 4.8 Streaming de respuesta
### `GET /conversation/stream/{streamId}`

### Objetivo
Enviar progresivamente eventos de texto/audio/estado al frontend.

### Opciones de transporte
Para V1, una de estas dos:
- **SSE (Server-Sent Events)** recomendado para simplicidad
- WebSocket si luego se necesita mayor flexibilidad

Para V1 se recomienda **SSE**.

---

## 5. Eventos del streaming

## 5.1 Evento: transcripción
```json
{
  "eventType": "TRANSCRIPT_READY",
  "payload": {
    "text": "Hola, ¿cómo estás?"
  }
}
```

## 5.2 Evento: chunk de texto
```json
{
  "eventType": "TEXT_CHUNK",
  "payload": {
    "chunkIndex": 1,
    "text": "Hola, qué gusto escucharte."
  }
}
```

## 5.3 Evento: chunk de audio
```json
{
  "eventType": "AUDIO_CHUNK",
  "payload": {
    "chunkIndex": 1,
    "audioBase64": "..."
  }
}
```

## 5.4 Evento: estado
```json
{
  "eventType": "STATE_UPDATE",
  "payload": {
    "conversationState": "PLAYING"
  }
}
```

## 5.5 Evento: métricas
```json
{
  "eventType": "METRICS",
  "payload": {
    "sttMs": 210,
    "llmMs": 640,
    "ttsMs": 380,
    "endToEndMs": 1410
  }
}
```

## 5.6 Evento: fin de stream
```json
{
  "eventType": "STREAM_COMPLETED",
  "payload": {
    "conversationState": "READY"
  }
}
```

## 5.7 Evento: error
```json
{
  "eventType": "STREAM_ERROR",
  "payload": {
    "code": "TTS_FAILURE",
    "message": "No se pudo generar el audio"
  }
}
```

---

## 6. Endpoint alternativo sin audio streaming (opción de respaldo)
### `POST /conversation/message`

### Objetivo
Modo simplificado para pruebas iniciales: devuelve transcripción + texto final sin streaming completo.

### Request
```json
{
  "captureSessionId": "cap_001"
}
```

### Response
```json
{
  "ok": true,
  "data": {
    "transcript": "Hola, ¿cómo estás?",
    "responseText": "Hola, qué gusto escucharte. Espero que tu día vaya bien.",
    "conversationState": "READY"
  },
  "meta": {
    "sttMs": 210,
    "llmMs": 640,
    "ttsMs": 380,
    "endToEndMs": 1410
  },
  "error": null
}
```

Este endpoint sirve para:
- pruebas tempranas
- debugging
- fallback si el streaming aún no está listo

---

## 7. Reportes

## 7.1 Generar reporte
### `POST /report/generate`

### Objetivo
Generar resumen o documento derivado de la sesión activa.

### Request
```json
{
  "format": "pdf",
  "mode": "summary",
  "title": "Resumen de conversación"
}
```

Valores sugeridos:
- `format`: `txt`, `pdf`, `docx`
- `mode`: `summary`, `full`

### Response
```json
{
  "ok": true,
  "data": {
    "fileName": "reporte_conversacion.pdf",
    "filePath": "exports/reporte_conversacion.pdf"
  },
  "meta": {},
  "error": null
}
```

---

## 8. Cierre del backend
### `POST /system/shutdown`

### Objetivo
Permitir cierre controlado al terminar la app.

### Response
```json
{
  "ok": true,
  "data": {
    "status": "SHUTTING_DOWN"
  },
  "meta": {},
  "error": null
}
```

---

## 9. DTOs conceptuales para JavaFX

## 9.1 Request DTOs
- `StartListeningRequestDto`
- `StopListeningRequestDto`
- `ProcessTurnRequestDto`
- `GenerateReportRequestDto`

## 9.2 Response DTOs
- `ApiResponseDto<T>`
- `HealthResponseDto`
- `StartupStatusDto`
- `SystemStatusDto`
- `StartListeningResponseDto`
- `StopListeningResponseDto`
- `ProcessTurnResponseDto`
- `GenerateReportResponseDto`

## 9.3 Streaming DTOs
- `StreamEventDto`
- `TranscriptReadyEventDto`
- `TextChunkEventDto`
- `AudioChunkEventDto`
- `MetricsEventDto`
- `StateUpdateEventDto`
- `StreamCompletedEventDto`
- `StreamErrorEventDto`

---

## 10. Códigos de error sugeridos

- `BACKEND_NOT_READY`
- `STARTUP_FAILED`
- `INVALID_AUDIO`
- `STT_FAILURE`
- `LLM_FAILURE`
- `TTS_FAILURE`
- `PLAYBACK_FAILURE`
- `REPORT_GENERATION_FAILURE`
- `INVALID_REQUEST`
- `DEVICE_NOT_AVAILABLE`

---

## 11. Reglas de diseño de contratos

1. JavaFX no debe inferir lógica interna del backend por su cuenta.
2. Todo estado importante debe venir explícito en respuesta o streaming.
3. Los errores deben tener código estable y mensaje controlado.
4. Debe existir modo simplificado sin streaming para pruebas.
5. El streaming debe separar eventos de texto, audio, métricas y estado.
6. La API debe ser suficiente para reemplazar implementaciones internas sin romper el frontend.

---

## 12. Resumen final

Los contratos HTTP locales definen la frontera técnica entre JavaFX y Python. Deben ser:
- simples
- explícitos
- tipables
- estables
- observables

Este documento permite implementar el cliente Java, los controladores Python y las pruebas de integración sin ambigüedad.

