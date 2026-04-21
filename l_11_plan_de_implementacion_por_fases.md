# L11 — Plan de Implementación por Fases

## 1. Objetivo
Definir un orden de implementación realista para construir el proyecto sin intentar resolver todo al mismo tiempo.

Este documento busca:
- reducir riesgo técnico
- permitir pruebas incrementales
- validar arquitectura antes de integrar toda la IA
- mantener el proyecto controlable

---

## 2. Principio general

La implementación debe avanzar desde lo más controlable hacia lo más complejo.

Regla principal:

> **Primero validar estructura y flujo, luego integrar motores, y recién después pulir streaming, reportes y empaquetado.**

---

## 3. Estrategia general

Se recomienda construir el proyecto en capas funcionales:

1. **Base del proyecto**
2. **Frontend JavaFX mínimo**
3. **Backend Python mínimo**
4. **Integración HTTP local**
5. **Primer flujo conversacional falso (mock)**
6. **STT real**
7. **LLM real**
8. **TTS real**
9. **Streaming real**
10. **Reportes**
11. **Observabilidad y panel técnico**
12. **Empaquetado**

---

## 4. Fase 0 — Preparación del entorno

### Objetivo
Dejar el proyecto listo para empezar sin desorden.

### Tareas
- crear estructura raíz del repositorio
- crear módulo `app-desktop-javafx`
- crear módulo `app-local-ai-service`
- definir Java 21 + Maven
- definir Python 3.11 + entorno virtual
- crear `.gitignore`
- crear `README.md` inicial
- crear carpetas `models/`, `config/`, `logs/`, `exports/`, `assets/`, `scripts/`

### Resultado esperado
Proyecto vacío pero bien estructurado.

---

## 5. Fase 1 — Frontend JavaFX base

### Objetivo
Tener una ventana funcional con layout y estados visuales, sin depender aún de IA real.

### Tareas
- crear `MainApp`
- crear ventana principal
- crear `ChatView`
- crear `ControlPanel`
- crear `StatusBar`
- crear `AboutDialog`
- implementar estados visuales básicos:
  - LOADING
  - READY
  - LISTENING
  - PROCESSING
  - ERROR
- habilitar/deshabilitar botones según estado

### Resultado esperado
UI funcional navegable, aunque todavía sin backend real.

---

## 6. Fase 2 — Backend Python base

### Objetivo
Tener un backend local arrancable por FastAPI, sin IA real todavía.

### Tareas
- crear `main.py`
- crear `/health`
- crear `/startup/status`
- crear `/system/status`
- crear estructura API/Application/Domain/Infrastructure/Engines
- crear logging básico
- crear archivos de configuración base
- crear modelo mínimo de estado interno

### Resultado esperado
Backend corriendo localmente y respondiendo endpoints básicos.

---

## 7. Fase 3 — Integración JavaFX ↔ Python

### Objetivo
Conectar frontend y backend localmente.

### Tareas
- implementar `LocalAiApiClient`
- hacer health check desde JavaFX
- iniciar backend desde JavaFX
- esperar `READY`
- reflejar estado en UI
- manejar error si backend no inicia

### Resultado esperado
La app abre, lanza backend y refleja estado correctamente.

---

## 8. Fase 4 — Flujo conversacional mock (sin IA real)

### Objetivo
Validar el flujo completo sin depender todavía de STT/LLM/TTS reales.

### Tareas
- implementar `startListening`
- implementar `stopListening`
- simular transcripción fija
- simular respuesta del agente
- simular streaming de texto
- simular audio o marcador de audio
- validar cambio de estados

### Resultado esperado
La aplicación ya “se siente viva”, aunque la inteligencia sea falsa.

### Importancia
Esta fase reduce muchísimo el riesgo de culpar a la IA por problemas que en realidad son de arquitectura o UI.

---

## 9. Fase 5 — STT real

### Objetivo
Integrar el primer motor real de voz a texto.

### Tareas
- capturar audio real desde micrófono
- seleccionar dispositivo de entrada
- guardar buffer temporal
- normalizar audio
- integrar `SttEngine`
- obtener texto real
- manejar silencio / audio inválido

### Resultado esperado
El usuario habla y el sistema obtiene transcripción real.

### Criterio de éxito
Aunque no sea perfecto, debe ser usable y estable.

---

## 10. Fase 6 — LLM real

### Objetivo
Integrar el modelo de lenguaje local real.

