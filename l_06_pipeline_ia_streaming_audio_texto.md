# L06 — Pipeline de IA, Streaming y Flujo Técnico de Audio/Texto

## 1. Objetivo
Definir el flujo técnico detallado del sistema de inferencia local, incluyendo:
- captura de audio
- transcripción (STT)
- generación de texto (LLM)
- síntesis de voz (TTS)
- streaming por chunks
- buffers
- sincronización
- latencia y puntos críticos

Este documento sirve para que la implementación no trate el sistema como una caja negra, sino como un pipeline controlado y observable.

---

## 2. Visión general del pipeline

El sistema implementa un pipeline por turnos:

1. Usuario habla
2. Se captura audio
3. Se cierra la captura
4. STT convierte audio a texto
5. LLM genera respuesta en texto por partes
6. TTS convierte texto en audio progresivamente
7. Audio se reproduce mientras aún se generan nuevas partes
8. Se cierra el turno y el sistema vuelve a READY

---

## 3. Etapas del pipeline

## 3.1 Etapa A — Captura de audio

### Objetivo
Capturar audio desde el micrófono seleccionado mientras el usuario habla.

### Entrada
- micrófono activo
- evento UI: `startListening`

### Salida
- buffer de audio bruto

### Consideraciones
- formato consistente
- duración limitada
- control de inicio/fin por clic
- no depender todavía de VAD automático en V1

### Datos generados
- audio buffer
- timestamp de inicio
- timestamp de fin
- duración total

---

## 3.2 Etapa B — Normalización / preparación de audio

### Objetivo
Dejar el audio en un formato adecuado para STT.

### Posibles tareas
- resample
- conversión mono
- ajuste de sample rate
- limpieza mínima
- validación de tamaño

### Salida
- audio listo para transcripción

---

## 3.3 Etapa C — STT (speech-to-text)

### Objetivo
Convertir audio a texto.

### Entrada
- audio procesado

### Salida
- texto transcrito
- confianza aproximada si el motor la ofrece

### Casos posibles
- texto válido
- silencio
- ruido / transcripción fallida

### Reglas V1
- si no hay texto útil, el pipeline no pasa al LLM
- se genera mensaje fallback amigable

---

## 3.4 Etapa D — Construcción del prompt

### Objetivo
Preparar la entrada del LLM usando:
- personalidad base
- historial de sesión
- último texto del usuario

### Componentes del prompt
- instrucciones del sistema
- tono amigable
- límite de longitud de respuesta
- contexto conversacional inmediato
- mensaje actual del usuario

### Regla importante
La memoria solo vive durante la sesión activa.

---

## 3.5 Etapa E — LLM (generación de texto)

### Objetivo
Generar respuesta natural en español.

### Entrada
- prompt completo

### Salida
- chunks de texto o tokens

### Restricciones funcionales
- respuesta corta
- normalmente 1–2 frases
- máximo un párrafo
- tono amistoso
- evitar divagaciones

### Consideraciones técnicas
- el engine puede generar tokens o bloques intermedios
- no debe esperarse obligatoriamente la respuesta completa para iniciar TTS

---

## 3.6 Etapa F — Agrupación semántica de texto (chunking de texto)

### Objetivo
Convertir el flujo de tokens del LLM en fragmentos adecuados para TTS.

### Problema
El LLM puede emitir tokens demasiado pequeños para sintetizar audio de manera eficiente.

### Solución
Usar una política de agrupación de texto, por ejemplo:
- hasta signo de puntuación
- hasta longitud mínima razonable
- hasta pausa natural

### Resultado
- `TextChunk 1`
- `TextChunk 2`
- `TextChunk 3`

### Beneficio
Permite equilibrio entre:
- baja latencia
- naturalidad de voz
- menor fragmentación

---

## 3.7 Etapa G — TTS en streaming

### Objetivo
Convertir cada `TextChunk` en audio reproducible sin esperar el texto completo.

### Entrada
- texto por chunks

### Salida
- audio chunks

### Regla clave
TTS trabaja en paralelo con la generación continua del LLM, en la medida que el motor lo permita.

### Beneficio
Reduce latencia percibida y hace que la respuesta se sienta más viva.

---

## 3.8 Etapa H — Reproducción de audio

### Objetivo
Emitir el audio a medida que llega desde TTS.

### Consideraciones
- cola de reproducción
- evitar cortes bruscos
- reproducir por orden
- bloquear nueva captura mientras se responde

### Componente sugerido
- `AudioPlaybackQueue`

---

## 4. Buffers y colas

## 4.1 Audio Input Buffer
Contiene audio crudo del usuario mientras habla.

## 4.2 Transcript Buffer
Contiene texto resultante de STT.

