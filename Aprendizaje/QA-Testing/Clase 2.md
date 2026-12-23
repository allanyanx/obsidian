### Ciclos de Prueba
* Análisis: La parte donde tomas las historias de usuario, documentación y técnico
* Diseño: Creación de casos de prueba y planes de prueba, documentar escenarios de prueba, y dudas para la persona que reporto, que suele ser un Líder técnico
* Ejecución. Estas se subdividen en dos grandes grupos:
  * Pruebas estáticas
  * Pruebas dinámicas: manuales y automatizadas

#### Pruebas estáticas
- Revisas el código manualmente o casos similares, revisando documentación para prevenir futuros bugs o errores
#### Pruebas dinámicas
##### Funcionales
* Pruebas unitarias
* Pruebas de sistema: son end to end
* Pruebas de aceptación: La parte final en la que se certifica con el usuario
* Pruebas de integración: sirven para revisar como funcionan diferentes funcionalidades en conjunto
Herramientas para pruebas de integración: POSTMAN, JUnit
##### No funcionales
Se pueden utilizar frameworks automatizados como cypress, selenium, etc
- Pruebas de rendimiento:
	- Pruebas de estres: Superan el límite de la carga normal para visualizar como se comporta el sistema
	- Pruebas de carga: Son pruebas que simulan la carga real de usuarios en contra del sistema
	Herramienta recomendada: JMeter, Newman
- Pruebas de picos: Cuando cambia el flujo normal de usuarios
- Pruebas de volumen
- Pruebas de regresión: para ver si algo nuevo no daña algo que ya se probó
#### Finalmente ocurren los resultados
Se dan los resultados lol

#### Gestión de defectos
##### Abierto
En este paso se da un análisis del defecto, si es válido, es complicado de corregir, etc si aplica se deriva al siguiente paso, caso contrario se descarta. También puede derivarse para otro sprint.
##### Asignado
Se asigna un puntaje a una tarea en particular, es un caso por caso. La tarea se abrio y se derivo a este paso.
##### Corregido
El tester reporta si se corrigio el problema ocurrido
##### Reabierto
El tester reporta si la prueba sobre el problema corregido genero un nuevo problema que genera un error en pruebas de regresión
##### Cerrado
Se ha corregido todo exitosamente