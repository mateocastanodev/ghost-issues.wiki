# Descripción de las Funcionalidades

Nota: Dado que la autenticación es necesaria en todos los escenarios, y debido a que esos pasos no son esenciales para describir los escenarios; son detalles incidentales no hemos incluido la funcionalidad de login, no obstante dentro del código de nuestras pruebas e2e si tenemos un flujo de autenticación reutilizables con el patron page object.

### 1. Administración de Publicaciones
Descripción: Proporciona a los administradores la capacidad de crear, editar, publicar y despublicar contenidos en forma de publicaciones.

### 2. Administración de Etiquetas
Descripción: Permite a los administradores organizar y clasificar las publicaciones mediante etiquetas.

### 3. Administración de Usuarios
Descripción: Facilita a los administradores la gestión de los miembros del sitio, incluyendo la invitación de nuevos usuarios y la asignación de roles.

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
* User-01: Verificar que un administrador puede invitar a un nuevo miembro al sitio.
* User-02: Verificar que un administrador puede cambiar el rol de un miembro existente.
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

## Kraken
### Pros:

* Pruebas Visuales: Kraken permite integrar pruebas visuales, lo cual es útil para detectar cambios de diseño no deseados.
* Soporte Multinavegador: Ofrece buen soporte para ejecutar pruebas en diferentes navegadores.
### Contras:

* Curva de Aprendizaje: Puede tener una curva de aprendizaje más pronunciada debido a su enfoque y características únicas.
* Dependencias: Puede requerir configuraciones adicionales y dependencias que aumentan la complejidad inicial del proyecto.