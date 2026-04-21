# L04 — Diseño UI/UX (JavaFX)

## 1. Objetivo
Definir la interfaz de usuario, sus pantallas, componentes, estados visuales y comportamiento para una experiencia clara, minimalista y funcional.

---

## 2. Principios de diseño

- Minimalista (sin ruido innecesario)
- Funcional primero (no decorativo)
- Estados visibles y claros
- Interacción por turnos evidente
- Feedback inmediato al usuario
- Consistencia visual

---

## 3. Layout general

La aplicación tendrá una **ventana principal única** con 3 zonas:

### 3.1 Zona superior — Estado
- Indicador de estado (texto + color)
- Modelo cargado (ej: LLM: activo, TTS: activo)
- Latencia aproximada

---

### 3.2 Zona central — Conversación
- Historial de conversación
- Burbujas o bloques de texto:
  - Usuario
  - IA
- Scroll automático
- Opción de mostrar/ocultar texto

---

### 3.3 Zona inferior — Control
- Botón principal: **Hablar / Detener**
- Indicador visual de micrófono
- Feedback visual (círculo animado)

---

## 4. Estados visuales

### 4.1 READY (Listo)
- Color: verde
- Texto: "Listo"
- Botón: "Hablar" activo

### 4.2 LISTENING (Escuchando)
- Color: azul
- Texto: "Escuchando..."
- Animación: pulso
- Botón: "Detener"

### 4.3 PROCESSING (Procesando)
- Color: naranja
- Texto: "Procesando..."
- Botón deshabilitado

### 4.4 RESPONDING (Generando)
- Texto: "Respondiendo..."
- Texto IA aparece progresivamente

### 4.5 PLAYING (Reproduciendo)
- Indicador de audio activo
- Sin interacción del usuario

### 4.6 ERROR
- Color: rojo
- Mensaje amigable

---

## 5. Componentes clave

### 5.1 ChatView
- Lista de mensajes
- Diferenciación visual usuario/IA
- Render incremental de texto

### 5.2 ControlPanel
- Botón principal
- Indicador de micrófono
- Estado actual

### 5.3 StatusBar
- Estado global
- Modelo activo
- Latencia

### 5.4 TechnicalPanel (opcional visible)
- Toggle ON/OFF
- Muestra:
  - latencia
  - device (CPU/GPU)
  - logs resumidos

### 5.5 AboutDialog
- Foto del desarrollador
- Nombre
- Contacto
- Redes

---

## 6. Interacciones clave

### 6.1 Hablar
- Usuario presiona "Hablar"
- Estado cambia a LISTENING

### 6.2 Detener
- Usuario presiona "Detener"
- Estado cambia a PROCESSING

### 6.3 Respuesta
- Texto aparece en streaming
- Audio se reproduce progresivamente

### 6.4 Finalización
- Estado vuelve a READY

---

## 7. Opciones de usuario

- Mostrar/Ocultar transcripción
- Selección de micrófono (si hay varios)
- Activar panel técnico

---

## 8. Experiencia del agente

- Tono amigable
- Respuestas cortas
- Naturalidad
- Mensajes de fallback amigables

---

## 9. Cierre visual

- UI limpia
- sin saturación
- estados siempre visibles
- interacción intuitiva

---

## 10. Resumen

La interfaz prioriza claridad, control y feedback inmediato, alineada con un sistema por turnos, con mínima complejidad visual y enfoque en funcionalidad.