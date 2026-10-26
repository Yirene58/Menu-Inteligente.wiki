**Daily 3. Fecha 25/10/2026**

Asistentes - <*(Developers) Sebastian Gomez, Irene Carrillo, David Cruz*>

|HU|Development 3| ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--:|:--:|:--:|
|[HU15](HU15)|Sebastian Gómez| Habilitar el inventario para la implementacion de los filtros propuestos | Ninguno por ahora | Continuar con el Sprint | 
|[HU02](HU02)|David Cruz| Se creo una sección donde se puede ver el inventario ingresado tanto manualmente como por escaneo de imagen | creando el código ninguno, pero el servicio de Gemini estaba sobresaturado entonces no se pudo continuar para la creación de la HU03 (por lo que no se podían empezar analizar las imágenes) | Esperar a que el servicio de Gemini deje de estar sobresaturado y empezar con la creación de la HU03 | 
|[HU04](HU04)|Irene Carrillo| Durante las pruebas, se revisó el funcionamiento de la lógica de recomendación y se ajustaron los criterios de selección para mejorar la relevancia de las sugerencias. Como resultado, se avanzó en la validación de la HU04 y en el cumplimiento de sus criterios de aceptación | Ninguno | justar la lógica de recomendación según los resultados de las pruebas y verificar que las sugerencias funcionen correctamente con diferentes combinaciones de alimentos. | 


**Daily 2. Fecha 19/10/2026**

Asistentes - <*(Developers) Sebastian Gomez, Irene Carrillo, David Cruz*>

|HU|Development 2| ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--:|:--:|:--:|
|[HU15](HU15)|Sebastian Gómez| Se empezo a la implementacion de los filtros en el tipo de dieta que maneja el usuario | Ninguno| Continuar con el desarrollo| 
|[HU02](HU02)|David Cruz| Se cambiaron partes del codigo de reconocimiento de imagenes para analizar varios productos de una imagen. Ademas, se creo la pestaña de reconocimiento de alimentos, en donde hay una lista que guarda los productos de la imagen, esto con el fin de borrar datos que quedaron mal guardados | Por el momento el unico bloqueo que hay es con tema de la descripcion de los productos y las cantidades (muchas veces guarda mas de los necesarios) | Corregir el prompt para que deje las descripciones mas pequeñas y ponga solo cantidades que alcance a ver | 
|[HU04](HU04)|Irene Carrillo| Se trabajó en la lógica de comparación entre los ingredientes disponibles en el inventario y los requeridos por cada receta, estableciendo criterios para priorizar aquellas preparaciones que aprovechen la mayor cantidad de alimentos existentes. También se identificaron las validaciones necesarias para comprobar la compatibilidad de las recetas y garantizar que las sugerencias contribuyan a reducir el desperdicio de alimentos. | Ninguno |  Realizar pruebas para verificar que el sistema recomiende recetas compatibles y priorice aquellas que utilicen la mayor cantidad de ingredientes disponibles. | 


**Daily 1. Fecha 18/10/2026**

Asistentes - <*(Developers) Sebastian Gomez, Irene Carrillo, David Cruz*>

|HU|Development 1| ¿Qué ha hecho? | ¿Existe algún bloqueante? | ¿Qué voy a hacer? |
|:--:|:--:|:--:|:--:|:--:|
|[HU15](HU15)|Sebastian Gomez| Terminar de agregar todas las ramas Feature a la rama Develop para unir las historias realizadas por las partes del grupo | Problemas en la estructura de los archivos | Ajustar los cambios necesarios y otorgar los permisos para la implementacion| 
|[HU02](HU02)|David Cruz| Se implementarion los otros modulos creados por mis compañeros para poder tener todo el proyecto en conjunto | Se borraron algunas variables y la logica toca cambiarla un poco para que funcione bien de acuerdo a los otros modulos | Arreglar la logica y empezar la creacion del codigo para la segunda historia de usuario | 
|[HU04](HU04)|Irene Carrillo| Realizar los merge de todas las ramas feature hacia develop para consolidar las historias de usuario de todo el equipo | Ninguno | Revisar los mockups/diseños de la pantalla de recomendaciones y empezar a maquetar la vista del listado de recetas sugeridas. | 