## 4.3 LLM Token Buffer
Contiene tokens o subcadenas generadas por el LLM.

## 4.4 Text Chunk Queue
Cola de texto lista para TTS.

## 4.5 Audio Chunk Queue
Cola de audio listo para reproducir.

---

## 5. Sincronización entre etapas

## 5.1 Modelo mental
Aunque la interacción sea por turnos, internamente algunas etapas pueden solaparse:

- LLM genera texto
- TTS sintetiza fragmentos anteriores
- audio se reproduce

Es decir, existe un pipeline semi-superpuesto.

---

## 5.2 Regla de sincronización V1
- captura del usuario no se solapa con reproducción de respuesta
- generación de texto y TTS sí pueden solaparse
- reproducción y síntesis sí pueden solaparse

---

## 6. Estados internos del pipeline

- `CAPTURING_AUDIO`
- `PREPARING_AUDIO`
- `TRANSCRIBING`
- `BUILDING_PROMPT`
- `GENERATING_TEXT`
- `CHUNKING_TEXT`
- `SYNTHESIZING_AUDIO`
- `PLAYING_AUDIO`
- `COMPLETED`
- `FAILED`

Estos estados pueden mapearse a estados visibles simplificados de la UI.

---

## 7. Métricas importantes

El sistema debe poder medir, al menos:
- duración de captura
- tiempo STT
- tiempo hasta primer token
- tiempo hasta primer chunk de texto útil
- tiempo hasta primer audio reproducible
- duración total de respuesta

### Métricas derivadas importantes
- latencia STT
- latencia del LLM
- latencia TTS
- latencia extremo a extremo

---

## 8. Latencia extremo a extremo

## 8.1 Definición
Tiempo desde que el usuario termina de hablar hasta que escucha el primer audio de la IA.

## 8.2 Fórmula conceptual

Latencia total ≈
- preparación de audio
- STT
- construcción de prompt
- tiempo hasta primer bloque útil del LLM
- tiempo hasta primer chunk sintetizado por TTS
- inicio de reproducción

### Objetivo V1
Que la latencia percibida sea razonable, aunque no instantánea.

---

## 9. Política CPU/GPU dentro del pipeline

Cada motor debe ejecutarse con su propio device si es necesario:

- STT → CPU o GPU
- LLM → CPU o GPU
- TTS → CPU o GPU

### Regla crítica
No asumir que LLM y TTS caben simultáneamente en GPU.

### Estrategia recomendada
- resolver dispositivo al inicio
- permitir fallback por motor
- exponer device activo en logs/estado técnico

---

## 10. Manejo de fallos en el pipeline

## 10.1 Falla de STT
- no se continúa con LLM
- se responde con fallback amistoso

## 10.2 Falla de LLM
- no se inicia TTS
- se devuelve mensaje de error controlado

## 10.3 Falla de TTS
- se conserva texto generado
- se omite audio si es necesario

## 10.4 Falla de reproducción
- se registra error
- sistema vuelve a READY si es seguro

---

## 11. Generación de reporte desde el pipeline

La conversación activa produce un historial estructurado que luego puede usarse para:
- resumen
- reporte TXT
- reporte PDF
- reporte DOCX

### Fuente del reporte
No depende del audio original, sino del historial conversacional estructurado:
- mensajes usuario
- mensajes IA
- timestamps
- metadatos opcionales

---

## 12. Componentes técnicos sugeridos

### Backend Python
- `AudioCaptureService`
- `AudioPreprocessor`
- `SpeechToTextEngine`
- `PromptBuilder`
- `LanguageModelEngine`
- `TextChunkAssembler`
- `TextToSpeechEngine`
- `AudioPlaybackQueue`
- `ConversationPipelineOrchestrator`
- `LatencyMetricsCollector`

---

## 13. Principios de implementación

1. El pipeline debe ser observable.
2. Cada etapa debe poder medirse.
3. El chunking de texto no debe depender de la UI.
4. La reproducción no debe bloquear el backend entero.
5. El pipeline debe degradar con elegancia.
6. Los fallos deben ser recuperables cuando sea posible.
7. La generación de reportes debe usar historial estructurado, no reconstrucción posterior.

---

## 14. Resumen final

El sistema no debe implementarse como una sola llamada monolítica, sino como un pipeline compuesto por etapas observables y parcialmente solapables.

La clave técnica del proyecto es transformar:
- audio del usuario
- en texto
- luego en respuesta textual
- luego en audio reproducible

Todo ello manteniendo control de:
- estados
- buffers
- chunks
- latencia
- CPU/GPU
- fallos

Este documento establece la lógica técnica necesaria para que el sistema se sienta fluido y profesional.