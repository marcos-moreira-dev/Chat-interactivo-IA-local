# L07 — Requisitos No Funcionales, Logs, Configuración y Empaquetado

## 1. Objetivo
Definir las reglas no funcionales del sistema, incluyendo:
- rendimiento
- estabilidad
- observabilidad
- configuración
- tolerancia a fallos
- cierre limpio
- empaquetado y distribución

Este documento complementa la arquitectura funcional y evita que la implementación se limite solo a “hacer que funcione”.

---

## 2. Requisitos no funcionales generales

## 2.1 Operación offline
El sistema debe funcionar completamente sin internet una vez instalado y configurado.

Incluye:
- modelos locales
- backend local
- frontend local
- generación de reportes local

---

## 2.2 Autocontención
La aplicación final debe ejecutarse sin depender de instalaciones manuales adicionales por parte del usuario final.

Eso implica incluir o controlar:
- runtime Java
- entorno Python
- librerías necesarias
- modelos locales
- archivos de configuración

---

## 2.3 Reproducibilidad
El proyecto debe poder levantarse de forma consistente en entorno de desarrollo y en distribución.

Implica:
- versiones fijas
- dependencias documentadas
- scripts de arranque claros
- estructura estable

---

## 2.4 Mantenibilidad
El código debe estar organizado para facilitar:
- lectura
- modificación
- reemplazo de motores
- depuración
- crecimiento futuro

---

## 3. Rendimiento

## 3.1 Objetivo general
El sistema debe sentirse ágil, aunque no instantáneo.

---

## 3.2 Criterios deseables
- carga inicial razonable
- respuesta corta y rápida
- reproducción progresiva del audio
- transición de estados sin congelar la UI

---

## 3.3 Requisito crítico
La UI nunca debe bloquearse mientras el backend procesa inferencia.

---

## 3.4 Política de degradación
Si el hardware no permite alto rendimiento:
- se aceptan respuestas más lentas
- se prioriza estabilidad sobre velocidad
- se permiten fallbacks CPU/GPU

---

## 4. Estabilidad y tolerancia a fallos

## 4.1 Regla general
Un fallo en un motor no debe colapsar toda la aplicación si existe un camino seguro de recuperación.

---

## 4.2 Casos esperados
- STT no entiende
- LLM falla
- TTS falla
- no hay GPU
- falla de carga de modelo
- audio inválido
- error de reproducción

---

## 4.3 Comportamiento esperado
- errores visibles amigables para usuario
- logs técnicos internos detallados
- retorno a estado seguro cuando sea posible

---

## 5. Observabilidad

## 5.1 Objetivo
Permitir inspeccionar qué está haciendo el sistema sin convertir la UI en una consola saturada.

---

## 5.2 Logs internos
Se deben registrar eventos como:
- arranque del frontend
- arranque del backend
- carga de configuración
- detección de hardware
- carga de modelos
- asignación de dispositivos CPU/GPU
- inicio/fin de captura
- duración de etapas del pipeline
- errores y fallbacks
- cierre del sistema

---

## 5.3 Métricas visibles resumidas
La UI puede mostrar de forma compacta:
- estado actual
- modelo cargado
- modo de device activo
- latencia aproximada

---

## 5.4 Panel técnico opcional
Se puede activar un panel con:
- resumen de latencias
- dispositivo por motor
- últimos eventos importantes

---

## 6. Logging

## 6.1 Principios
- los logs deben ser útiles, no ruidosos
- deben distinguir info, warning y error
- no deben exponer rutas sensibles innecesarias al usuario común

---

## 6.2 Niveles sugeridos
- INFO
- WARNING
- ERROR
- DEBUG (opcional solo en desarrollo)

---

## 6.3 Archivos de log
Se recomienda:
- un log general de aplicación
- rotación simple o tamaño controlado

Ejemplos:
- `logs/app.log`
- `logs/backend.log`

---

## 7. Configuración

## 7.1 Principio
Toda configuración importante debe estar fuera del código duro cuando sea razonable.

---

## 7.2 Configuraciones esperadas
- puerto local backend
- rutas de modelos
- selección por defecto de device
- límites de longitud de respuesta
- tamaño de chunk de texto
- opciones de audio
- nivel de logs
- nombre del agente

---

## 7.3 Estrategia sugerida
Usar archivos de configuración legibles, por ejemplo:
- `config/app-config.json`
- `config/backend-settings.json`

---

## 8. Seguridad básica local

## 8.1 Alcance realista
No se trata de una app conectada a internet, pero sí conviene proteger algunos aspectos básicos.

---

## 8.2 Reglas
- backend expuesto solo en `localhost`
- no abrir puertos externos innecesarios
- no ejecutar comandos arbitrarios desde prompts
- validar entradas antes de procesarlas
- controlar tamaño de audio/archivos

---

## 9. Gestión de recursos

## 9.1 Memoria
El sistema debe evitar crecimiento descontrolado de:
- historial en memoria
- buffers de audio
- colas de chunks
- cachés temporales

---

## 9.2 GPU/CPU
Debe registrarse:
- device activo por motor
- fallback ocurrido
- errores de carga por memoria insuficiente

---

## 9.3 Liberación de recursos
Al cerrar:
- detener captura
- detener reproducción
- liberar modelos si aplica
- cerrar procesos Python
- cerrar sockets/puertos locales

---

## 10. Cierre limpio (shutdown)

## 10.1 Requisito
No deben quedar procesos huérfanos después del cierre de la aplicación.

---

## 10.2 Comportamiento esperado
- JavaFX solicita cierre
- backend recibe señal
- backend termina tareas pendientes seguras
- backend libera recursos
- frontend espera confirmación o timeout controlado
- app termina

---

## 11. Empaquetado

## 11.1 Objetivo
Distribuir la aplicación como un producto instalable y autocontenido.

---

## 11.2 Componentes a empaquetar
- ejecutable frontend
- runtime Java
- backend Python
- dependencias Python
- modelos locales
- configuración
- assets (íconos, foto, etc.)

---

## 11.3 Filosofía de distribución
Para el usuario final debe sentirse como:
- instalar
- abrir
- usar

No como:
- instalar herramientas adicionales
- configurar runtimes manualmente
- descargar dependencias a mano

---

## 11.4 Entorno de desarrollo vs distribución
### Desarrollo
- Maven
- Java 21
- Python 3.11
- venv
- dependencias instaladas

### Distribución
- todo autocontenido
- instalador o carpeta portable

---

## 12. Portabilidad inicial

## 12.1 Plataforma objetivo V1
- Windows

## 12.2 Portabilidad futura
El diseño debe facilitar futura adaptación a Linux, aunque no sea prioridad inicial.

---

## 13. Documentación técnica mínima

El proyecto debe incluir al menos:
- README general
- instrucciones de desarrollo
- instrucciones de ejecución
- estructura de carpetas
- explicación de configuración
- explicación de modelos usados

---

## 14. Criterios de calidad

La implementación se considera aceptable si:
- el flujo completo funciona localmente
- la UI no se congela
- la aplicación puede iniciar/cerrar correctamente
- los modelos cargan de forma controlada
- el sistema responde con estabilidad
- el código respeta la arquitectura definida

---

## 15. Resumen final

Este proyecto no debe evaluarse solo por “si habla o no habla”, sino por su calidad como sistema de software.

Los requisitos no funcionales aquí definidos aseguran que el MVP sea:
- serio
- mantenible
- observable
- reproducible
- empaquetable
- útil como demostración profesional

Este documento cierra la base arquitectónica del proyecto antes de pasar a contratos, estructura de proyecto y guías de implementación.

