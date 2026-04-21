# L01 — Visión del Producto, Alcance y Restricciones

## 1. Nombre del proyecto
**Chat de Voz Local (Desktop)**

---

## 2. Descripción general
Aplicación de escritorio desarrollada en **JavaFX (Java 21 + Maven)** con un **backend local en Python 3.11**, que permite mantener una conversación por voz en español con un agente virtual de personalidad amigable.

La aplicación funciona completamente **offline**, utilizando modelos locales para:
- STT (speech-to-text / voz a texto)
- LLM (modelo de lenguaje)
- TTS (text-to-speech / texto a voz en streaming)

El sistema implementa un **pipeline de inferencia por turnos**, donde el usuario habla, el sistema procesa, responde en texto y reproduce audio progresivamente.

---

## 3. Objetivo del producto

### 3.1 Objetivo funcional
Permitir conversaciones simples, naturales y fluidas en español, similares a interactuar con un amigo, sin necesidad de conexión a internet.

### 3.2 Objetivo técnico
Construir una aplicación que demuestre:
- Integración de múltiples motores de IA local
- Orquestación de audio + texto + modelos
- Arquitectura limpia y modular
- Comunicación entre lenguajes (Java ↔ Python)
- Pipeline de inferencia en tiempo casi real

### 3.3 Objetivo profesional
Servir como proyecto formativo y demostrativo que permita:
- Aprender conceptos de arquitectura de software
- Aplicar patrones de diseño
- Comprender ejecución de modelos en CPU/GPU
- Generar un producto presentable a terceros (ej. clientes potenciales)

---

## 4. Alcance de la versión 1 (V1)

### 4.1 Funcionalidades incluidas
- Interfaz desktop con JavaFX
- Botón para iniciar/detener captura de voz
- Transcripción de voz a texto (STT)
- Generación de respuesta con LLM local
- Respuestas cortas (1–2 frases, máximo un párrafo)
- Síntesis de voz en **streaming por chunks** (TTS)
- Reproducción progresiva del audio generado
- Historial visual de la conversación (solo en sesión)
- Memoria de contexto limitada a la sesión activa
- Personalidad fija del agente (amigable, casual)
- Manejo básico de errores ("no entendí", "repite")
- Pantalla de inicialización de modelos
- Indicadores básicos:
  - estado del sistema
  - modelo cargado
  - latencia aproximada
- Generación de reporte bajo demanda (TXT/PDF/DOCX)
- Sección "Acerca de" con información del desarrollador

---

### 4.2 Funcionalidades excluidas (V1)
- Multilenguaje
- Multi-agentes
- Memoria persistente entre sesiones
- Interrupción de la IA durante el habla
- Conversación simultánea (full-duplex)
- Entrenamiento de modelos
- Uso de servicios externos (todo es local)
- Integración con bases de datos
- Sincronización en la nube

---

## 5. Experiencia de usuario (UX)

### 5.1 Flujo principal
1. Usuario abre la aplicación
2. Sistema carga modelos (pantalla de inicialización)
3. Estado: listo
4. Usuario presiona botón "Hablar"
5. Usuario habla
6. Usuario detiene grabación
7. Sistema procesa entrada
8. Sistema responde (texto + audio progresivo)
9. Usuario repite ciclo

---

### 5.2 Interacción
- Modelo de interacción: **por turnos**
- Activación de micrófono: clic manual
- Respuesta de IA: automática
- No hay interrupciones durante reproducción

---

### 5.3 Estilo del agente
- Tono: amigable, casual
- Rol: "amigo interesado"
- Capacidad:
  - conversación ligera
  - preguntas simples
  - sugerencias básicas
  - interés por el usuario

---

## 6. Arquitectura de alto nivel

### 6.1 Componentes

#### Frontend
- JavaFX (Java 21)
- Maven
- UI + control de estado

#### Backend local
- Python 3.11
- API local (FastAPI)
- Orquestación de inferencia

#### Motores de IA
- STT (voz → texto)
- LLM (texto → respuesta)
- TTS (texto → audio streaming)

---

### 6.2 Comunicación
- Protocolo: HTTP local (localhost)
- Cliente: JavaFX
- Servidor: Python

---

## 7. Política de ejecución (CPU/GPU)

El sistema debe:
- Detectar hardware disponible al iniciar
- Intentar usar GPU cuando sea posible
- Permitir fallback a CPU
- No asumir disponibilidad de VRAM suficiente

Configuración por motor:
- LLM: CPU/GPU
- TTS: CPU/GPU
- STT: CPU/GPU

---

## 8. Restricciones técnicas

- Aplicación completamente offline
- Modelos locales obligatorios
- Uso de Python como backend de inferencia
- JavaFX como única interfaz
- Empaquetado autocontenido (instalable)
- Dependencias controladas (no globales)

---

## 9. Consideraciones de rendimiento

- Latencia objetivo: baja, pero no crítica
- Respuestas cortas para mejorar fluidez
- Streaming de TTS para reducir percepción de espera
- Carga inicial de modelos obligatoria

---

## 10. Estrategia de empaquetado (conceptual)

La aplicación final deberá incluir:
- Ejecutable JavaFX
- Runtime Java
- Entorno Python aislado
- Dependencias Python
- Modelos de IA
- Configuración

Todo debe ejecutarse sin requerir instalación adicional por parte del usuario.

---

## 11. Valor del proyecto

### Técnico
- Arquitectura modular
- Integración multi-runtime
- Pipeline de inferencia local

### Profesional
- Proyecto demostrable
- Base para sistemas más complejos
- Evidencia de capacidad de ingeniería

### Evolución futura
- Mejora de modelos
- Nuevos dominios
- Integración en sistemas reales

---

## 12. Resumen final

Se trata de una **aplicación de escritorio autocontenida**, que implementa un **chat de voz local en español**, con una arquitectura profesional, modular y orientada a aprendizaje avanzado de integración de IA.

No es un producto final comercial complejo, sino un **MVP técnico serio** con potencial de evolución.