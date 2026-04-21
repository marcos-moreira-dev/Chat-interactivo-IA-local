# L02 — Flujo Conversacional, Estados y Casos de Uso

## 1. Objetivo de este documento

Definir con precisión:
- Cómo fluye la interacción usuario ↔ sistema
- Qué estados existen en la aplicación
- Qué hace cada componente en cada etapa
- Cómo se manejan errores y casos borde

Este documento es clave para implementar la lógica del sistema sin ambigüedades.

---

## 2. Flujo principal (Happy Path)

### 2.1 Inicio de la aplicación

1. Usuario abre la aplicación
2. JavaFX inicia backend Python
3. Backend:
   - Detecta hardware (CPU/GPU)
   - Carga modelos (LLM, TTS, STT)
4. UI muestra estado: "Cargando..."
5. Backend confirma: "READY"
6. UI cambia a estado: "Listo"
7. Botón "Hablar" se habilita

---

### 2.2 Interacción por turno

#### Paso 1 — Inicio de captura
1. Usuario hace clic en "Hablar"
2. UI cambia a estado: "Escuchando"
3. Se activa micrófono

#### Paso 2 — Captura de voz
4. Usuario habla
5. Audio se guarda en buffer

#### Paso 3 — Fin de captura
6. Usuario hace clic en "Detener"
7. UI cambia a estado: "Procesando"
8. Se detiene captura

#### Paso 4 — STT (voz → texto)
9. Backend procesa audio
10. Se obtiene texto
11. UI muestra transcripción (si está activada)

#### Paso 5 — LLM (texto → respuesta)
12. Backend envía texto al LLM
13. LLM genera respuesta en chunks (tokens)

#### Paso 6 — TTS streaming
14. Cada chunk de texto:
   - se convierte a audio
   - se envía progresivamente
15. Audio se reproduce en paralelo
16. UI muestra texto generado progresivamente

#### Paso 7 — Finalización
17. Backend termina respuesta
18. UI cambia a estado: "Listo"
19. Botón "Hablar" vuelve a habilitarse

---

## 3. Estados del sistema

### 3.1 Estados principales

- INIT → Inicialización
- LOADING → Cargando modelos
- READY → Listo
- LISTENING → Escuchando usuario
- PROCESSING → Procesando entrada
- RESPONDING → Generando respuesta
- PLAYING → Reproduciendo audio
- ERROR → Error

---

### 3.2 Transiciones

INIT → LOADING → READY

READY → LISTENING → PROCESSING → RESPONDING → PLAYING → READY

Cualquier estado → ERROR

---

## 4. Casos de uso principales

### 4.1 Conversación básica

Usuario:
- "Hola, ¿cómo estás?"

Sistema:
- responde amigablemente
- voz + texto

---

### 4.2 Conversación ligera

Usuario:
- "Hoy estuve cansado"

Sistema:
- responde con interés
- puede hacer preguntas simples

---

### 4.3 Conversación temática ligera

Usuario:
- "Háblame de los monos"

Sistema:
- responde con información básica
- sin profundidad excesiva

---

### 4.4 Generación de reporte

Usuario:
- "Hazme un resumen de lo que hablamos"

Sistema:
- procesa historial
- genera texto estructurado
- opcional: exporta a archivo

---

## 5. Casos de error (muy importantes)

### 5.1 Audio vacío

Problema:
- usuario no habló o audio inválido

Comportamiento:
- sistema responde:
  "Creo que no te escuché bien, ¿puedes repetir?"
- vuelve a estado READY

---

### 5.2 STT falla

Problema:
- no se puede transcribir

Comportamiento:
- mensaje amigable
- log técnico interno

---

### 5.3 LLM falla

Problema:
- timeout
- error de inferencia

Comportamiento:
- respuesta fallback:
  "Tuve un problema pensando la respuesta, intentemos otra vez"

---

### 5.4 TTS falla

Problema:
- no se puede generar audio

Comportamiento:
- mostrar texto igual
- no bloquear conversación

---

### 5.5 GPU no disponible

Problema:
- no hay GPU o falla

Comportamiento:
- fallback a CPU
- log informativo

---

## 6. Control de UI

### 6.1 Botones

- "Hablar":
  - activo solo en READY

- "Detener":
  - activo solo en LISTENING

---

### 6.2 Indicadores

- círculo animado:
  - azul → escuchando
  - naranja → procesando
  - verde → listo

- texto de estado:
  - "Escuchando..."
  - "Procesando..."
  - "Respondiendo..."

---

## 7. Streaming (concepto clave)

El sistema NO espera la respuesta completa.

Flujo:
- LLM genera texto por partes
- TTS convierte cada parte
- audio se reproduce inmediatamente

Beneficio:
- reduce latencia percibida
- hace el sistema más natural

---

## 8. Sesión de conversación

- historial vive en memoria
- se pierde al cerrar app
- se usa para:
  - contexto
  - generación de reportes

---

## 9. Cierre de aplicación

1. Usuario cierra app
2. JavaFX envía señal de shutdown
3. Python:
   - detiene audio
   - libera modelos
   - cierra procesos
4. app termina sin procesos colgados

---

## 10. Resumen

El sistema implementa un flujo controlado por estados, con interacción por turnos, streaming de respuesta y manejo explícito de errores, garantizando estabilidad y claridad en la experiencia del usuario.