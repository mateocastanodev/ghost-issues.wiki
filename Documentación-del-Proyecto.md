# Descripción de las Funcionalidades

Nota: Dado que la autenticación es necesaria en todos los escenarios, y debido a que esos pasos no son esenciales para describir los escenarios; son detalles incidentales no hemos incluido la funcionalidad de login, no obstante dentro del código de nuestras pruebas e2e si tenemos un flujo de autenticación reutilizables con el patron page object.

### 1. Administración de Publicaciones
Descripción: Proporciona a los administradores la capacidad de crear, editar, publicar y despublicar contenidos en forma de publicaciones.

### 2. Administración de Etiquetas
Descripción: Permite a los administradores organizar y clasificar las publicaciones mediante etiquetas.

### 3. Administración de Miembros
Descripción: Facilita a los administradores la gestión de los miembros del sitio, incluyendo la invitación de nuevos miembros y la búsqueda de miembros.

### 4. Configuración del Sitio
Descripción: Permite a los administradores del sitio modificar la configuración general, incluyendo el título del sitio y su apariencia.

### 5. Administración de Comentarios
Descripción: Proporciona a los administradores la capacidad de gestionar los comentarios en las publicaciones, permitiendo aprobar, rechazar o eliminar comentarios.

## Escenarios Seleccionados para Pruebas
### Escenarios de Administración de Publicaciones
* Post-01: Verificar que un administrador puede crear una nueva publicación con título y contenido.
* Post-02: Verificar que un administrador puede publicar y luego despublicar un post borrador (draft).
### Escenarios de Administración de Etiquetas
* Tag-01: Verificar que un administrador puede crear una nueva etiqueta con solo el nombre.
* Tag-02: Verificar que un administrador puede asignar etiquetas a una publicación.
### Escenarios de Administración de Usuarios
* Member-01: Verificar que un administrador puede registrar a un nuevo miembro al sitio.
* Member-02: Verificar que un administrador puede buscar un miembro existente.
### Escenarios de Configuración del Sitio
* Config-01: Verificar que un administrador puede actualizar el título del sitio en las configuraciones generales.
* Config-02: Verificar que un administrador puede cambiar el tema del sitio desde la configuración.
### Escenarios de Administración de Comentarios
* Comment-01: Verificar que un administrador puede ver la lista de comentarios en una publicación.
* Comment-02: Verificar que un administrador puede aprobar un comentario pendiente.
* Comment-03: Verificar que un administrador puede eliminar un comentario.


# Resumen de Pros y Contras de cada Herramienta
## Cypress
### Pros:

* Facilidad de Uso: Cypress es conocido por su fácil configuración y sintaxis intuitiva, lo que lo hace accesible incluso para principiantes.
* Rapidez: Ofrece tiempos de ejecución rápidos debido a que corre en el mismo ciclo de ejecución que la aplicación.
* Capacidades de Depuración: Cypress proporciona excelentes herramientas de depuración y un visor de tiempo real para observar las pruebas.

### Contras:

* Limitaciones en Pruebas Multi-tab: Cypress tiene limitaciones para manejar múltiples pestañas o ventanas.
* Compatibilidad con Navegadores: Aunque está mejorando, su compatibilidad con navegadores es menor en comparación con Selenium.
* Se deben usar alternativas para que pueda correr adecuadamente cucumber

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