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