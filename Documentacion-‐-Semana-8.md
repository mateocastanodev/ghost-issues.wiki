# Estrategia de pruebas

https://docs.google.com/document/d/1MXjGuacbNh7-iiqhfRcrulj3HVkH1gTM/edit

# Inventario pruebas manuales

https://docs.google.com/spreadsheets/d/1eEZttDkc6Qo-iltiaZvnlX3YY7H9sPcs/edit?usp=sharing&ouid=101923970714397855852&rtpof=true&sd=true

# Codigo Kraken con la estrategia de pruebas

https://github.com/mateocdev/ghost-issues/blob/master/entrega-final-e2e/README.md

# Video 


# Issues

https://github.com/mateocdev/ghost-issues/issues

# Resumen de Pros y Contras de Herramientas utilizadas en Semana 1

## Kraken
### Pros:

* Ejecución paralela con y sin dependencia entre escenarios
* Ejecutar pruebas e2e con mas de un usuario a la vez y que son dependientes pueden simular la interacción de varios usuarios y escenarios y realizar e2e de interacciones complejas.
* Soporte Multinavegador: Ofrece buen soporte para ejecutar pruebas en diferentes navegadores.
* Posee steps built-in utiles como para navegar a una pagina o ingresar el texto en inputs.

### Contras o posibles mejoras:

* Curva de Aprendizaje: Puede tener una curva de aprendizaje más pronunciada debido a su enfoque y características únicas.
* En vez de utilizar delays (I wait N seconds) se podría utilizar otros mecanismo como un "wait until" esperar hasta que un elemento (botón, etc) esté en el estado que se requiere para pasar al siguiente paso.
* Seria bueno si los screenshots de los escenarios se puedan mapear con los títulos de cada escenario y caso de prueba para poder identificarlos rápidamente.
* Seria bueno listar la lista de browser disponibles o soportados para utilizarlos de manera segura porque nos ocurrió el mismo problema de browser que les paso a otros compañeros. En chrome no funcionaba algo relacionado a webhooks que kraken necesita.
* Alta duplicación de código, quisimos utilizar [Background](https://cucumber.io/docs/gherkin/reference/#background) una instrucción de cucumber pero no esta disponible en kraken.
* Esperar timeouts
* Sabemos que los steps son independientes de los escenarios no obstante estuvimos tratando de encontrar una manera de organizar el código para que se pueda entender, pero lo mas que pudimos hacer por ahora fue crear diferentes archivos de steps para no perdernos dentro del código.
* Seria bueno que se puedan ejecutar los escenarios de un feature de manera independiente para no esperar  a que se ejecuten varios de los escenarios hasta que se ejecuten los que deseas probar específicamente o modificar, que al final pueden causar alguna tipo de problema en la ABP por ejemplo Ghost se nos bloquea muchas veces en local.
* Los waits podrían fallar en maquinas con recursos que no sean suficientes para la ejecución de las herramientas. Quiza también podría suceder que la replicabilidad no este garantizada debido a que en otras computadoras locales quizá difiera en recursos de la maquina donde se construyeron las pruebas.
* Por alguna razón que no pudimos resolver en MacOS con NodeJS 18 kraken no me permite utilizar javascript moderno para crear clases y modulos, arroja error por lo que tuvimos que utilizar la version antigua con prototype para poder definir una clase que encapsule nuestro page_object para login.


# Limitaciones, costos adicionales al presupuesto, ventajas, y desventajas del proceso de pruebas propuesto para las 8 semanas

### Costos adicionales al presupuesto
* Planteamos utilizar 2 maquinas AWS EC2 de tipo t3.medium con un costo total de aproximadamente 63 USD por 730 horas de uso cada uno

### Ventajas de la Estrategia
* Cobertura Integral y Balanceada: Al combinar automatización, pruebas de reconocimiento y validaciones manuales, hemos logrado un balance efectivo para abordar defectos tanto en áreas críticas como en comportamientos no anticipados.

* Optimización de Recursos: Aprovechamos al máximo nuestras máquinas EC2 y el tiempo del equipo, escalando las pruebas progresivamente mientras mantenemos un enfoque en áreas de alto impacto.

* Resultados Tangibles desde el Inicio: Desde la Semana 1, contamos con pruebas E2E básicas, un modelo inicial de regresión visual, y validaciones funcionales sólidas con datos a priori, lo que nos permitió identificar defectos tempranamente.

* Escalabilidad y Reutilización: Los scripts y casos generados son reutilizables, lo que reduce significativamente el esfuerzo necesario en futuras iteraciones.

* Validaciones Estratégicas con Pruebas Manuales: Las pruebas manuales complementaron perfectamente las automatizadas, validando defectos y explorando áreas complejas no cubiertas automáticamente. Este enfoque asegura una cobertura más completa y reduce el riesgo de errores críticos no detectados.


### Desventajas/areas a mejorar

* Dependencia en Configuración y Experiencia Previas: La estrategia asume que las configuraciones iniciales y la experiencia previa en Ghost están completamente alineadas con los requerimientos actuales. Si hay algún cambio en las funcionalidades críticas o en el stack tecnológico, podría surgir una brecha en la cobertura inicial.

* Limitada Validación de Integraciones Externas: Aunque se mencionan las pruebas de integración con redes sociales y correos electrónicos, no se detalla cómo se abordarán estas áreas. Esto podría generar riesgos si dichas funcionalidades tienen alta prioridad para el sistema.

* Monitoreo de Resultados de Pruebas de Reconocimiento: Las herramientas de reconocimiento (Monkey Testing y GUI Ripping) generan gran cantidad de datos y resultados. Sin un plan detallado para priorizar y analizar los defectos encontrados, existe el riesgo de perder tiempo en defectos menores o falsos positivos.

* Dependencia en Pruebas Visuales Automatizadas: Las pruebas de regresión visual pueden ser útiles, pero su efectividad depende de la estabilidad de la interfaz gráfica. Cambios frecuentes en el diseño podrían generar ruido en los resultados, disminuyendo su utilidad.

* Pruebas de Desempeño No Incluidas: La estrategia no aborda pruebas de carga o desempeño. Aunque no son el enfoque principal, es un área que podría ser relevante dependiendo del uso esperado de Ghost.

### Recomendaciones de Mejora

* Validación de Integraciones Externas: Dedicar una iteración específica (p. ej., en la Semana 4 o 5) para pruebas automatizadas enfocadas en integraciones con servicios externos como APIs de redes sociales y correo electrónico.

* Priorización de Resultados en Reconocimiento: Implementar un sistema/script para clasificar y priorizar los defectos detectados por Monkey Testing y GUI Ripping. Esto podría incluir un análisis de impacto y frecuencia para centrar esfuerzos en los defectos más críticos.