### Tareas
- implementar `LlmEngine`
- cargar modelo local
- construir prompt base usando L10
- pasar historial de sesión
- generar respuesta textual breve
- medir tiempo hasta respuesta

### Resultado esperado
El sistema responde en texto de forma coherente.

### Criterio de éxito
La calidad debe ser suficiente para conversación ligera, no perfección total.

---

## 11. Fase 7 — TTS real

### Objetivo
Integrar síntesis de voz real para la respuesta textual.

### Tareas
- implementar `TtsEngine`
- cargar modelo/local runtime TTS
- sintetizar texto corto
- reproducir audio generado
- validar claridad y estabilidad

### Resultado esperado
La respuesta textual también se escucha en audio.

---

## 12. Fase 8 — Streaming real de texto y audio

### Objetivo
Pasar de respuesta monolítica a respuesta progresiva.

### Tareas
- implementar chunking de texto
- emitir texto por partes
- convertir chunks de texto a audio
- enviar `TEXT_CHUNK` y `AUDIO_CHUNK`
- reproducir audio progresivamente
- medir tiempo hasta primer audio

### Resultado esperado
El sistema responde de forma más fluida y natural.

### Importancia
Esta fase es la que más impacta la percepción de calidad del producto.

---

## 13. Fase 9 — Reportes

### Objetivo
Permitir generar resumen o reporte a partir del historial.

### Tareas
- estructurar historial de sesión
- implementar `ReportService`
- generar TXT
- generar PDF
- generar DOCX
- permitir solicitud desde UI o por frase/prompt controlado

### Resultado esperado
El sistema produce un documento útil y exportable.

---

## 14. Fase 10 — Panel técnico, métricas y observabilidad

### Objetivo
Dar visibilidad técnica al sistema para aprendizaje y depuración.

### Tareas
- mostrar device por motor
- mostrar modelo cargado
- mostrar latencias resumidas
- mostrar estado interno relevante
- registrar logs claros

### Resultado esperado
El proyecto ya sirve también como herramienta de estudio técnico.

---

## 15. Fase 11 — Robustez y fallbacks

### Objetivo
Hacer el sistema más resistente a errores reales.

### Tareas
- manejar fallos de carga de modelo
- fallback CPU/GPU
- fallback sin audio si TTS falla
- mensajes amigables de error
- limpieza de recursos
- cierre controlado

### Resultado esperado
Aplicación más estable y menos frágil.

---

## 16. Fase 12 — Empaquetado inicial

### Objetivo
Lograr una primera distribución autocontenida.

### Tareas
- empaquetar frontend JavaFX
- preparar runtime Java
- empaquetar backend Python o entorno aislado
- incluir modelos/config/assets
- preparar script o instalador inicial

### Resultado esperado
Primera versión ejecutable fuera del entorno de desarrollo.

---

## 17. Orden recomendado de pruebas

### Pruebas por prioridad
1. UI y estados
2. Backend y health check
3. Integración HTTP
4. Flujo mock completo
5. STT
6. LLM
7. TTS
8. Streaming
9. Reportes
10. Empaquetado

---

## 18. Qué NO hacer al inicio

- no integrar todos los motores juntos desde el día 1
- no empezar por streaming real
- no empezar por empaquetado
- no optimizar GPU demasiado pronto
- no depender de perfección del TTS/STT para validar arquitectura
- no mezclar reporte, panel técnico y lógica conversacional desde el principio

---

## 19. Milestone sugeridos

### Milestone A
UI + backend + health check

### Milestone B
flujo mock completo

### Milestone C
STT + LLM funcionando

### Milestone D
TTS integrado

### Milestone E
streaming real

### Milestone F
reportes + panel técnico

### Milestone G
build instalable

---

## 20. Criterio de MVP funcional serio

Se considera que el MVP está logrado cuando:
- la app inicia y carga backend correctamente
- el usuario puede hablar y detener
- se obtiene transcripción usable
- el LLM responde coherentemente
- el sistema habla con TTS
- existe historial de sesión
- se puede generar al menos un reporte simple
- la UI no se congela
- la app cierra limpiamente

---

## 21. Resumen final

La implementación debe avanzar por fases incrementales y testeables.

La clave del proyecto no es integrar “todo lo difícil” de una vez, sino construir una base sólida y luego reemplazar simulaciones por motores reales hasta llegar a un MVP técnico serio y empaquetable.

Este documento define el roadmap recomendado para llevar el proyecto desde arquitectura hasta ejecución real.

