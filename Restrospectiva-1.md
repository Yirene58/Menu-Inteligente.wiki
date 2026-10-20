# Retrospectiva del Sprint 1 – Menú Inteligente

**Fecha:** 03 de octubre de 2026  
**Facilitador:** Por definir  
**Equipo:** Equipo de Desarrollo Menú Inteligente (Sebastian Gomez, Irene Carrillo, David Cruz)  
**Proyecto:** Aplicación móvil Menú Inteligente

---

## Resumen del Sprint

- **Objetivo del Sprint:** Desarrollar las funcionalidades iniciales de análisis de imágenes, gestión de alimentos y sugerencias de almacenamiento.
- **Historias trabajadas:** HU01, HU11 y HU21.
- **Puntos de historia comprometidos:** No especificados en los Daily.
- **Puntos de historia terminados:** No especificados en los Daily.
- **Velocidad del equipo:** No disponible.

---

## Dinámica de la Retrospectiva

### 1. ¿Qué nos impulsó a avanzar?

- **[Trabajo en equipo]:** Se distribuyeron las responsabilidades para avanzar en diferentes funcionalidades.
- **[Integración de tecnologías]:** Se conectó Gemini con el backend para analizar imágenes de alimentos.
- **[Avance funcional]:** Se desarrollaron los endpoints para gestionar alimentos y se conectó la interfaz del módulo de sugerencias con el backend.

### 2. ¿Qué nos frenó o detuvo?

- **[Configuración del entorno]:** Se presentaron problemas con las versiones de Java, Quarkus y la base de datos.
- **[Integración de Gemini – HU01]:** Fue necesario ajustar la versión de la API para solucionar errores.
- **[Problemas de CORS – HU11]:** Las restricciones de comunicación dificultaron la conexión entre frontend y backend.
- **[Pruebas y diseño]:** Algunas pruebas y mejoras visuales quedaron pendientes durante el desarrollo.

### 3. ¿Qué peligros o riesgos detectamos?

- **[Pruebas tardías]:** Acumular las validaciones al final puede retrasar las entregas.
- **[Incompatibilidad técnica]:** Las diferencias de configuración entre equipos pueden generar errores.
- **[Integración tardía]:** No validar continuamente frontend y backend puede ocasionar problemas de comunicación.
- **[Experiencia de usuario]:** Dejar los ajustes visuales para el final puede afectar la calidad de la aplicación.

---

## Ideas de Mejora (Brainstorming)

- **[Idea 1]:** Documentar las versiones y la configuración del entorno de desarrollo.
- **[Idea 2]:** Realizar pruebas unitarias y de integración durante todo el sprint.
- **[Idea 3]:** Documentar los endpoints y estandarizar el intercambio de datos.
- **[Idea 4]:** Revisar el código antes de integrarlo a la rama principal.

---

## Plan de Acción (Action Items)

| # | Acción concreta | Responsable | Criterio de éxito |
|---|---|---|---|
| 1 | Documentar la configuración del entorno. | Todo el equipo | README actualizado. |
| 2 | Realizar pruebas durante el desarrollo. | Responsable de cada HU | Funcionalidades verificadas antes de integrarlas. |
| 3 | Documentar los endpoints del backend. | Responsables de frontend y backend | Comunicación entre módulos validada. |
| 4 | Implementar revisión de código. | Todo el equipo | Cambios revisados antes de integrarlos. |

---

## Preguntas Obligatorias y Conclusiones del Equipo

### ¿Qué hicimos bien?

- Avanzamos en las tres historias de usuario planteadas.
- Integramos Gemini y conectamos componentes del frontend con el backend.
- Resolvimos varios inconvenientes técnicos durante el desarrollo.

### ¿Qué no hicimos tan bien?

- Perdimos tiempo solucionando problemas de configuración.
- Algunas pruebas y ajustes visuales se dejaron para etapas posteriores.
- Faltó anticipar ciertos problemas de integración.

### ¿Qué debemos mantener?

- La distribución de tareas y la colaboración.
- La búsqueda conjunta de soluciones técnicas.
- El seguimiento de avances mediante los Daily.

### ¿Qué debemos evitar?

- Dejar las pruebas para el final del sprint.
- Trabajar con configuraciones diferentes sin documentarlas.
- Integrar componentes sin validar su funcionamiento.

**Cierre:** *"La retrospectiva nos permite identificar errores, aprender de las dificultades y mejorar continuamente como equipo de desarrollo."*