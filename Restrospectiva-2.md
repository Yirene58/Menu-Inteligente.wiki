# Retrospectiva del Sprint 2 – Menú Inteligente

**Fecha:** 25 de octubre de 2026  
**Facilitador:** Por definir  
**Equipo:** Equipo de Desarrollo Menú Inteligente (Sebastian Gomez, Irene Carrillo, David Cruz)  
**Proyecto:** Aplicación móvil Menú Inteligente  

---

## 1. Resumen del Sprint

* **Objetivo del Sprint:** Integración de ramas principales, implementación del módulo de inventario con gestión de imágenes (reconocimiento múltiple), filtros por tipos de dieta y motor de recomendaciones de recetas enfocadas en el aprovechamiento de alimentos.
* **Historias trabajadas:** 
  * **HU15:** Gestión e integración del inventario y filtros por tipos de dieta (Sebastian Gomez).
  * **HU02 / HU03:** Reconocimiento múltiple de productos vía imágenes (Gemini) y vista de inventario (David Cruz).
  * **HU04:** Lógica de recomendación de recetas e interfaz para la reducción del desperdicio de alimentos (Irene Carrillo).

---

## 2. Dinámica de la Retrospectiva

### ¿Qué nos impulsó a avanzar?
* **[Consolidación del proyecto]:** Se unificaron las ramas *Feature* hacia *Develop*, permitiendo trabajar sobre una base de código centralizada con todos los módulos conectados.
* **[Evolución del modelo de IA]:** Se refinó la lógica de visión computacional con Gemini para procesar varios productos dentro de una sola imagen y permitir la edición manual en inventario.
* **[Lógica de negocio sólida]:** Se diseñó un algoritmo eficaz para comparar ingredientes del inventario con recetas, priorizando aquellas que aprovechan insumos próximos a vencer.

### ¿Qué nos frenó o detuvo?
* **[Conflictos de Merge y Estructura]:** La unificación inicial de ramas en *Develop* causó pérdida de variables y desajustes en la estructura de archivos/permisos.
* **[Inconsistencias en el Prompt de IA]:** Extracción errónea de descripciones largas y sobreestimación de cantidades al escanear productos.
* **[Bloqueo por Terceros / Sobresaturación de API]:** C caída/sobresaturación del servicio de Gemini (Día 25/10) que impidió continuar con el desarrollo de la HU03.

###  ¿Qué peligros o riesgos detectamos?
* **[Dependencia crítica de APIs externas]:** La saturación de la API de Gemini bloquea directamente la cadena de valor del desarrollo y las pruebas del equipo.
* **[Falta de Mocks / Stubs de respaldo]:** Al no contar con respuestas simuladas cuando falla la IA, el frontend y la lógica dependiente quedan paralizados.
* **[Inestabilidad al fusionar ramas grandes]:** Realizar integración de múltiples funcionalidades al mismo tiempo genera regresiones en código previamente probado.

---

## 3. Ideas de Mejora (Brainstorming)

* **[Idea 1]:** Implementar un servicio de *Mocks* local para imitar las respuestas de Gemini cuando la API esté saturada o fuera de servicio.
* **[Idea 2]:** Refinar la ingeniería de prompts (*Prompt Engineering*) agregando restricciones explícitas de formato (JSON estricto, límites de caracteres y cantidades máximas).
* **[Idea 3]:** Establecer políticas de Git más estrictas: Pull Requests pequeños, frecuentes y con revisiones cruzadas para evitar pérdida de variables en *Develop*.
* **[Idea 4]:** Diseñar un conjunto de datos de prueba (*Datasets*) para la lógica de recomendación de recetas bajo distintas combinaciones de dietas.

---

## 4. Plan de Acción (Action Items)

| # | Acción concreta | Responsable | Criterio de éxito |
| :-: | :--- | :--- | :--- |
| **1** | **Implementar Mocks para Gemini:** Crear respuestas JSON simuladas para desarrollo offline. | David Cruz | Poder desarrollar y probar la HU03/HU02 sin depender del estado del servicio de Gemini. |
| **2** | **Ajuste y Calibración de Prompts:** Restringir el prompt enviando parámetros exactos de salida (descripciones cortas y números precisos). | David Cruz | Precisión en el guardado de descripciones y cantidades en el inventario. |
| **3** | **Estrategia de Integración Continua:** Realizar *Merges* pequeños a *Develop* de forma diaria en lugar de acumulados. | Sebastian Gomez / Todo el equipo | Cero pérdida de código/variables durante el proceso de integración. |
| **4** | **Validación de Filtros y Recetas:** Probar la lógica de la HU04 utilizando los filtros de dieta de la HU15. | Irene Carrillo / Sebastian Gomez | Sugerencias de recetas filtradas correctamente según la dieta seleccionada. |

---

## 5. Preguntas Obligatorias y Conclusiones del Equipo

### ¿Qué hicimos bien?
* Consolidamos la arquitectura del proyecto unificando las distintas funcionalidades desarrolladas por el equipo.
* Mejoramos la precisión funcional del escaneo de imágenes para soportar múltiples productos simultáneamente.
* Ajustamos oportunamente la lógica de selección de recetas para garantizar su relevancia respecto al inventario.

### ¿Qué no hicimos tan bien?
* No previmos un plan de contingencia (*fallback/mock*) ante la caída o sobresaturación de servicios externos (Gemini).
* Sufrimos perdidas menores de código durante la resolución de conflictos de *Merge* al inicio del Sprint.
* Faltó validación previa de los formatos de respuesta de la IA antes de integrarla con el módulo de inventario.

### ¿Qué debemos mantener?
* La colaboración cercana para resolver problemas de lógica entre frontend y backend.
* Las pruebas continuas sobre las reglas de negocio (ej. criterios de recomendación de alimentos).
* La transparencia en los Dailys para reportar bloqueos externos a tiempo.

### ¿Qué debemos evitar?
* Depender al 100% de la disponibilidad de servicios en la nube para poder programar la lógica del sistema.
* Subir ramas a *Develop* sin previa verificación de conflictos en entorno local.
* Dejar los ajustes de prompts e IA para las etapas finales de las historias de usuario.

---

> **Cierre:** *"El Sprint 2 nos enseñó la importancia de desacoplar nuestro desarrollo de los servicios externos mediante mocks, y nos demostró que la integración continua y pequeña es la mejor herramienta para evitar conflictos de código."*